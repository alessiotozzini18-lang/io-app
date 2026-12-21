# pagoPA payment flow in App IO

This guide traces a pagoPA payment notice from a message sent by a public body to the receipt in the wallet. It links each step to the code that implements it.

## Actors

| Actor                        | Role in the flow                                                                                                     |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Public body (Ente Creditore) | Issues the payment notice and sends it to the citizen as an IO message                                               |
| App IO                       | Shows the notice, lets the citizen choose a payment method and a payment provider, and shows the outcome and receipt |
| pagoPA platform              | Verifies the notice, calculates fees, creates the transaction and stores the receipt                                 |
| Payment provider (PSP)       | Authorises the payment, for example Poste Italiane, a bank or a card acquirer                                        |

## Backend clients

All pagoPA calls go through the clients built in [`payments/common/api/client.ts`](../../apps/main-app/ts/features/payments/common/api/client.ts). The API types are generated in `libs/api-types/generated/definitions/pagopa/`.

| Client                    | Base path                           | Used for                                                                    |
| ------------------------- | ----------------------------------- | --------------------------------------------------------------------------- |
| `createPagoPaClient`      | `/session-wallet/v1`                | Session token for every other pagoPA call (`generateSessionWallet`)         |
| `createPaymentClient`     | `/ecommerce/io/v2`                  | Checkout: notice details, payment methods, fees, transaction, authorisation |
| `createWalletClient`      | `/io-payment-wallet/v1`             | Payment methods saved by the user                                           |
| `createTransactionClient` | `/bizevents/notices-service-jwt/v1` | Receipts: list, detail, PDF, hide                                           |

Every request is wrapped in `withPaymentsSessionToken` ([`handlePaymentsSessionToken.ts`](../../apps/main-app/ts/features/payments/common/saga/handlePaymentsSessionToken.ts)). It adds the pagoPA session token and gets a new one with `generateSessionWallet` when it expires.

## Sequence

```mermaid
sequenceDiagram
  actor Citizen
  participant IO as App IO
  participant EC as pagoPA eCommerce
  participant PSP as Payment provider
  participant BE as pagoPA biz-events

  Citizen->>IO: Opens message with payment notice
  IO->>EC: getPaymentRequestInfoForIO (verify notice)
  EC-->>IO: Amount, due date, public body
  Citizen->>IO: Taps "Pay"
  IO->>EC: getAllPaymentMethodsForIO + getWalletsByIdIOUser
  Citizen->>IO: Picks a payment method
  IO->>EC: newTransactionForIO (activate notice)
  IO->>EC: calculateFeesForIO
  EC-->>IO: Providers with their fees
  Citizen->>IO: Picks a provider and confirms
  IO->>EC: requestTransactionAuthorizationForIO
  EC-->>IO: Authorisation URL
  IO->>PSP: Opens provider page in PaymentWebView
  PSP-->>IO: Redirect with outcome code (WalletPaymentOutcomeEnum)
  IO-->>Citizen: Outcome screen
  Citizen->>IO: Opens receipts
  IO->>BE: getPaidNotices / getPaidNoticeDetail / generatePDF
```

## Step by step

### 1. From the message to the checkout

- [`MessagePaymentItem.tsx`](../../apps/main-app/ts/features/messages/components/MessageDetail/MessagePaymentItem.tsx) shows the notice inside the message and its payment status.
- On tap it calls `initializeAndNavigateToWalletForPayment` in [`messages/utils/index.ts`](../../apps/main-app/ts/features/messages/utils/index.ts). This decodes the `RptId` (the public body's fiscal code plus the notice number), checks that the user's email is validated and starts the checkout with `startOrigin: "message"`.
- Citizens can also start a payment by scanning a QR code or typing the notice number: [`usePagoPaPayment.ts`](../../apps/main-app/ts/features/payments/checkout/hooks/usePagoPaPayment.ts) exposes `startPaymentFlow`, `startPaymentFlowWithRptId` and `startPaymentFlowWithData` for those entry points.

### 2. Checkout screens

The screens live in [`payments/checkout/screens`](../../apps/main-app/ts/features/payments/checkout/screens) and are registered under the routes in [`checkout/navigation/routes.ts`](../../apps/main-app/ts/features/payments/checkout/navigation/routes.ts).

| Route                                                                        | Screen                                                                       | What happens                                                       |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| `PAYMENT_CHECKOUT_INPUT_NOTICE_NUMBER`, `PAYMENT_CHECKOUT_INPUT_FISCAL_CODE` | `WalletPaymentInputNoticeNumberScreen`, `WalletPaymentInputFiscalCodeScreen` | Manual entry of the notice                                         |
| `PAYMENT_NOTICE_SUMMARY`                                                     | `WalletPaymentDetailScreen`                                                  | Notice verified with the public body: amount, due date, payee      |
| `PAYMENT_CHECKOUT_MAKE`                                                      | `WalletPaymentMakeScreen`                                                    | Hosts the steps: pick method, pick provider, confirm               |
|                                                                              | `WalletPaymentPickMethodScreen`                                              | Saved and guest methods; creates the transaction and requests fees |
|                                                                              | `WalletPaymentPickPspScreen`                                                 | Lists providers by fee, shown by `pspBusinessName`                 |
|                                                                              | `WalletPaymentConfirmScreen`                                                 | Summary and authorisation request                                  |
| `PAYMENT_CHECKOUT_WEB_VIEW`                                                  | `WalletPaymentWebViewScreen`                                                 | Provider page (for example 3-D Secure) in `PaymentWebView`         |
| `PAYMENT_CHECKOUT_OUTCOME`                                                   | `WalletPaymentOutcomeScreen`                                                 | Success or error message                                           |
| `PAYMENT_CHECKOUT_FAILURE`                                                   | `WalletPaymentFailureScreen`                                                 | Notice can't be paid (expired, already paid, and so on)            |

### 3. Sagas and API calls

[`watchPaymentsCheckoutSaga`](../../apps/main-app/ts/features/payments/checkout/saga/index.ts) maps each Redux action to a handler in [`saga/networking`](../../apps/main-app/ts/features/payments/checkout/saga/networking):

| Action                                    | Handler                                 | API operation                             |
| ----------------------------------------- | --------------------------------------- | ----------------------------------------- |
| `paymentsGetPaymentDetailsAction`         | `handleWalletPaymentGetDetails`         | `getPaymentRequestInfoForIO`              |
| `paymentsGetPaymentMethodsAction`         | `handleWalletPaymentGetAllMethods`      | `getAllPaymentMethodsForIO`               |
| `paymentsGetPaymentUserMethodsAction`     | `handleWalletPaymentGetUserWallets`     | `getWalletsByIdIOUser`                    |
| `paymentsCreateTransactionAction`         | `handleWalletPaymentCreateTransaction`  | `newTransactionForIO`                     |
| `paymentsCalculatePaymentFeesAction`      | `handleWalletPaymentCalculateFees`      | `calculateFeesForIO`                      |
| `paymentsStartPaymentAuthorizationAction` | `handleWalletPaymentAuthorization`      | `requestTransactionAuthorizationForIO`    |
| `paymentsGetPaymentTransactionInfoAction` | `handleWalletPaymentGetTransactionInfo` | `getTransactionInfoForIO`                 |
| `paymentsDeleteTransactionAction`         | `handleWalletPaymentDeleteTransaction`  | `requestTransactionUserCancellationForIO` |

A new card is saved first through contextual onboarding (`paymentsGetContextualOnboardingUrlAction`); the app then reads the transaction that onboarding created with `getTransactionInfoForIO`.

`handleWalletPaymentAuthorization` builds the authorisation body from the user's choice: a saved wallet (`walletId`), a redirect method or an alternative payment method (`paymentMethodId`), plus the amount, the fee and the chosen `pspId`.

### 4. Outcome

[`useWalletPaymentAuthorizationModal`](../../apps/main-app/ts/features/payments/checkout/hooks/useWalletPaymentAuthorizationModal.tsx) opens the authorisation URL in `PAYMENT_CHECKOUT_WEB_VIEW`. When the provider redirects back, the hook reads the `outcome` query parameter, stores it in the payment history (`storePaymentOutcomeToHistory`) and `WalletPaymentConfirmScreen` navigates to `PAYMENT_CHECKOUT_OUTCOME`.

Outcome codes are defined in `WalletPaymentOutcomeEnum` ([`PaymentOutcomeEnum.ts`](../../apps/main-app/ts/features/payments/checkout/types/PaymentOutcomeEnum.ts)). `SUCCESS = "0"`; the other codes cover cases such as `AUTH_ERROR`, `INSUFFICIENT_AVAILABILITY_ERROR` and `PSP_ERROR`. The app sets `IN_APP_BROWSER_CLOSED_BY_USER` itself when the user closes the provider page. The outcome screen shows a message for each code.

### 5. Receipts

[`watchPaymentsReceiptSaga`](../../apps/main-app/ts/features/payments/receipts/saga/index.ts) reads receipts from the biz-events service:

| Action                                                       | API operation         | Screen                                                 |
| ------------------------------------------------------------ | --------------------- | ------------------------------------------------------ |
| `getPaymentsReceiptAction`, `getPaymentsLatestReceiptAction` | `getPaidNotices`      | `ReceiptListScreen`, wallet home                       |
| `getPaymentsReceiptDetailsAction`                            | `getPaidNoticeDetail` | `ReceiptDetailsScreen`, `ReceiptCartItemDetailsScreen` |
| `getPaymentsReceiptDownloadAction`                           | `generatePDF`         | `ReceiptPreviewScreen`                                 |
| `hidePaymentsReceiptAction`                                  | `disablePaidNotice`   | Receipt detail                                         |

## Where to start when changing the flow

- New checkout step: add the route, the screen in `checkout/screens`, and an action plus saga handler if it calls the backend.
- New outcome code: add it to `WalletPaymentOutcomeEnum` and map it in the outcome screen.
- New backend field: regenerate the API types with `pnpm nx run main-app:generate`; never edit `libs/api-types/generated/` by hand.

# Security status

This file lists what has been fixed and what is still open in the backend. It is not a full audit.

## Fixed

- **Public payout routes removed (#204).** `POST /api/marzpay/send`, `POST /test/payments/send` and `POST /api/payments/send` sent money from the MarzPay merchant account. They are removed, along with the `sendPayment()` controller method. `tests/Feature/MarzPayTest.php` (`test_payout_routes_are_removed`) checks that all three return 404.

## Open

| Area | Issue | Planned fix |
|---|---|---|
| Patient, appointment, contact and finance GET routes under `/api` | `GET /api/patients/{healthFacility}`, `GET /api/appointments`, `GET /api/contact-submissions` and `GET /api/finance-loan-data` return personal and health data without authentication. | Blade pages: move to `web.php` under `session.auth`, with ownership checks. Voiceflow and other server-to-server callers: shared secret header from `.env`, compared with `hash_equals`. |
| MarzPay webhook | `/marzpay/webhook` and `/api/marzpay/webhook` trust the payload. A forged `collection.completed` can mark an appointment paid. The token check is skipped when `MARZPAY_WEBHOOK_TOKEN` is unset, and the Content-Type check rejects `application/json; charset=...`. | Re-fetch the transaction from the MarzPay API by reference, check status and amount before marking anything paid, fail closed when the token is unset, and accept JSON with a charset suffix. |
| Doctor routes | `/api/doctors/{id}` update, `change-password`, `update-payment` and `upload-image` have no authentication, so anyone can change doctor details, email or payment settings. | Remove the API copies. Keep the web versions under `session.auth:doctor`, with a check that the doctor id matches the logged-in user. |
| Document upload routes | `/api/documents/*` lets anyone upload files, including to a public S3 bucket and to a third-party host. | Remove, or require authentication. |
| MarzPay balance and MoMo routes | `GET /api/marzpay/balance` exposes the account balance. `/api/momo/request-payment`, `/api/marzpay/collect` and `/api/momo/balance` have no authentication, so anyone can trigger a payment prompt from the merchant account. | Remove the unused routes. |
| Other unauthenticated routes | Maternal document upload (`POST /api/maternal-documents`) and `GET /patients/{patient}/maternal`, patient create and delete under `web.php`, lab test creation, and student creation. | Move to `web.php` under session auth, with ownership checks. |
| Secrets | The MarzPay API key and secret may have been exposed while these routes were open. | Check MarzPay transaction history for unexpected activity, rotate the key and secret, and set `MARZPAY_WEBHOOK_TOKEN` in production. |
| Test suite | `PatientWebRoutesTest::it_calculates_patient_age_correctly_in_profile` and `UnifiedPatientManagementTest::it_handles_patient_attributes_correctly` fail on `master`, and CI is red because of them. | Fix the date-dependent assertions. |

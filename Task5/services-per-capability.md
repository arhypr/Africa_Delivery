# Services per Capability — Africa Delivery

> Task 5. Capability → продукт/сервис → владелец → внешняя зависимость.
> Источники: `capability-map.md`, Task2 `adr-001-architecture-style.md`, Task4 `adr-003-data-residency.md`.

## Assumptions

- **Владелец** — внутренняя роль/команда; для партнёрских сервисов — партнёр + внутренний owner.
- **Внешняя зависимость** — партнёр/провайдер/регулятор.
- **MVP** — месяц 2; **месяц 6** — расширение; **месяц 12** — 5 стран + B2B.

## Таблица

| Capability                         | Продукт/сервис                              | Владелец           | Внешняя зависимость      | MVP / месяц 6 / месяц 12 |
|------------------------------------|---------------------------------------------|--------------------|--------------------------|--------------------------|
| C1.1 Product management            | Catalog module (Go)                         | Catalog team       | —                        | MVP                      |
| C1.2 Search (basic)                | PostgreSQL FTS                              | Catalog team       | —                        | MVP                      |
| C1.3 Product detail                | Catalog module + CDN                        | Catalog team       | CDN                      | MVP                      |
| C1.4 Recommendations               | Post-MVP                                    | Catalog team       | AI-провайдер             | Месяц 12                 |
| C1.5 Live-stream                   | Post-MVP                                    | Product            | Партнёр                  | Месяц 12                 |
| C1.6 Voice search                  | Post-MVP                                    | Catalog team       | Речевой провайдер        | Месяц 12                 |
| C2.1 Cart                          | Ordering module (Go)                        | Ordering team      | —                        | MVP                      |
| C2.2 Checkout                      | Ordering module                             | Ordering team      | Payments partner         | MVP                      |
| C2.3 Order lifecycle               | Ordering module                             | Ordering team      | —                        | MVP                      |
| C2.4 Returns & refunds             | Ordering module                             | Ordering team      | Payments + Logistics     | Месяц 6                  |
| C2.5 Track & trace                 | Ordering module + Partner API               | Ordering team      | Sendbox / Sendy          | Месяц 6                  |
| C2.6 Live courier map              | Post-MVP                                    | Ordering team      | Sendbox / Sendy          | Месяц 12                 |
| C3.1 Payment collection            | Payments module + Flutterwave / M-Pesa      | Payments team      | Flutterwave, M-Pesa      | MVP                      |
| C3.2 Paystack / card / bank / cash | Payments module                             | Payments team      | Paystack                 | Месяц 6                  |
| C3.3 Seller payouts                | Payments module                             | Payments team      | Flutterwave / M-Pesa     | MVP (target)             |
| C3.4 Reconciliation                | Payments module                             | Payments team      | Flutterwave / M-Pesa     | MVP                      |
| C3.5 BNPL                          | Post-MVP                                    | Product            | Партнёр                  | Месяц 12                 |
| C3.6 Multi-currency wallet         | Post-MVP                                    | Payments team      | Партнёр                  | Месяц 12                 |
| C3.7 Crypto loyalty                | Post-MVP                                    | Product            | Партнёр                  | Месяц 12                 |
| C4.1 Logistics integration         | Fulfillment module + Sendbox / Sendy        | Logistics team     | Sendbox, Sendy           | MVP                      |
| C4.2 Pickup points                 | Fulfillment module                          | Logistics team     | Партнёр                  | Месяц 6                  |
| C4.3 Delivery proof / video        | Post-MVP                                    | Logistics team     | Партнёр                  | Месяц 12                 |
| C5.1 Seller onboarding (web)       | Seller module                               | Seller team        | —                        | MVP                      |
| C5.2 Seller onboarding (WhatsApp)  | Seller module + WhatsApp Business API       | Seller team        | WhatsApp Business API    | MVP                      |
| C5.3 Seller onboarding (USSD)      | Seller module + USSD gateway                | Seller team        | USSD-шлюз                | Месяц 6                  |
| C5.4 Seller dashboard              | Seller module                               | Seller team        | —                        | Месяц 6                  |
| C5.5 Seller payouts                | Payments module                             | Payments team      | Flutterwave / M-Pesa     | MVP                      |
| C6.1 SMS                           | Notifications module + SMS gateway          | Notifications team | SMS-шлюз                 | MVP                      |
| C6.2 WhatsApp                      | Notifications module + WhatsApp API         | Notifications team | WhatsApp Business API    | MVP                      |
| C6.3 Push                          | Notifications module + APNs/FCM             | Notifications team | APNs / FCM               | MVP                      |
| C6.4 USSD/SMS order                | Notifications module + USSD gateway         | Notifications team | USSD-шлюз                | Месяц 6                  |
| C6.5 Marketing SMS (purchased)     | **Не используется**                         | Legal / Marketing  | —                        | Никогда без opt-in       |
| C7.1 Auth                          | Identity module (Go)                        | Identity team      | —                        | MVP                      |
| C7.2 Profile                       | Identity module                             | Identity team      | —                        | MVP                      |
| C7.3 Consent management            | Consent service                             | Identity team      | —                        | MVP                      |
| C8.1 Executive dashboard           | Analytics module + Grafana                  | Analytics / CEO    | —                        | MVP                      |
| C8.2 Seller analytics              | Analytics module                            | Analytics team     | —                        | Месяц 6                  |
| C8.3 Product analytics             | PostHog / Amplitude                         | Product            | SaaS                     | MVP                      |
| C9.1 Ratings & reviews             | Post-MVP                                    | Product            | —                        | Месяц 12                 |
| C9.2 Buyer-seller chat             | Post-MVP                                    | Product            | Чат-провайдер            | Месяц 12                 |
| C9.3 Fraud detection               | Rules engine + ML (месяц 6+)                | Trust & Safety     | ML-провайдер             | Месяц 6 (rules)          |
| C9.4 Verification badge            | Seller module                               | Seller team        | —                        | MVP                      |
| C10.1 Data residency enforcement   | Policy-as-code + geo-restrictions           | Platform team      | AWS / GCP / Azure policy | MVP                      |
| C10.2 Backup / DR                  | Managed backup                              | Platform team      | Cloud provider           | MVP                      |
| C10.3 Audit log                    | Audit service + immutable storage           | Platform team      | Cloud provider           | MVP                      |
| C11.1 API gateway                  | Managed API gateway                         | Platform team      | Cloud provider           | MVP                      |
| C11.2 Observability                | OTel + Prometheus / Grafana / Loki          | Platform team      | Managed/OSS              | MVP                      |
| C11.3 CI/CD                        | GitHub / GitLab                             | Platform team      | SaaS                     | MVP                      |
| C11.4 Infrastructure               | AWS af-south-1 + local NG + KE serving copy | Platform team      | Cloud / local provider   | MVP                      |
| C11.5 Admin back office            | Admin module                                | Platform team      | —                        | MVP                      |
| C11.6 Public GraphQL API           | Post-MVP                                    | Platform team      | —                        | Месяц 12                 |

## Внешние зависимости — сводка

| Партнёр                               | Capability                        | Критичность | Fallback               |
|---------------------------------------|-----------------------------------|-------------|------------------------|
| Flutterwave                           | Payments                          | Высокая     | M-Pesa, Paystack       |
| M-Pesa                                | Payments (KE)                     | Высокая     | Flutterwave            |
| Paystack                              | Payments (NG)                     | Средняя     | Flutterwave            |
| Sendbox                               | Logistics (NG)                    | Высокая     | Альтернативный партнёр |
| Sendy                                 | Logistics (KE)                    | Высокая     | Альтернативный партнёр |
| SMS gateway                           | Notifications                     | Средняя     | Push / WhatsApp        |
| WhatsApp Business API                 | Notifications / Seller onboarding | Средняя     | SMS / USSD             |
| APNs / FCM                            | Push                              | Низкая      | SMS                    |
| CDN                                   | Catalog                           | Низкая      | Origin fallback        |
| Cloud providers (AWS / local NG / KE) | Infra                             | Высокая     | Warm standby / DR      |
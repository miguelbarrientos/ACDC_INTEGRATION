# PayPal Advanced Credit and Debit Cards (ACDC) - Server-Side Demo

[![Node.js](https://img.shields.io/badge/Node.js-%3E%3D%2018.x-green.svg?style=flat-square&logo=node.js)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4.x-blue.svg?style=flat-square&logo=express)](https://expressjs.com/)
[![PayPal SDK](https://img.shields.io/badge/PayPal-SDK-cyan.svg?style=flat-square&logo=paypal)](https://developer.paypal.com/)

This project is a **PayPal Advanced Credit and Debit Cards (ACDC)** demo implemented with a server-side architecture.

The browser renders and controls the checkout experience through **PayPal Card Fields**, while sensitive credentials, OAuth authentication, in-memory `access_token` handling, and business REST API calls are managed securely by the Express backend.

> [!NOTE]
> The detailed integration guides are available in `Documentation and Skill/HOWTOINTEGRATE.md` in Spanish and `Documentation and Skill/HOWTOINTEGRATE_EN.md` in English.

---

## Key Advantages

- **Stronger security and PCI-DSS alignment:** `CLIENT_SECRET` and `access_token` values are never exposed to the browser. PAN and CVV data do not touch the merchant backend; PayPal Card Fields collect that data inside secure PayPal-hosted iframes.
- **Secure SDK initialization with `id_token`:** The Express backend dynamically requests a short-lived `id_token` (`data-sdk-client-token`) so the PayPal JS SDK can initialize the customer session securely.
- **Backend control of order creation and capture:** Orders are created and captured through the merchant server, allowing internal validation, inventory checks, metadata injection, and consistent idempotency handling before final payment capture.
- **Efficient token handling:** The backend caches OAuth `access_token` values in memory and refreshes them before expiration, reducing checkout latency.
- **Merchant-friendly diagnostics:** The UI includes categorized API logs, masked request/response payloads, negative testing controls, and an editable order payload panel.

---

## End-to-End Sequence

The following diagram shows the integration flow between the buyer browser, the merchant Express server, and PayPal REST APIs.

```mermaid
sequenceDiagram
    autonumber
    actor Buyer as Buyer Browser
    participant Server as Merchant Express Server
    participant PayPal as PayPal REST API

    Note over Buyer: Generate a unique CMID for the checkout session
    Buyer->>Buyer: Inject Fraudnet script with CMID
    Buyer->>Server: GET /api/sdk-init?env=sandbox
    activate Server
    Server->>PayPal: POST /v1/oauth2/token (client_credentials + id_token)
    activate PayPal
    PayPal-->>Server: 200 OK (access_token + id_token)
    deactivate PayPal
    Server-->>Buyer: Return clientId, merchantId, and idToken (no access_token)
    deactivate Server

    Buyer->>Buyer: Load PayPal JS SDK with idToken and CMID
    Buyer->>Buyer: Render PayPal Card Fields iframes

    Note over Buyer: Buyer enters card data and clicks Pay

    rect rgba(0, 112, 186, 0.15)
        Note over Buyer, PayPal: Set Transaction Context (STC), non-blocking
        Buyer->>Server: PUT /api/stc (env, cmid, additionalData)
        activate Server
        Server->>PayPal: PUT /v1/risk/transaction-contexts/{merchantId}/{cmid}
        activate PayPal
        PayPal-->>Server: 200 OK / 204 No Content
        deactivate PayPal
        Server-->>Buyer: 200 OK
        deactivate Server
    end

    Buyer->>Server: POST /api/orders (env, payload, cmid, requestId)
    activate Server
    Server->>PayPal: POST /v2/checkout/orders (OAuth bearer + metadata headers)
    activate PayPal
    PayPal-->>Server: 201 Created (Order ID)
    deactivate PayPal
    Server-->>Buyer: Return order object
    deactivate Server

    Note over Buyer: Run 3DS flow if required
    Buyer->>Buyer: onApprove callback reads liabilityShift

    alt liabilityShift is favorable (POSSIBLE or undefined)
        Buyer->>Server: POST /api/orders/:id/capture (env, cmid, requestId)
        activate Server
        Server->>PayPal: POST /v2/checkout/orders/:id/capture
        activate PayPal
        PayPal-->>Server: 201 Captured / Completed
        deactivate PayPal
        Server-->>Buyer: Return successful payment result
        deactivate Server
    else liabilityShift is unfavorable (NO or FAILED)
        Buyer->>Buyer: Stop checkout and block capture
    end
```

---

## Requirements

1. **Node.js 18 or newer**.
2. **PayPal developer credentials** for Sandbox, and optionally Live.
3. **Enabled PayPal capabilities** on the merchant account:
   - Advanced Credit and Debit Cards / Card Fields
   - Vault v3
   - Installments / IC2B
   - STC (Source Transaction Context)
   - 3D Secure

---

## Installation and Zero-Config Setup

Install dependencies from the project root:

```bash
npm install
```

Start the server:

```bash
npm start
```

The backend automatically creates a local `.env` file with ready-to-use Sandbox demo credentials when one does not exist.

Then open:

```text
http://localhost:3000
```

---

## Credential Management from the UI

You do not need to edit `.env` manually to test with your own PayPal credentials.

1. Open `http://localhost:3000`.
2. Click **CREDS** in the top control bar.
3. Enter Sandbox and/or Live credentials:
   - Client ID
   - Client Secret
   - Merchant ID
   - Customer ID
4. Click **Save**.

The frontend sends the configuration to the local backend, which updates `.env`, refreshes in-memory configuration, and reloads the UI with the new credentials.

> [!WARNING]
> The generated `.env` file stores local credentials. Never commit or upload it to a public repository. The file is already excluded by `.gitignore`.

---

## Running in Development

Standard mode:

```bash
npm start
```

Development mode with native Node.js watch support:

```bash
npm run dev
```

If port `3000` is already in use, change `PORT` in `.env` or set it when starting the server:

```bash
PORT=3001 npm start
```

On Windows PowerShell:

```powershell
$env:PORT="3001"; npm start
```

---

## Project Structure

```text
.
|-- .env.example               # Environment variable template
|-- .gitignore                 # Git exclusion rules (.env, node_modules, etc.)
|-- README.md                  # Project overview and setup guide
|-- server.js                  # Express proxy and secure PayPal REST API bridge
|-- package.json               # Dependencies and npm scripts
|-- Documentation and Skill/   # Advanced guides, PDFs, and skill assets
`-- public/                    # Frontend assets served to the browser
    |-- index.html             # Checkout UI and configuration panels
    |-- style.css              # UI styles
    `-- app.js                 # PayPal SDK orchestration, Card Fields, logs, and demo controls
```

---

## Proxied Endpoint Map

The frontend does not call PayPal REST APIs directly. It communicates with local Express routes, and the server securely forwards the corresponding PayPal API requests.

| Method | Express route | Backend action | Purpose |
| :---: | :--- | :--- | :--- |
| **GET** | `/api/sdk-init` | `POST /v1/oauth2/token` | Secure credential exchange and SDK `id_token` generation. |
| **POST** | `/api/orders` | `POST /v2/checkout/orders` | Create checkout orders with CMID/Fraudnet and idempotency. |
| **GET** | `/api/orders/:id` | `GET /v2/checkout/orders/:id` | Retrieve current order state. |
| **POST** | `/api/orders/:id/capture` | `POST /v2/checkout/orders/:id/capture` | Capture the payment after liability checks. |
| **PUT** | `/api/stc` | `PUT /v1/risk/transaction-contexts/...` | Send real-time transaction context to PayPal Risk. |
| **GET** | `/api/vault/payment-tokens` | `GET /v3/vault/payment-tokens` | List saved cards associated with the configured `customer_id`. |
| **DELETE** | `/api/vault/payment-tokens/:id` | `DELETE /v3/vault/payment-tokens/:id` | Delete a saved payment token from PayPal Vault. |
| **POST** | `/api/financing-options` | `POST /v1/credit/calculated-financing-options` | Retrieve financing options for saved cards. |
| **GET** | `/api/health` | Local response | Backend health check. |

---

## Integrated Features

- **Direct card payment with Card Fields:** Responsive card entry experience with PayPal-hosted secure iframes.
- **Vault with purchase:** Optional buyer consent to save the card in PayPal Vault.
- **Stored card payments:** Retrieve Vault tokens and pay with a saved card.
- **Installments / IC2B:** Show financing options for eligible cards in Mexico.
- **3D Secure modes:**
  - `Risk Init`: PayPal decides whether 3DS is needed based on risk.
  - `Merchant Init`: The order payload includes `verification.method = SCA_ALWAYS`.
- **Fraud mitigation:** Fraudnet and optional STC calls provide additional transaction context before order creation.
- **Sandbox negative testing:** The UI can send `PayPal-Mock-Response` for the supported test cases:
  - `INSTRUMENT_DECLINED` (Issuer decline)
  - `TRANSACTION_REFUSED` (Risk decline)

---

## Merchant Demo Tools

The UI includes tools that make the integration easier to explain, test, and debug:

1. **Guided architecture tour:** A manual `?` button starts a walkthrough of the major checkout areas and their role in the flow.
2. **Order Payload JSON editor:** Shows the active create-order payload for either a new card or a stored card. The payload resets automatically whenever an order-affecting configuration changes, so stale instructions such as Vault tokenization do not remain after toggles change.
3. **Compact negative testing control:** Provides only the supported demo states: `NO`, `Issuer decline`, and `Risk decline`.
4. **Categorized API log console:** Logs requests and responses with masked sensitive data. Logs can be filtered by category and exported as JSON.
5. **Credential editor:** The **CREDS** button allows changing Sandbox/Live credentials without manually editing `.env`.

---

## 3DS and `liabilityShift` Policy

The checkout validates card liability after the PayPal approval event:

- **Capture allowed:** The client proceeds to capture when `liabilityShift` is `POSSIBLE` or absent (`undefined`), which means the flow is favorable or did not require authentication.
- **Capture blocked:** If `liabilityShift` is `NO` or `FAILED`, the flow blocks capture to avoid unnecessary fraud exposure.

---

## Diagnostics and Code Health

### Syntax checks

```bash
node --check server.js
node --check public/app.js
```

### Dependency audit

```bash
npm audit --audit-level=moderate
```

### Backend health check

```bash
curl -i http://localhost:3000/api/health
```

### SDK initialization check

```bash
curl -s http://localhost:3000/api/sdk-init?env=sandbox | node -e \
  "const d=JSON.parse(require('fs').readFileSync(0,'utf8')); \
   console.log({status: 200, hasClientId: Boolean(d.clientId), hasMerchantId: Boolean(d.merchantId), hasIdToken: Boolean(d.idToken)})"
```

---

## PCI-DSS Notes

> [!IMPORTANT]
> - **Separation of responsibilities:** PAN, expiration date, and CVV are captured inside PayPal-hosted iframes. The merchant server and database never process or read those raw values, helping keep the integration aligned with SAQ-A expectations.
> - **Production transport:** Use HTTPS for all production/Live deployments.
> - **Token and log redaction:** The Express server and UI mask authorization tokens, client secrets, and sensitive response fields in logs.

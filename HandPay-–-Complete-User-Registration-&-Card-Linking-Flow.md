# HandPay – Complete User Registration & Card Linking Flow (Technical Specification)
_(For Payment Provider / Bank Integration)_

HandPay uses palm-vein biometrics for user authentication at payment terminals.
To enable financial transactions, each verified HandPay user must be linked with one or more tokenized bank cards.

The following flow describes the complete end-to-end registration and card linking process.

## 1. Overview of the Registration Flow

```mathematical
Palm Capture  →  Identity Verification (via Bank)  →  Card Selection  →  Tokenized Card Linking
```

The process begins at a HandPay-enabled terminal and finishes in the bank’s mobile application.

## 2. Detailed End-to-End Registration Flow

Below is the combined flow including palm registration, identity verification, and card linking.

### Step 1: Palm-Vein Registration at a Terminal

1. Customer places their palm on the terminal.
2. Terminal captures palm images using the HandPay Terminal App.
3. HandPay backend processes:

- Extracts palm-vein features.
- Creates a unique palm-vein template.
- Ensures palm uniqueness in the HandPay database.

4. When registration is successfull:

- HandPay backend generates a unique registration `token`.
- Terminal displays a QR code encoding the registration `token`.

QR Code Payload Example:

```json
{
  "token": "unique_registration_token_12345",
  "expires_at": "ISO8601 timestamp"
}
```

### Step 2: User Scans QR Code via Bank Mobile App

The bank adds a feature in their mobile app:

📲 Menu → Enable HandPay → Scan QR Code

The user scans the QR code from the terminal.
The QR only contains the registration `token`, which the app passes to the bank backend:

#### Mobile App → Bank Backend

Below is an example API request from the bank mobile app to the bank backend. Bank can implement and adapt this endpoint as needed and as they see fit.

```http
POST /api/handpay/registration/scan
Content-Type: application/json

{
  "token": "unique_registration_token_12345"
}
```

### Step 3: Bank Verifies User Identity With HandPay

The bank backend calls HandPay’s identity verification API and supplies the customer’s personal information.

#### Bank Backend → HandPay Identity Verification API

```http
POST /api/v1/provider/registration
Content-Type: application/json
Authorization: Bearer <BANK_API_KEY>
{
  "token": "string",            // Registration token obtained from the mobile app.
  "external_user_id": "string", // Bank's internal user ID. Optional but recommended.
  "user_data": {
   "first_name": "string",
   "last_name": "string",
   "phone": "string",
   "passport_pnfl": "string",
   "sex": number,            // 1 for male, 0 for female
   "birthday": "YYYY-MM-DD"
  }
}
```

HandPay Response

```http
200 OK
Content-Type: application/json
{
  "is_verified": true,
  "user_id": "uuid-of-registered-handpay-user",
  "palms": [
    {
      "id": "uuid-of-registered-palm",
      "side": "left"
    },
    {
      "id": "uuid-of-registered-palm",
      "side": "right"
    }
  ]
}
```

At this moment:

- [x] Palm is registered
- [x] Identity is verified
- [ ] No card is linked yet

Next, the user needs to choose a payment card.

### Step 4: Bank Presents User Cards for Linking

After successful verification, the bank mobile app must show the user’s available cards:

- Masked card number
- Card brand
- Expiry
- Card nickname

Example UI:

```yaml
Select a card to link with HandPay:
[ 8600 **** **** 4321 – UZCARD – Expires 12/28 ]
[ 9860 **** **** 5577 – HUMO – Expires 05/27 ]
```

User selects one or two cards to link (depending on registered palms).

### Step 5: Bank Tokenizes Selected Card(s)

The bank must provide HandPay with:

- Tokenized card data
- Card masked number
- Card type (HUMO, UZCARD)
- Internal card ID (on bank side)
- Card expiry date
- Card nickname (if any)
- Card Bank name

_Note: Handpay never receives nor stores complete card numbers. Only tokenized data is accepted for authorizing payments from Handpay enabled terminal._

### Step 6: Bank Links Card to HandPay User

##### Bank Backend → HandPay

```http
POST /api/v1/provider/cards/link
Content-Type: application/json
Authorization: Bearer <BANK_API_KEY>
{
  "user_id": "uuid-of-registered-handpay-user", // User ID from the Handpay API, obtained during identity verification.
  "cards": [
    {
      "palm_side": "left",                  // "left" or "right"
      "palm_id": "uuid-of-registered-palm", // Palm ID from the Handpay API, obtained during identity verification.
      "tokenized_card_data": "string",      // Tokenized card data from bank
      "card_number": "string",              // e.g. "8600 **** **** 4321"
      "card_type": "string",                // e.g. "UZCARD" or "HUMO"
      "external_card_id": "string",         // Bank's internal card ID
      "expiry_date": "MM/YY",
      "card_nickname": "string",            // Optional
      "bank_name": "string"                 // e.g. "Orient Finans Bank"
    }
  ]
}
```

_Note: This endpoint can be used to link multiple cards at once. And it can be used to override existing card links when card is deleted/expired etc._

At this point:

- [x] Palm is registered
- [x] User is identity-verified
- [x] Card token is linked
- [x] User can now perform biometric payments

## 3. Card Lifecycle Management

The bank must notify HandPay whenever:

- [x] User disables HandPay for a card
- [x] User deletes a card
- [x] User updates their palm card
- [x] Card expires or is replaced
- [x] Card becomes blocked/stolen

##### Delete / Unlink a Card

User removes an individual card or revokes permission for HandPay.

Where card_id = HandPay’s card ID or the bank’s internal card ID.

```http
DELETE /api/v1/provider/cards/{card_id}
Content-Type: application/json
Authorization: Bearer <BANK_API_KEY>
```

##### Disable Card for Palm Payments (Turn Off HandPay for a Card)

User temporarily disables HandPay for a specific card without deleting it.

```http
POST /api/v1/provider/cards/disable
Content-Type: application/json
Authorization: Bearer <BANK_API_KEY>
{
  "user_id": "uuid-of-registered-handpay-user", // Either user_id or passport_pnfl can be used
  "passport_pnfl": "string",
  "external_card_id": "uuid-of-linked-card"
}
```

##### Enable Card for Palm Payments (Turn On HandPay for a Card)

User re-enables HandPay for a specific card.

```http
POST /api/v1/provider/cards/enable
Content-Type: application/json
Authorization: Bearer <BANK_API_KEY>
{
  "user_id": "uuid-of-registered-handpay-user", // Either user_id or passport_pnfl can be used
  "passport_pnfl": "string",
  "external_card_id": "uuid-of-linked-card"
}
```

##### Update Card Information

Used when:

- User renames card (nickname change)
- Card is assigned to a different palm

```http
PUT /api/v1/provider/cards/update
Content-Type: application/json
Authorization: Bearer <BANK_API_KEY>
{
  "user_id": "uuid-of-registered-handpay-user", // Either user_id or passport_pnfl can be used
  "passport_pnfl": "string",
  "external_card_id": "uuid-of-linked-card",
  "palm_side": "right",                  // "left" or "right"
  "palm_id": "uuid-of-registered-palm",  // Palm ID from the Handpay API
  "card_nickname": "string"              // New nickname
}
```

## 4. User status

The bank can query HandPay to get the current status of a user’s palms and linked cards.

```http
GET /api/v1/provider/users/{user_id_or_passport_pnfl}/status
Content-Type: application/json
Authorization: Bearer <BANK_API_KEY>
```

Response:

```http
200 OK
Content-Type: application/json
{
  "user_id": "uuid-of-registered-handpay-user",
  "user_data": {
   "id": "uuid-of-registered-handpay-user",
   "first_name": "string",
   "last_name": "string",
   "phone": "string",
   "passport_pnfl": "string",
   "is_verified": true,
   "sex": number           // 1 for male, 0 for female
  },
  "palms": [
    {
      "id": "uuid-of-registered-palm",
      "side": "left",
      "linked_card": {
        "id": "uuid-of-linked-card",
        "external_card_id": "bank-internal-card-id-12345",
        "card_number": "8600 **** **** 4321",
        "card_type": "UZCARD",
        "expiry_date": "MM/YY",
        "card_nickname": "My Primary Card",
        "bank_name": "Orient Finans Bank",
        "status": "active"  // or "disabled"
      }
    },
    {
      "id": "uuid-of-registered-palm",
      "side": "right",
      "linked_card": null
    }
  ]
}
```

## 5. Combined Registration + Card Linking Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant T as Terminal
    participant HP as HandPay Backend
    participant A as Bank Mobile App
    participant B as Bank Backend

    Note over T,HP: Palm registration
    T->>HP: finalize palm registration
    HP-->>T: QR (registration_token)

    Note over A,T: User scans QR in bank app
    A->>B: send registration_token
    B->>HP: verify-registration + user KYC data
    HP-->>B: verification success (handpay_user_id)

    Note over A,B: User selects card inside bank app
    A->>B: selected card info
    B->>B: tokenize card (bank internal process)
    B->>HP: link card with token, card_number, expiry, card_type...
    HP-->>B: linked

    B-->>A: success

```

## 6. What the Bank Must Implement

Mobile App:

- [x] Add “Enable HandPay” section
- [x] Integrate QR scanner
- [x] Display user cards for linking
- [x] Handle card selection per registered palm
- [x] Show HandPay status page - show registered palm(s) and linked card(s)

Bank Backend:

- [x] Receive registration_token from mobile app
- [x] Call HandPay verification API
- [x] Tokenize user-selected card(s)
- [x] Call HandPay card linking API
- [x] Manage card updates (add, delete, replace, block etc.)

HandPay:

- [x] Provide registration token via terminal
- [x] Validate user identity
- [x] Store card token(s) securely
- [x] Use stored tokens during payments
- [x] Route payments to bank’s payment API using the token

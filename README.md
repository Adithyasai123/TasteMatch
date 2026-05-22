# 🍔 TasteMatch

[![Project Status: WIP](https://img.shields.io/badge/Project%20Status-WIP-orange.svg?style=for-the-badge)](https://github.com/adithyaacgacg3/TasteMatch)
[![React Native](https://img.shields.io/badge/React_Native-0.74+-61DAFB?style=for-the-badge&logo=react)](https://reactnative.dev)
[![AWS Serverless](https://img.shields.io/badge/AWS-Serverless-FF9900?style=for-the-badge&logo=amazonwebservices)](https://aws.amazon.com)
[![Swiggy MCP](https://img.shields.io/badge/Swiggy-Food_MCP-FF6A00?style=for-the-badge&logo=swiggy)](https://developer.swiggy.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

> **Say goodbye to the "What do you want to eat?" debate.** TasteMatch is a real-time, multiplayer food matchmaking and checkout app built on Swiggy's cutting-edge Model Context Protocol (MCP) server. 

---

## 💡 The Problem & The Solution

### The Friction
Every day, millions of couples, roommates, and friends experience choice paralysis when ordering food:
* **User A:** *"What do you want to eat?"*
* **User B:** *"I don't know, anything is fine."*
* **User A:** *"Chinese?"*
* **User B:** *"No, had it yesterday. Pizza?"*
* **User A:** *"Too heavy..."*

This cycle repeats endlessly, leading to frustration, hunger, and wasted time.

### The TasteMatch Solution
**TasteMatch** turns food selection into a cooperative, real-time game:
1. **Connect & Sync:** Two users join a shared matchmaking session.
2. **Personalized Taste Pool:** TasteMatch intersections both users' dietary preferences, budget caps, and favorite cuisines, querying Swiggy's catalog via MCP.
3. **Swipe & Match:** Both users independently swipe (Tinder-style) on dishes. Swipes are private, preventing bias.
4. **Instant Checkout:** The moment a mutual match is found and both users confirm, the app compiles the cart with per-user customizations and places the order instantly via the Swiggy Food API.

---

## 🔄 How It Works

### Step-by-Step User Flow

```
   [User A (Client)]                              [User B (Client)]
           │                                              │
           ├──────────► 1. Authenticate (PKCE) ◄──────────┤
           │                                              │
           ├──────────► 2. Join Session (WS) ◄────────────┤
           │                                              │
           │           3. Query Curated Dishes            │
           │         (Swiggy MCP: fetchDishPool)          │
           │                      │                       │
           │◄─────────────────────┴──────────────────────►│ (Dish stack sent to both)
           │                                              │
           ├─── 4. Swipes RIGHT on "Spicy Ramen" ─────────┤
           │    (Swipe state cached in DynamoDB)          │
           │                                              │
           │                                              ├─── 5. Swipes RIGHT on "Spicy Ramen"
           │                                              │    (Match Engine triggers!)
           │                                              │
           │◄───────────────── 6. MATCH! ─────────────────┤ (Real-time WS broadcast)
           │           "Mutual Match: Spicy Ramen"        │
           │                                              │
           ├─── 7. Confirms Customizations ───────────────┤
           │    (eg. Extra egg)                           │├─── 8. Confirms Customizations
           │                                              │    (eg. Extra chashu)
           │                                              │
           │         9. Build Cart & Place Order          │
           │        (MCP: buildCart -> placeOrder)        │
           ▼                      │                       ▼
                             [Swiggy API]
```

1. **Host & Invite:** User A generates an invite code. User B enters the code, establishing a real-time WebSocket session via AWS API Gateway.
2. **Catalog Aggregation:** The backend queries Swiggy's MCP server (`fetchDishPool`) to curate a list of dishes matching the overlap of both users' preferences (e.g., Vegetarian + Japanese + Under ₹500).
3. **Co-Swiping:** Both users swipe through the identical stack of dish cards. React Native Reanimated 3 handles the high-framerate card physics.
4. **Match Notification:** When both swipe right on a dish, the Lambda Match Engine records the match in DynamoDB and pushes a real-time notification to both clients via WebSockets.
5. **Cart Customization:** Both users configure their specific add-ons (spice level, toppings) on the match screen.
6. **One-Tap Checkout:** When both hit "Order Now", the backend uses `buildCart` to compile the order and executes `placeOrder` securely and idempotently.

---

## 🏗️ System Architecture

TasteMatch is built on a highly scalable, event-driven serverless architecture designed for sub-second real-time state synchronization.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              CLIENT LAYER                               │
│                                                                         │
│   ┌───────────────────────────┐       ┌───────────────────────────┐     │
│   │     User A Client App     │       │     User B Client App     │     │
│   │  React Native / Expo      │       │  React Native / Expo      │     │
│   │  Reanimated Swipe Cards   │       │  Reanimated Swipe Cards   │     │
│   └─────────────┬─────────────┘       └─────────────┬─────────────┘     │
└─────────────────┼───────────────────────────────────┼───────────────────┘
                  │ Secure WebSocket                  │ Secure WebSocket
                  └─────────────────┐ ┌───────────────┘
                                    ▼ ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                             TRANSPORT LAYER                             │
│                                                                         │
│                    AWS API Gateway WebSocket API                       │
│           ┌───────────────────────────────────────────────┐             │
│           │  Routes:  $connect  |  $disconnect  |  $default│             │
│           └───────────────────────┬───────────────────────┘             │
└───────────────────────────────────┼─────────────────────────────────────┘
                                    │ AWS Integration Trigger
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                              COMPUTE LAYER                              │
│                                                                         │
│                         AWS Lambda Backend (TS)                         │
│   ┌───────────────────────┬───────────────────────┬─────────────────┐   │
│   │     Message Router    │     Match Engine      │   MCP Gateway   │   │
│   │ Handles payload sync  │ Detects mutual swipes │ Translates JSON │   │
│   │  between client WS    │  updates DynamoDB     │ to MCP Protocol │   │
│   └───────────────────────┴───────────────────────┴────────┬────────┘   │
└────────────────────────────────────────────────────────────┼────────────┘
                                                             │
                                   ┌─────────────────────────┴────────────┐
                                   │  Model Context Protocol (MCP)        │
                                   ▼
┌─────────────────────────┐        ┌──────────────────────────────────────┐
│       DATA LAYER        │        │        EXTERNAL SERVICE LAYER        │
│                         │        │                                      │
│     Amazon DynamoDB     │        │        Swiggy Food MCP Server        │
│   Single-Table Design   │        │   ┌──────────────────────────────┐   │
│   Stores sessions,      │        │   │  Swiggy Catalog & Checkout   │   │
│   swipes & cart states  │        │   │  JSON-RPC 2.0 Client Tools   │   │
│   (PK/SK Pattern)       │        │   └──────────────────────────────┘   │
└─────────────────────────┘        └──────────────────────────────────────┘
```

---

## 🛠️ Tech Stack

| Layer | Technology | Version | Description |
| :--- | :--- | :--- | :--- |
| **Frontend Mobile** | React Native (Expo) | `v0.74+` | Cross-platform UI, highly optimized Metro bundler pipeline. |
| **Swipe Physics** | React Native Reanimated | `v3.x` | Hardware-accelerated 60FPS swiping physics and gestures. |
| **Real-time Channel**| AWS API Gateway WebSocket | Production | Fully managed persistent bidirectional connections. |
| **Serverless Compute**| AWS Lambda (TypeScript) | `v20.x` | Event-driven microservices, bundle-optimized with esbuild. |
| **NoSQL Database** | Amazon DynamoDB | Production | Single-table model, guaranteeing <10ms read/write times. |
| **Integration Protocol**| Model Context Protocol (MCP)| `v1.0.4` | Connects backend LLM-orchestrators to Swiggy APIs. |
| **Identity Provider** | Swiggy OAuth 2.0 + PKCE | Standard | Secure partner login without exposing passwords. |
| **CI/CD Pipeline** | GitHub Actions | Standard | Fully automated linting, test suites, and AWS SAM deployment. |

---

## 🗄️ Database Design (DynamoDB Single-Table Schema)

To keep response times lightning fast (<10ms) and eliminate multi-table joins, TasteMatch utilizes a **Single-Table Design** on DynamoDB.

### Partition & Sort Key Schema

* **Partition Key (PK):** `SESSION#<SessionID>`
* **Sort Key (SK):** `METADATA` | `USER#<UserID>` | `DISH#<DishID>` | `SWIPE#<UserID>#<DishID>` | `ORDER#<OrderID>`

| Entity Type | PK | SK | Attributes |
| :--- | :--- | :--- | :--- |
| **Session Session** | `SESSION#<SessionID>` | `METADATA` | `status` (PENDING/ACTIVE/ORDERED), `createdAt`, `cuisineFilters` (Array) |
| **Session User** | `SESSION#<SessionID>` | `USER#<UserID>` | `username`, `avatarUrl`, `isReady` (Boolean), `swiggyToken` |
| **Dish Pool** | `SESSION#<SessionID>` | `DISH#<DishID>` | `name`, `price`, `imageUrl`, `description`, `restaurantName` |
| **User Swipe** | `SESSION#<SessionID>` | `SWIPE#<UserID>#<DishID>` | `direction` (RIGHT/LEFT), `timestamp` |
| **Mutual Match** | `SESSION#<SessionID>` | `MATCH#<DishID>` | `matchedAt`, `isConfirmedA` (Bool), `isConfirmedB` (Bool), `customizations` (JSON) |
| **Order Record** | `SESSION#<SessionID>` | `ORDER#<OrderID>` | `swiggyOrderId`, `paymentStatus`, `deliveryETA`, `totalAmount` |

### Primary Access Patterns
1. **Retrieve Session State:** `Query(PK="SESSION#<SessionID>")` — Grabs metadata, users, dishes, and swipe statuses in a single round-trip.
2. **Log Swipe & Evaluate Match:** 
   1. `PutItem(PK="SESSION#<SessionID>", SK="SWIPE#<UserID>#<DishID>")`.
   2. Transactionally check if `SWIPE#<OtherUserID>#<DishID>` exists with `direction = RIGHT`. If yes, write `MATCH#<DishID>`.
3. **Fetch Active Matches:** `Query(PK="SESSION#<SessionID>", SK BEGINS_WITH="MATCH#")`.

---

## 🔌 Swiggy MCP Integration

TasteMatch interacts with Swiggy APIs via the **Model Context Protocol (MCP)** standard. The Lambda backend acts as an MCP client, communicating with Swiggy’s Food MCP Server using standardized JSON-RPC 2.0 payloads.

```
 ┌──────────────┐                 ┌─────────────┐                 ┌──────────────┐
 │ TasteMatch   │  JSON-RPC Tool  │ Swiggy MCP  │  REST/gRPC Call │ Swiggy Food  │
 │ Lambda Client│ ──────────────► │ Server      │ ──────────────► │ APIs         │
 └──────────────┘                 └─────────────┘                 └──────────────┘
```

The server exposes three primary tools:

### 1. `fetchDishPool`
Queried at session initialization to populate the Tinder-like card stack.
```typescript
// Request Arguments (JSON-RPC 2.0)
{
  "name": "fetchDishPool",
  "arguments": {
    "lat": 12.9716,
    "lng": 77.5946,
    "cuisines": ["North Indian", "Pan-Asian"],
    "budgetCeiling": 800,
    "dietaryRestriction": "VEG"
  }
}

// Expected Return Payload
{
  "dishes": [
    {
      "dishId": "swg-94819",
      "name": "Paneer Makhani Combo",
      "price": 320,
      "restaurantId": "rst-8821",
      "restaurantName": "Punjabi Rasoi",
      "imageUrl": "https://media-assets.swiggy.com/...",
      "rating": 4.5
    }
  ]
}
```

### 2. `buildCart`
Compiles customizations from both users into a unified Swiggy cart.
```typescript
// Request Arguments
{
  "name": "buildCart",
  "arguments": {
    "restaurantId": "rst-8821",
    "items": [
      {
        "dishId": "swg-94819",
        "quantity": 1,
        "customizations": [
          { "groupId": "spice-lvl", "optionId": "extra-hot" }
        ]
      },
      {
        "dishId": "swg-94819",
        "quantity": 1,
        "customizations": [
          { "groupId": "spice-lvl", "optionId": "mild" }
        ]
      }
    ]
  }
}

// Expected Return Payload
{
  "cartToken": "cart_tk_981247192847",
  "subtotal": 640,
  "taxesAndFees": 85,
  "grandTotal": 725
}
```

### 3. `placeOrder`
Dispatches the order to Swiggy. To prevent duplicate orders due to network timeouts, the `sessionId` is passed as an **Idempotency Key**.
```typescript
// Request Arguments
{
  "name": "placeOrder",
  "arguments": {
    "cartToken": "cart_tk_981247192847",
    "paymentMethod": "SWIGGY_PAY_LATER",
    "deliveryAddressId": "addr_home_908",
    "idempotencyKey": "SESSION_34850d03-14ce-41bf-bedd-4c0fb131778f"
  }
}

// Expected Return Payload
{
  "success": true,
  "orderId": "SWG-ORD-90284712",
  "status": "PLACED",
  "estimatedDeliveryTime": "32 mins"
}
```

---

## 🔐 Authentication Flow (OAuth 2.0 + PKCE)

Because TasteMatch accesses the user's Swiggy account to place orders, we enforce standard, highly-secure **OAuth 2.0 with Proof Key for Code Exchange (PKCE)** to bypass storing user credentials on our servers.

```
┌──────┐                 ┌─────────────┐               ┌──────────────┐
│Client│                 │ TasteMatch  │               │ Swiggy Auth  │
│App   │                 │ Lambda API  │               │ Portal       │
└──┬───┘                 └──────┬──────┘               └──────┬───────┘
   │                            │                             │
   │ 1. Generate Verifier       │                             │
   │    & Challenge             │                             │
   │                            │                             │
   │ 2. Redirect to Auth Link   │                             │
   ├────────────────────────────┼────────────────────────────►│
   │    (with challenge)        │                             │
   │                            │                             │
   │                            │                             │ 3. User logs in,
   │                            │                             │    grants permissions
   │                            │                             │
   │ 4. Redirect with Auth Code │                             │
   │◄───────────────────────────┼─────────────────────────────┤
   │                            │                             │
   │                            │                             │
   │ 5. Exchange code + verifier│                             │
   ├───────────────────────────►│                             │
   │                            │ 6. Exchange credentials     │
   │                            ├────────────────────────────►│
   │                            │                             │
   │                            │ 7. Return Access &          │
   │                            │    Refresh Tokens           │
   │                            │◄────────────────────────────┤
   │                            │                             │
   │ 8. Secure Access Token     │                             │
   │◄───────────────────────────┤                             │
   │    (Stored in Keychain)    │                             │
   ▼                            ▼                             ▼
```

1. **Entropy Generation:** The client-side React Native app generates a cryptographically random string (the `code_verifier`) and hashes it using SHA-256 to create the `code_challenge`.
2. **Authorize Redirect:** The client redirects the user to the Swiggy OAuth portal via `react-native-inappbrowser`, appending the `code_challenge`.
3. **Callback Handling:** Upon login, Swiggy redirects the client back using a deep link containing an authorization `code`.
4. **Token Exchange:** The client sends the authorization `code` and the original `code_verifier` to the TasteMatch `AuthExchange` Lambda. The Lambda performs the backchannel request to Swiggy's OAuth server. Swiggy verifies that the hashed code matches the challenge.
5. **Secure Storage:** The returned access and refresh tokens are securely encrypted and saved on the mobile device's **Keychain** (iOS) and **Keystore** (Android) using `expo-secure-store`.

---

## 📈 Project Status

- [x] **Phase 1: Swipe Engine Core**
  - [x] Swiping gesture physics via React Native Reanimated 3.
  - [x] Session state management on DynamoDB.
- [x] **Phase 2: Real-time Transport Layer**
  - [x] Bidirectional WebSocket connections via AWS API Gateway.
  - [x] Single-Table Transaction logic in Lambda to discover mutual matches in <10ms.
- [ ] **Phase 3: Swiggy MCP Server Integration (In Progress)**
  - [x] Connecting to test Swiggy MCP server.
  - [x] Mapping client configuration to `fetchDishPool` tool.
  - [/] Implementing item customizations inside `buildCart`.
  - [ ] Integrating transactional checkout using `placeOrder` with payment mocks.
- [ ] **Phase 4: Beta & Production Deployment**
  - [ ] App Store & Play Store Sandbox releases.
  - [ ] Security audit of OAuth PKCE token exchange.

---

## 🚀 Getting Started

### Prerequisites
* **NodeJS:** `v20.x` or higher
* **AWS CLI:** Configured with developer permissions
* **Expo Application Services (EAS) CLI:** For client bundling
* **Swiggy Developer Account:** Credentials for Swiggy Food API OAuth portal

### 1. Backend Setup (AWS Serverless)
Navigate to the serverless folder:
```bash
cd backend
npm install
```

Copy the environment template and fill in your credentials:
```bash
cp .env.example .env
```
```env
# Backend Environment Configuration
DYNAMODB_TABLE_NAME=TasteMatch_Sessions
SWIGGY_OAUTH_CLIENT_ID=your-swiggy-oauth-client-id
SWIGGY_OAUTH_CLIENT_SECRET=your-swiggy-oauth-client-secret
SWIGGY_MCP_SERVER_URL=https://mcp-gateway.swiggy.tech
```

Deploy the serverless infrastructure using AWS SAM or Serverless Framework:
```bash
npm run deploy
```
*Note: Make a note of the `WebSocketURL` and `HttpAPIURL` printed in the terminal outputs.*

### 2. Frontend Mobile Setup (React Native)
Navigate to the client folder:
```bash
cd ../client
yarn install
```

Configure your environment variables in `.env`:
```env
EXPO_PUBLIC_WEBSOCKET_URL=wss://xxxxx.execute-api.ap-south-1.amazonaws.com/production
EXPO_PUBLIC_API_URL=https://xxxxx.execute-api.ap-south-1.amazonaws.com/production
EXPO_PUBLIC_SWIGGY_CLIENT_ID=your-swiggy-oauth-client-id
```

Run the development server:
```bash
npx expo start
```
*Press `i` to boot on the iOS Simulator, or `a` for Android Emulator.*

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details.

---

<p align="center">Built with 🧡 by developers who couldn't decide what to eat for lunch.</p>

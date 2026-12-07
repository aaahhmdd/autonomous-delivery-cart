# Autonomous Delivery Cart System 🛒🤖

A final-year graduation project: an end-to-end proof-of-concept for **last-mile autonomous delivery** inside closed areas such as residential compounds, hotels, and university campuses.

A customer places an order from a mobile app, a vendor confirms and prepares it from a vendor portal, and an autonomous cart is dispatched to carry the order to the customer. The cloud backend is serverless and defined as code with **AWS CDK (TypeScript)**.

> **Project status:** The cloud backend, mobile app, vendor portals, and database schema are implemented. The autonomous cart firmware and the IoT messaging between the cart and the cloud are **designed but not yet implemented** in this repository. See [Status](#-status--roadmap).

---

## 🧭 How it works

1. **Customer** browses products and places an order from the mobile app.
2. **Vendor** sees the order in the vendor portal, accepts it, and marks it as preparing.
3. When the order is ready, the vendor marks it **ready for pickup** and then **dispatches the cart**.
4. The **cart** navigates to the drop-off point and unlocks with a one-time code (OTP), as shown in the unlock-cart diagram.
5. The order is marked **delivered**.

Order statuses used by the vendor portal:

`pending` → `preparing` → `ready_for_pickup` → `out_for_delivery` → `delivered`

---

## 🏗️ Architecture

![System architecture](diagrams/archit.png)

| Layer | Technology | Purpose |
|---|---|---|
| Customer app | React Native (0.81) with React Navigation and NativeWind | Sign up, verify email, log in, browse, order |
| Vendor web app | React 19 + Vite + AWS Amplify UI | Manage profile, inventory, and incoming orders |
| Vendor portal (Python) | Streamlit + boto3 + pandas | Order-management dashboard and inventory tab |
| Admin tools | Python + boto3 | Create and delete vendor accounts in Cognito |
| Backend | AWS CDK (TypeScript), Lambda (Node.js 20), API Gateway (REST) | Serverless API |
| Authentication | Amazon Cognito | User pool, email verification, JWT authorizer |
| Database | PostgreSQL on Amazon RDS (VPC, private subnet) | Users, products, orders, analytics |
| Admin access | EC2 bastion host with SSM Session Manager | Private access to the database |
| Cart | Python + ROS on NVIDIA Jetson | Navigation and OTP unlock (planned) |

### Data model

![Entity relationship diagram](diagrams/erd.png)

---

## ✨ Features

| Component | Feature | Status |
|---|---|---|
| Customer app | Sign up, email verification, login | ✅ Built |
| Customer app | Browse products, place orders, track delivery | 🚧 Planned |
| Vendor web app | Profile and inventory management | ✅ Built |
| Vendor portal | View orders, accept and prepare, mark ready, dispatch, mark delivered | ✅ Built |
| Vendor portal | Inventory management (add products) | ✅ Built |
| Backend | Profile, products, orders, inventory, and analytics APIs | ✅ Built |
| Backend | Cognito-protected endpoints | ✅ Built |
| Admin tools | Create and delete vendor accounts | ✅ Built |
| Manager dashboard | Analytics, cart status, user management | 🚧 Analytics endpoint built, dashboard planned |
| Cart | Autonomous navigation to drop-off | 📋 Planned |
| Cart | OTP unlock | 📋 Planned |
| Messaging | Real-time cart and order messaging via AWS IoT Core | 📋 Planned |

---

## 🔌 Backend API

Deployed through API Gateway. All routes except the public product listing require a Cognito JWT.

| Method | Route | Description | Auth |
|---|---|---|---|
| `GET` | `/users/me` | Get the signed-in user's profile | Yes |
| `POST` | `/users/me` | Create the signed-in user's profile | Yes |
| `GET` | `/users/me/products` | List the vendor's products | Yes |
| `POST` | `/users/me/products` | Add a product | Yes |
| `PUT` | `/users/me/products/{productId}` | Update a product | Yes |
| `GET` | `/users/me/analytics` | Vendor analytics summary | Yes |
| `GET` | `/vendors/{id}/products` | List a vendor's products | No |
| `GET` | `/vendors/{id}/orders` | List a vendor's orders | Yes |

Orders are handled by a separate Lambda and read or written in PostgreSQL.

---

## 🧰 Tech Stack

**Cloud & infrastructure:** AWS CDK (TypeScript) · Lambda · API Gateway · Cognito · RDS (PostgreSQL 15) · VPC · EC2 bastion · SSM · CloudWatch Logs

**Mobile:** React Native · React Navigation · NativeWind (Tailwind CSS) · Jest

**Web:** React 19 · Vite · AWS Amplify · Streamlit · pandas

**Scripts & tests:** Python · boto3 · Postman collection · Jest

**Planned:** AWS IoT Core · ROS on NVIDIA Jetson · Python cart firmware

---

## 📁 Repository structure

```
diagrams/              architecture, ERD, use case, and sequence diagrams
docs/                  proposal, BRD, SRS, SDD, SDP, product backlog, user stories
src/backend/           AWS CDK app and Lambda handlers (TypeScript)
src/mobile-app/        React Native customer app
src/vendor-web-app/    React vendor web app (app/) and Python Streamlit portal (app v2/)
src/admin-tools/       Python scripts to create and delete vendor accounts
src/cart-firmware/     placeholder for the cart firmware (not yet added)
tests/                 Postman collection for API and database tests (Sprint 2)
```

---

## 🚀 Getting started

### Prerequisites

- Node.js 20+
- AWS CLI configured with credentials for your account
- AWS CDK v2 (`npm install -g aws-cdk`)
- Python 3.13 (for the vendor portal and admin tools)

### 1. Deploy the backend

The CDK app lives in `src/backend`, so run these commands from there:

```bash
cd src/backend
npm install
npx cdk bootstrap   # first time only
npx cdk deploy
```

Before deploying to your own account, update `bin/backend.ts`: replace the account ID and region (currently set to the author's account and `me-south-1`).

After deployment, copy the **User Pool ID**, **User Pool Client ID**, and **API Gateway URL** from the stack outputs into the front-end configuration.

### 2. Run the customer mobile app

```bash
cd src/mobile-app
npm install
npx react-native run-ios      # or run-android
```

### 3. Run the vendor web app

```bash
cd src/vendor-web-app/app
npm install
npm run dev
```

### 4. Run the Python vendor portal

```bash
cd "src/vendor-web-app/app v2"
pip install -r requirements.txt
streamlit run app.py
```

### 5. Create vendor accounts

```bash
cd src/admin-tools
python create_vendor.py
```

Vendor names must include the word "Vendor" to receive vendor permissions.

### Testing

- **Backend unit tests:** `cd src/backend && npm test`
- **Mobile unit tests:** `cd src/mobile-app && npm test`
- **API and database:** import `tests/sprint 2 test (API & DB)/Carta_Postman_Collection.json` into Postman.

---

## 📚 Documentation

Project documents are in [`docs/`](docs):

- Proposal and Business Requirements Document (BRD)
- Software Requirements Specification (SRS)
- Software Design Description (SDD) and Software Development Plan (SDP)
- Product backlog and user stories

Diagrams in [`diagrams/`](diagrams) include the architecture, entity relationship diagram, use case, place-order, cart-location-update, and unlock-cart flows.

---

## 🗺️ Status & roadmap

**Done**

- Serverless backend with CDK, including VPC, RDS, Cognito, Lambda, and API Gateway
- Customer sign-up, email verification, and login
- Vendor web app and Python portal for orders and inventory
- Admin tools for vendor accounts
- Database schema and design documents

**Next**

- Customer ordering and live tracking screens
- Manager dashboard
- Cart firmware (Python + ROS on Jetson) for navigation and OTP unlock
- AWS IoT Core messaging between the cloud, the vendor portal, and the cart
- Telemetry storage for cart data

---

## 👤 Author

**Ahmed Sameh**: AWS Certified Solutions Architect – Associate, and a Computer & Systems Engineering graduate from Ain Shams University.

- LinkedIn: [ahmeddssameh0](https://linkedin.com/in/ahmeddssameh0)
- Credly: [ahmeddssameh0](https://credly.com/users/ahmeddssameh0)
- Email: [ahmeddssameh0@gmail.com](mailto:ahmeddssameh0@gmail.com)

## 📄 License

Released under the MIT License. See [LICENSE](LICENSE).

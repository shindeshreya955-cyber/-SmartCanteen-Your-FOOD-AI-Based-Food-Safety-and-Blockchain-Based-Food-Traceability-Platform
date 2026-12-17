<div align="center">

# 🍽️ SmartCanteen – Your FOOD

### AI-Based Food Safety and Blockchain-Based Food Traceability Platform

**Making College Canteens Safer, Smarter, and More Transparent**

![React](https://img.shields.io/badge/Frontend-React%20%2B%20TypeScript-blue)
![Node.js](https://img.shields.io/badge/Backend-Node.js%20%2B%20Express-green)
![Supabase](https://img.shields.io/badge/Database-Supabase-orange)
![Python](https://img.shields.io/badge/AI-Python%20%2B%20FastAPI-yellow)
![Blockchain](https://img.shields.io/badge/Blockchain-Hyperledger%20Fabric-purple)

</div>

---

## 📌 About The Project

**SmartCanteen – Your FOOD** is an AI-based food safety and blockchain-based food traceability platform designed specifically for college canteens.

The system aims to improve food safety, transparency, and inventory management by monitoring food quality, expiry dates, storage temperature, and delivery information.

It uses Artificial Intelligence to identify potential food safety risks and support demand forecasting. Hyperledger Fabric blockchain technology maintains secure and verifiable food batch records, helping users trace food products from suppliers to students.

Students can scan a QR code or enter a Batch ID to access food information and verify its traceability.

---

## 🌍 The Problem

Traditional college canteens often manage food inventory and safety records manually. This can create several problems:

- **Food Safety Issues:** Difficulty monitoring food quality and storage conditions.
- **Expiry Management:** Expired or near-expiry food items may go unnoticed.
- **Lack of Transparency:** Students cannot easily check food origin and handling details.
- **Manual Record Keeping:** Paper-based records can be difficult to maintain and verify.
- **Inventory Management:** Poor demand estimation can lead to food shortages and wastage.
- **Traceability Issues:** Tracking food products from suppliers to the canteen can be challenging.

---

## 💡 The Solution

SmartCanteen provides a centralized digital platform to improve food safety and traceability.

1. **AI-Based Food Risk Monitoring:** Identifies potential food safety risks using food and temperature-related information.
2. **Blockchain Traceability:** Stores food batch records on Hyperledger Fabric for secure verification.
3. **QR Code Verification:** Allows students to scan QR codes and view food batch information.
4. **Inventory Management:** Helps staff monitor available stock, quantities, and expiry dates.
5. **Temperature Monitoring:** Records storage temperatures and checks them against defined thresholds.
6. **Demand Forecasting:** Uses AI-based analysis to support food demand planning.
7. **Role-Based Dashboards:** Provides separate interfaces for Admin, Manager, Staff, Supplier, and Student.

---

## ✨ Key Features

| Category | Feature | Description |
|---|---|---|
| 🔐 Authentication | Role-Based Access | Separate access for Admin, Manager, Staff, Supplier, and Student. |
| 📊 Dashboard | Operational Dashboard | Displays food inventory, batches, deliveries, alerts, and reports. |
| 🤖 Artificial Intelligence | Food Risk Analysis | Identifies potential food safety risks using available data. |
| 📈 Forecasting | Demand Forecasting | Supports canteen demand planning and inventory decisions. |
| ⛓️ Blockchain | Food Traceability | Maintains verifiable food batch records using Hyperledger Fabric. |
| 📦 Inventory | Stock Management | Tracks food quantities, expiry dates, and inventory status. |
| 🌡️ Temperature | Temperature Monitoring | Records temperature and compares it with defined thresholds. |
| 📷 QR Code | Batch Verification | Allows students to scan QR codes and view food details. |
| 🚚 Supplier | Delivery Management | Allows suppliers to create batches and add delivery information. |
| ⚠️ Alerts | Risk and Mismatch Alerts | Highlights potential safety risks and record mismatches. |
| 📋 Reports | Food Management Reports | Provides operational information for monitoring and review. |

---

## 🛠️ Technology Stack

### Frontend
- **React:** Builds the user interface.
- **TypeScript:** Provides type safety and structured development.
- **Vite:** Frontend development and build tool.
- **HTML, CSS, JavaScript:** Used for page structure, styling, and functionality.
- **React Router:** Handles application navigation.
- **Recharts:** Displays charts and analytical data.
- **ZXing:** Supports QR code scanning.
- **Lucide React:** Provides interface icons.

### Backend
- **Node.js:** Backend JavaScript runtime.
- **Express.js:** Handles backend API requests.
- **TypeScript:** Provides structured backend development.
- **Zod:** Validates incoming data.
- **JWT / Bearer Authentication:** Supports secure API authentication.
- **Helmet:** Adds HTTP security headers.
- **CORS:** Manages cross-origin requests.
- **Rate Limiting:** Helps control excessive API requests.

### Database
- **Supabase:** Backend database and authentication platform.
- **PostgreSQL:** Stores users, food batches, inventory, deliveries, and other operational records.
- **Row Level Security (RLS):** Helps control database access.
- **Supabase Realtime:** Supports database change notifications when configured.

### Artificial Intelligence
- **Python:** AI service development.
- **FastAPI:** Provides AI service APIs.
- **Risk Analysis:** Identifies potential food safety risks.
- **Demand Forecasting:** Supports inventory and demand planning.

### Blockchain
- **Hyperledger Fabric 2.5.16:** Permissioned blockchain network.
- **Go:** Used to develop smart contracts (chaincode).
- **Fabric Gateway Node SDK:** Connects the backend to the Fabric network.
- **Docker:** Runs blockchain network components.
- **WSL:** Supports the local development environment.

---

## 🏗️ System Architecture

SmartCanteen follows a multi-layer architecture connecting the frontend, backend, database, AI service, and blockchain network.

```text
                  ┌──────────────────────┐
                  │       USERS          │
                  │ Admin / Manager      │
                  │ Staff / Supplier     │
                  │ Student              │
                  └──────────┬───────────┘
                             │
                             ▼
                  ┌──────────────────────┐
                  │    REACT FRONTEND    │
                  │  TypeScript + Vite   │
                  │ Dashboards and QR    │
                  └──────────┬───────────┘
                             │
                             ▼
                  ┌──────────────────────┐
                  │   NODE.JS BACKEND    │
                  │     Express.js       │
                  │ Authentication      │
                  │ API and Validation  │
                  └──────────┬───────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
       ┌────────────┐ ┌────────────┐ ┌──────────────┐
       │  SUPABASE  │ │ AI SERVICE │ │  BLOCKCHAIN  │
       │ PostgreSQL │ │ Python     │ │ Hyperledger  │
       │ Auth       │ │ FastAPI    │ │ Fabric       │
       │ Inventory  │ │ Risk       │ │ Chaincode    │
       │ Food Data  │ │ Forecast   │ │ Verification │
       └────────────┘ └────────────┘ └──────────────┘
```

---

## ⚙️ How The System Works

### 1. User Authentication
Users log in through Supabase Authentication. The backend verifies the user's access token and role before providing authorized information.

### 2. Food Batch Creation
Suppliers can create food batches by entering details such as food name, quantity, expiry date, and other relevant information.

### 3. Blockchain Registration
The backend submits the batch information to Hyperledger Fabric through Fabric Gateway. The chaincode processes the transaction, and the committed transaction ID is stored for verification.

### 4. Food Safety Monitoring
Staff can update inventory, record temperature information, and maintain food preparation and hygiene records.

### 5. AI-Based Risk Analysis
The AI service analyzes available food safety information and generates risk indicators to support decision-making.

### 6. Student Verification
Students can scan a QR code or enter a Batch ID to view food details, supplier information, expiry status, and blockchain verification.

### 7. Dashboard Monitoring
Admin and Manager dashboards provide information about inventory, deliveries, food safety alerts, and operational activities.

---

## 👥 User Roles

| Role | Responsibilities |
|---|---|
| **Admin** | Manages users, approvals, dashboards, batches, inventory, reports, and system monitoring. |
| **Manager** | Monitors canteen operations, suppliers, deliveries, risk analysis, and inventory reports. |
| **Staff** | Updates inventory, records temperature, manages deliveries, and maintains hygiene records. |
| **Supplier** | Creates food batches, adds delivery information, and views supplier-related records. |
| **Student** | Scans QR codes or enters Batch IDs to verify food information and traceability. |

---

## ⛓️ Blockchain-Based Food Traceability

Hyperledger Fabric is used to maintain verifiable food batch records.

The blockchain component supports:

- Food batch creation.
- Food traceability event recording.
- Transaction ID generation.
- Batch verification.
- Secure and tamper-resistant transaction history.

The system uses Supabase for operational data management and Hyperledger Fabric for blockchain-based transaction records and verification.

---

## 🤖 AI-Based Food Safety

The AI service is developed using Python and FastAPI.

Its main functions include:

- Food safety risk indicators.
- Temperature-related risk analysis.
- Expiry-related monitoring support.
- Demand forecasting.
- Supporting better inventory decisions.

**Note:** AI risk scores are indicators for human review. They do not independently prove food contamination or fraud.

---

## 📷 QR Code-Based Verification

The QR code feature makes food information accessible to students.

Students can:

1. Scan the food batch QR code.
2. Open the public verification page.
3. View the food name and batch information.
4. Check quantity and expiry status.
5. View supplier and delivery information.
6. Check temperature and risk indicators.
7. Verify the blockchain transaction status.

---

## 🔒 Security Features

SmartCanteen includes multiple security mechanisms:

- Supabase Authentication.
- JWT / Bearer token verification.
- Role-based access control.
- Supabase Row Level Security.
- Zod request validation.
- CORS configuration.
- Helmet security headers.
- API rate limiting.
- Controlled public data access.

---

## 🚀 Local Development Setup

### Prerequisites

Install the following tools before running the project:

- Node.js and npm.
- Python.
- Docker.
- WSL (for the local Fabric environment).
- Supabase project.
- Hyperledger Fabric development environment.

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd <your-project-folder>
```

### 2. Install Frontend Dependencies

Navigate to the frontend directory and run:

```bash
npm install
```

### 3. Configure Environment Variables

Create the required environment configuration files for the frontend, backend, AI service, and Supabase.

Add the necessary database credentials, authentication configuration, and service connection details.

**Important:** Never upload passwords, private keys, API secrets, or other sensitive credentials to GitHub.

### 4. Start the Frontend

```bash
npm run dev
```

Frontend:

`http://localhost:5173`

### 5. Start the Backend

Start the Express.js backend using the development command configured in its package.json.

Backend:

`http://localhost:4000`

### 6. Start the AI Service

Run the FastAPI service using the configured Python environment.

AI Service:

`http://127.0.0.1:8000`

### 7. Start the Blockchain Network

Start the configured Hyperledger Fabric network and ensure that the required peers, orderer, identities, and chaincode are available.

---

## 🌐 Application Services

| Component | Technology | Local Address |
|---|---|---|
| Frontend | React + Vite | `http://localhost:5173` |
| Backend | Node.js + Express | `http://localhost:4000` |
| AI Service | Python + FastAPI | `http://127.0.0.1:8000` |
| Database | Supabase | Hosted PostgreSQL |
| Blockchain | Hyperledger Fabric | Local Permissioned Network |

---

## 🎯 Expected Outcomes

- Improved food safety monitoring in college canteens.
- Better management of food inventory and expiry dates.
- Transparent food traceability.
- Secure blockchain-based batch verification.
- Easy QR code-based access to food information.
- AI-supported food risk identification.
- Better demand planning and reduced food wastage.

---

## 🔮 Future Scope

- Integration with IoT temperature sensors.
- Automated food storage monitoring.
- Advanced AI-based food quality analysis.
- Mobile application for students and canteen staff.
- Automated notifications for expiry and temperature alerts.
- Advanced demand forecasting.
- Integration with additional food suppliers and canteens.

---

## 📄 Conclusion

SmartCanteen – Your FOOD combines Artificial Intelligence, Blockchain Technology, and Web Development to improve food safety and traceability in college canteens.

By providing digital food monitoring, inventory management, QR-based verification, and secure blockchain records, the platform aims to create a safer and more transparent canteen environment for students, staff, suppliers, and administrators.

---

<div align="center">

**SmartCanteen – Your FOOD**

*Smart Food Monitoring. Secure Traceability. Safer Canteens.*

</div>

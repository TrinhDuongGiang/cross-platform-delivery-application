# SFlash – Cross-Platform Delivery Application

SFlash is a cross-platform delivery management application designed to connect customers, shippers, and administrators in one integrated system. It supports delivery order management, shipment tracking, shipper operations, administrative management, and AI-powered assistance.

## Application Screenshots

### Customer Application

[![SFlash Customer Interface](./screenshots/customer.png)](./screenshots/customer.png)

*Click the image to view the full-size screenshot.*

### Shipper Application

[![SFlash Shipper Interface](./screenshots/shipper.png)](./screenshots/shipper.png)

*Click the image to view the full-size screenshot.*

---

## Table of Contents

- [Overview](#overview)
- [System Modules](#system-modules)
  - [Customer Module](#1-customer-module)
  - [Shipper Module](#2-shipper-module)
  - [Administrator Module](#3-administrator-module)
- [Technology Stack](#technology-stack)
- [Repository Structure](#repository-structure)
- [Installation and Setup](#installation-and-setup)
  - [Prerequisites](#1-prerequisites)
  - [Clone the Repository](#2-clone-the-repository)
  - [Backend Setup](#3-backend-setup)
  - [Frontend Setup](#4-frontend-setup)
- [Environment Configuration](#environment-configuration)
- [Running the Application](#running-the-application)
- [Testing](#testing)
- [Security](#security)

## Overview

SFlash is organized into two main components:

- **Frontend:** A mobile application developed with React Native, Expo, and TypeScript.
- **Backend:** A Node.js and Express.js server that provides APIs, authentication, data management, and integrations with external services.

The system supports three primary user roles:

| Module | Description |
|---|---|
| Customer | Creates delivery orders and monitors shipments. |
| Shipper | Manages delivery activities and receives operational recommendations. |
| Administrator | Oversees users, orders, and delivery operations. |

## System Modules

### 1. Customer Module

The Customer module provides delivery services and account management functions.

- User registration and login.
- Password recovery and reset.
- Customer home screen.
- Delivery order creation.
- Order history and order details.
- Shipment status tracking.
- AI-powered assistant.
- Profile management.
- Application settings.

### 2. Shipper Module

The Shipper module supports delivery personnel in managing their delivery activities.

- Shipper registration and login.
- Shipper dashboard.
- Delivery order information and details.
- Delivery task management.
- Smart Shift analysis and recommendations.
- Location search.
- AI-powered assistant.
- Profile management.
- Application settings.

**Smart Shift** provides decision-support analysis for identifying orders that are approaching or have exceeded their expected delivery time. It considers remaining time and delivery distance to help shippers prioritize their work. The feature provides recommendations rather than automatically assigning or dispatching orders.

### 3. Administrator Module

The Administrator module provides management and monitoring capabilities.

- Administrative dashboard.
- Customer management.
- Shipper management.
- Order management.
- Order details and delivery information.
- Shipper assignment.
- Reports and analytical information.
- Profile management.
- Application settings.

## Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| React Native | Cross-platform mobile application development |
| Expo | Mobile application development and build tooling |
| TypeScript | Static typing and maintainable application code |
| React Navigation | Screen navigation |
| NativeWind | Utility-based styling |
| Axios | HTTP requests and API communication |

### Backend

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express.js | REST API development |
| Firebase Authentication | User authentication |
| Firebase Realtime Database | Data storage and synchronization |
| JSON Web Token (JWT) | Token-based authentication |
| Socket.IO | Real-time communication |
| Cloudinary | Image storage and management |
| Google Gemini API | AI-powered functionality |
| OpenStreetMap services | Location and map-related functionality |

## Repository Structure

The repository combines the frontend and backend into a single project.

```text
cross-platform-delivery-application/
│
├── app_econ-shipping/                 # Frontend application
│   │
│   ├── android/                       # Android native project
│   ├── ios/                           # iOS native project
│   ├── assets/                        # Application assets
│   │
│   ├── src/
│   │   ├── assets/
│   │   │   └── images/                # Image resources
│   │   │
│   │   ├── config/                    # Application configuration
│   │   ├── navigation/                # Navigation configuration
│   │   │
│   │   ├── screens/
│   │   │   ├── Page/
│   │   │   │   ├── Admin/             # Administrator screens
│   │   │   │   ├── Customer/          # Customer screens and components
│   │   │   │   └── Shipper/           # Shipper screens
│   │   │   │
│   │   │   └── auth/                  # Authentication screens
│   │   │
│   │   └── services/                  # API and application services
│   │
│   ├── App.tsx                        # Application entry point
│   ├── App.web.tsx                    # Web entry point
│   ├── app.json                       # Expo configuration
│   ├── package.json                   # Frontend dependencies and scripts
│   ├── tsconfig.json                  # TypeScript configuration
│   └── .env.example                   # Frontend environment template
│
├── app_econ-shipping_server/          # Backend application
│   │
│   ├── scripts/                       # Utility and maintenance scripts
│   │
│   ├── src/
│   │   ├── config/                    # Firebase and service configuration
│   │   │
│   │   ├── controllers/
│   │   │   ├── admin/                 # Administrator controllers
│   │   │   ├── auth/                  # Authentication controllers
│   │   │   ├── customer/              # Customer controllers
│   │   │   ├── order/                 # Order controllers
│   │   │   ├── shipper/               # Shipper controllers
│   │   │   └── user/                  # User controllers
│   │   │
│   │   ├── data/
│   │   │   └── img/                  # Image-related resources
│   │   │
│   │   ├── middleware/                # Request processing middleware
│   │   │
│   │   ├── models/
│   │   │   └── auth/                 # Authentication models
│   │   │
│   │   ├── routes/
│   │   │   ├── admin/                # Administrator routes
│   │   │   ├── auth/                 # Authentication routes
│   │   │   ├── customer/             # Customer routes
│   │   │   ├── order/                # Order routes
│   │   │   ├── shipper/              # Shipper routes
│   │   │   └── user/                 # User routes
│   │   │
│   │   ├── services/                  # Business logic and integrations
│   │   └── utils/                     # Shared utility functions
│   │
│   ├── tests/                         # Backend test files
│   ├── package.json                   # Backend dependencies and scripts
│   └── .env.example                   # Backend environment template
│
├── screenshots/
│   ├── customer.png                   # Customer application screenshot
│   └── shipper.png                    # Shipper application screenshot
│
├── .gitignore                         # Root Git ignore rules
└── README.md                          # Project documentation
```

## Installation and Setup

### 1. Prerequisites

Install the following tools before setting up the project:

- **Node.js and npm:** JavaScript runtime and package manager.
- **Git:** Source code version control.
- **Expo Go:** For running the application on a compatible mobile device.
- **Android Studio:** Required for Android emulator development.
- **Firebase project:** Required for authentication and database services.
- **Cloudinary account:** Required for image management.
- **Google Gemini API key:** Required for AI-powered functionality.

Verify the installed versions:

```bash
node -v
npm -v
git --version
```

### 2. Clone the Repository

Clone the project from GitHub:

```bash
git clone https://github.com/TrinhDuongGiang/cross-platform-delivery-application.git
```

Navigate to the project directory:

```bash
cd cross-platform-delivery-application
```

### 3. Backend Setup

**Step 1: Navigate to the backend directory.**

```bash
cd app_econ-shipping_server
```

**Step 2: Install dependencies.**

```bash
npm install
```

**Step 3: Create the local environment file.**

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

On macOS or Linux:

```bash
cp .env.example .env
```

**Step 4: Configure the environment variables.**

Open the newly created `.env` file and provide the required Firebase, JWT, Cloudinary, and Gemini configuration values.

**Step 5: Configure Firebase credentials.**

- Create or select a Firebase project.
- Enable the required Firebase services.
- Configure Firebase Realtime Database.
- Generate a service account credential file.
- Place the credential file at the path configured by `FIREBASE_SERVICE_ACCOUNT_PATH`.
- Ensure that the credential file is not committed to Git.

**Step 6: Start the backend.**

Check the available scripts in `package.json`:

```bash
npm run
```

Run the appropriate development or start script defined in the backend package configuration.

### 4. Frontend Setup

**Step 1: Open another terminal and navigate to the frontend directory.**

From the repository root:

```bash
cd app_econ-shipping
```

**Step 2: Install dependencies.**

```bash
npm install
```

**Step 3: Create the local environment file.**

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

On macOS or Linux:

```bash
cp .env.example .env
```

**Step 4: Configure the backend API URL.**

Open `.env` and configure:

```env
EXPO_PUBLIC_API_URL=https://your-backend-service-url
```

Replace the example URL with the actual backend service address. For local development, use the appropriate address accessible from the selected device or emulator.

**Step 5: Start the Expo development server.**

```bash
npx expo start
```

Follow the Expo CLI instructions to open the application on a compatible device or emulator.

## Environment Configuration

The frontend and backend use separate environment files. Both `.env.example` files are provided as templates.

### Frontend Variables

| Variable | Description |
|---|---|
| `EXPO_PUBLIC_API_URL` | Base URL of the backend API |

### Backend Variables

| Variable | Description |
|---|---|
| `PORT` | Port used by the backend server |
| `FIREBASE_DATABASE_URL` | Firebase Realtime Database URL |
| `FIREBASE_SERVICE_ACCOUNT_PATH` | Path to the Firebase service account credential file |
| `FIREBASE_WEB_API_KEY` | Firebase Web API key |
| `JWT_SECRET` | Secret used for JWT signing |
| `DELIVERY_OTP_SECRET` | Optional secret for delivery OTP functionality |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |
| `GEMINI_API_KEY` | Google Gemini API key |
| `GEMINI_MODEL` | Gemini model identifier |
| `NOMINATIM_CONTACT_EMAIL` | Optional contact email for Nominatim requests |

Refer to each component's `.env.example` file for the complete variable names and placeholder values.

## Running the Application

The frontend and backend must run independently.

**Terminal 1 – Backend**

Navigate to the backend directory:

```bash
cd app_econ-shipping_server
```

Run the appropriate start script defined in its `package.json`.

**Terminal 2 – Frontend**

Navigate to the frontend directory:

```bash
cd app_econ-shipping
```

Start Expo:

```bash
npx expo start
```

Make sure the frontend API URL points to the running backend or the deployed backend service.

## Testing

### Frontend

The frontend includes a configuration validation test.

Run the test from the frontend directory:

```bash
npm test
```

### Backend

Backend test files are located in:

```text
app_econ-shipping_server/tests/
```

Refer to the backend `package.json` for the available test scripts.

## Security

To protect application credentials and configuration:

- Never commit `.env` files.
- Never commit Firebase service account JSON files.
- Do not expose JWT secrets or private API keys.
- Keep local credentials outside version control.
- Use `.env.example` files with placeholder values when sharing configuration templates.

The repository includes Git ignore rules to help prevent sensitive files, dependencies, and local build artifacts from being committed.

---

**Repository:** [SFlash – Cross-Platform Delivery Application](https://github.com/TrinhDuongGiang/cross-platform-delivery-application)

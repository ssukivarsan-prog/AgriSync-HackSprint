# AgriSync – AI-Powered IoT-Based Smart Agriculture Monitoring and Decision Support System

**Event:** HackSprint  
**Team Name:** BITZAPP  
**Project ID:** HS106  
**Team ID:** 208  
**Project Domain:** Artificial Intelligence, Internet of Things, Embedded Systems and Precision Agriculture

---

## Problem Statement

Agricultural productivity is significantly affected by unpredictable climatic conditions, declining soil fertility, inefficient irrigation practices, crop diseases, pest infestations, and inadequate access to timely agricultural guidance.

Conventional farming practices rely heavily on periodic soil testing, manual crop inspection, regional weather forecasts, and individual farming experience. These approaches often fail to provide timely, field-specific insights, resulting in delayed identification of agricultural risks, excessive resource consumption, increased cultivation expenses, and preventable crop losses.

Existing digital agricultural solutions frequently address individual challenges independently, creating a fragmented decision-making process. Farmers are required to depend on multiple platforms for soil analysis, crop disease identification, weather information, and cultivation recommendations.

Small and marginal farmers also face challenges related to affordability, limited internet connectivity, digital literacy, and accessibility to agricultural expertise.

Therefore, there is a need for a portable, field-deployable, and intelligent agricultural decision-support system that integrates real-world field measurements, artificial intelligence, and environmental intelligence to deliver practical, accessible, and context-aware farming recommendations.

---

## Description

AgriSync is a portable, field-deployable IoT and AI-powered agricultural decision-support system designed to enable precision agriculture, resource optimization, and climate-resilient farming through edge-oriented intelligence.

The system integrates an STM32 Nucleo-based embedded sensing unit with agricultural sensors to collect soil moisture, pH, nitrogen, phosphorus, potassium (NPK), soil temperature, atmospheric temperature, and humidity measurements.

Unlike permanently installed monitoring systems, its portable hardware architecture enables representative spatial sampling across multiple locations within an agricultural field. LoRa-based wireless communication supports low-power transmission of field measurements.

The artificial intelligence architecture incorporates MobileNetV3-based computer vision for crop-health screening, including disease, pest, and nutrient-deficiency analysis. XGBoost-based machine learning supports structured agricultural data analysis and field-level risk assessment.

Through multimodal data fusion, AgriSync combines sensor measurements, crop images, weather information, crop growth stages, previous cropping patterns, farm history, and farmer observations to generate context-aware agricultural insights.

The system supports irrigation planning, nutrient management, crop-health assessment, environmental risk identification, and pre-sowing crop suitability recommendations.

A cross-platform Flutter application provides a farmer-centric interface for accessing agricultural insights and recommendations. A FastAPI-based backend manages data processing, AI inference, application communication, and advisory services.

The Village Officer Admin Portal supports centralized agricultural monitoring, while Twilio-based voice advisory integration aims to improve accessibility for farmers who face digital literacy and language barriers.

Its edge-oriented architecture is designed to reduce dependence on continuous cloud connectivity, making the solution adaptable to connectivity-constrained agricultural environments.

By combining portable hardware, embedded systems, artificial intelligence, and accessible digital services, AgriSync bridges the gap between agricultural data collection and practical decision-making, supporting sustainable, resource-efficient, and climate-resilient farming.

---

## Key Features

- **Portable Multi-Parameter Field Sensing:** An STM32-based portable sensing unit for collecting soil moisture, pH, NPK, soil temperature, atmospheric temperature, and humidity measurements across representative field locations.

- **AI-Powered Crop Health Diagnostics:** Computer vision-based disease screening, pest identification, nutrient-deficiency analysis, and image segmentation to support early identification of potential crop-health risks.

- **Intelligent Field Risk Assessment:** XGBoost-based machine learning for analysing structured soil and environmental data to identify potential agricultural risks and support informed interventions.

- **Multimodal Contextual Intelligence:** Integration of sensor measurements, crop images, weather information, crop growth stages, farm history, and farmer observations to generate context-aware agricultural recommendations.

- **Climate-Aware Resource Management:** Field-specific decision support for irrigation planning, nutrient management, water stress, heat stress, and weather-related agricultural risks.

- **Pre-Sowing Crop Intelligence:** Crop suitability and cropping-pattern recommendations based on soil characteristics, seasonal conditions, water availability, and previous cultivation history.

- **Edge Intelligence and LoRa Communication:** Edge-oriented processing architecture combined with low-power wireless communication for agricultural environments with limited internet connectivity.

- **Accessible Agricultural Advisory Platform:** A cross-platform Flutter application, Village Officer Admin Portal, and Twilio-based voice advisory integration designed to improve the accessibility of agricultural intelligence.

---

## Technologies Used

### Programming Languages

| Technology | Application |
|------------|-------------|
| Python | Artificial intelligence, machine learning, backend development and data processing |
| Embedded C | Microcontroller programming and sensor interfacing |
| Dart | Cross-platform application development |

### Frontend and Backend

| Technology | Application |
|------------|-------------|
| Flutter | Mobile, web and desktop application development |
| FastAPI | Backend services and REST API development |
| Uvicorn | ASGI application server |
| REST APIs | Application communication and service integration |
| Swagger UI | Interactive API documentation and testing |

### Artificial Intelligence and Machine Learning

| Technology | Application |
|------------|-------------|
| MobileNetV3 | AI-powered crop-image analysis |
| XGBoost | Structured agricultural data analysis and risk assessment |
| PyTorch | Deep learning model development and inference |
| Computer Vision | Disease, pest, nutrient-deficiency and segmentation analysis |
| Multimodal Data Fusion | Context-aware agricultural intelligence |
| Edge Computing | Localized and connectivity-aware processing architecture |

### Hardware and Embedded Systems

| Component | Application |
|-----------|-------------|
| STM32 Nucleo | Embedded processing and sensor data acquisition |
| Soil Moisture Sensor | Soil moisture monitoring |
| Soil pH Sensor | Soil acidity and alkalinity assessment |
| NPK Sensor | Soil nutrient-level assessment |
| Soil Temperature Sensor | Soil thermal condition monitoring |
| Atmospheric Temperature and Humidity Sensor | Environmental condition monitoring |
| LoRa Communication Modules | Low-power wireless field communication |
| Portable Hardware Enclosure | Field deployment and representative spatial sampling |

### External Services and Communication

| Technology | Application |
|------------|-------------|
| Weather APIs | Weather information and environmental forecasts |
| Twilio | Voice call and agricultural advisory integration |
| ngrok | Public webhook tunnelling for communication services |

---

## Tools Used

| Tool | Purpose |
|------|---------|
| Visual Studio Code | Software and application development |
| STM32CubeIDE | Embedded firmware development |
| STM32CubeMX | Microcontroller configuration and peripheral initialization |
| Flutter SDK | Cross-platform application development and testing |
| Python Development Environment | Artificial intelligence and machine learning development |
| Swagger UI | API validation and interactive testing |
| Twilio Console | Voice communication configuration |
| ngrok | Webhook tunnelling and integration testing |
| Git | Distributed version control |
| GitHub | Source code management, documentation and collaborative development |

---

## Team Members

**Team Name:** BITZAPP  
**Project ID:** HS106  
**Team ID:** 208  
**Team Size:** 6 Members

| Name             | Roll Number  |                                           Role                                      |
|------------------|--------------|-------------------------------------------------------------------------------------|
| Prasanna G G     | 7376241CS326 | Software Architecture, Backend Development and System Integration (CSE)             |
| Sukivarsan S     | 7376242AL199 | AI/ML Engineering, Computer Vision and Edge Intelligence (AI & ML)                  |
| Priyanka R       | 7376241CS330 | Frontend Development, UI/UX Engineering and Application Integration (CSE)           |
| Kavipriya S      | 7376241CS234 | Software Development, API Integration and Quality Assurance (CSE)                   |
| Santhosh Kumar K | 7376251ME147 | Mechanical Design, Portable Enclosure and Field Deployment Engineering (Mechanical) |
| Divesh N M       | 7376251EI113 | Embedded Systems, Sensor Instrumentation and IoT Hardware Integration (E&I)         |

---

## How to Run

### Prerequisites

Ensure that the following software and development tools are installed before proceeding:

- **Python:** 3.10+ (Tested on 3.14)
- **Flutter:** 3.20+ (Tested on 3.41.4)
- **Git:** For repository cloning and version control
- **ngrok:** Optional, for real phone call webhooks
- **STM32CubeIDE:** For embedded firmware development and hardware configuration
- **Android SDK:** Required for Android application development and execution

### 1. Clone the Repository

Clone the AgriSync-HackSprint repository to your local machine.

```bash
git clone https://github.com/ssukivarsan-prog/AgriSync-HackSprint.git
cd AgriSync-HackSprint
```

### 2. Configure the Environment

Create the environment configuration file using the provided template.

**Linux / macOS**

```bash
cp .env.example .env
```

**Windows PowerShell**

```powershell
Copy-Item .env.example .env
```

Configure the `.env` file with the required Twilio credentials and server configuration for voice call functionality.

```env
TWILIO_ACCOUNT_SID=your_account_sid
TWILIO_AUTH_TOKEN=your_auth_token
TWILIO_PHONE_NUMBER=+1XXXXXXXXXX
PUBLIC_SERVER_URL=https://your-ngrok-url.ngrok-free.app
DEFAULT_CALL_LANGUAGE=ta
```

The Twilio and public server configurations are required when enabling real phone call functionality.

**Security Note:** Never commit actual API credentials, authentication tokens, or the `.env` file to the public repository.

### 3. Set Up the Python Environment

Creating a virtual environment is recommended to isolate project dependencies.

```bash
python -m venv .venv
```

**Windows PowerShell**

```powershell
.\.venv\Scripts\Activate.ps1
```

**Linux / macOS**

```bash
source .venv/bin/activate
```

Install the required backend libraries and machine learning dependencies.

```bash
python -m pip install --upgrade pip
python -m pip install -r backend/requirements.txt
```

### 4. Download Model Weights

The trained model `.pt` files are excluded from Git due to their file size.

Download the required model weights from the original AgriSync [Releases](https://github.com/ssukivarsan-prog/AgriSync/releases) page and place them in their corresponding model directories.

The expected directory structure is:

```text
models/
├── disease/
│   └── disease_model_v1.pt
├── pest/
│   └── pest_model_v1.pt
├── nutrient/
│   └── nutrient_model_v1.pt
├── segmentation/
│   └── seg_model_v1.pt
└── diagnostic/
    └── (auto-trains on first run)
```

| Model | Purpose |
|-------|---------|
| Disease Model | Crop disease screening |
| Pest Model | Pest identification |
| Nutrient Model | Nutrient-deficiency analysis |
| Segmentation Model | Crop-image region segmentation |
| Diagnostic Model | Structured agricultural data analysis |

Ensure that the required model weights are available before initiating AI-powered crop diagnostics.

### 5. Start the Backend Server

From the project root directory, launch the FastAPI backend using Uvicorn.

```bash
python -m uvicorn backend.main:app --host 0.0.0.0 --port 8000
```

Alternatively, use the convenience launcher:

```bash
python start_server.py
```

Once the backend server is running, the following endpoints are available:

| URL | Purpose |
|-----|---------|
| http://localhost:8000/docs | Interactive Swagger API Documentation |
| http://localhost:8000/api/health | Backend Health Check |
| http://localhost:8000/admin | Village Officer Admin Portal |

Keep the backend server running while using the frontend application.

### 6. Launch the Flutter Application

Open a separate terminal from the project root directory and navigate to the frontend directory.

```bash
cd frontend
flutter pub get
```

Check the Flutter development environment:

```bash
flutter doctor
```

Identify available devices:

```bash
flutter devices
```

Run the application on the preferred platform.

**Android Device or Emulator**

```bash
flutter run -d android
```

If the Android device is not automatically selected, use its device ID from `flutter devices`.

```bash
flutter run -d <device-id>
```

**Chrome / Web**

```bash
flutter run -d chrome
```

**Windows Desktop**

```bash
flutter run -d windows
```

### 7. Configure Backend Connectivity

Set the **Server URL** in the Flutter application settings according to the device being used.

| Connection Type | Server URL |
|-----------------|------------|
| Web / Desktop | `http://127.0.0.1:8000/api` |
| Android Emulator | `http://10.0.2.2:8000/api` |
| USB with ADB Reverse | `http://127.0.0.1:8000/api` |
| Wi-Fi Connected Device | `http://<your-local-ip>:8000/api` |

For a physical Android device connected through USB with USB debugging enabled, configure ADB reverse port forwarding:

```bash
adb reverse tcp:8000 tcp:8000
```

For Wi-Fi connectivity, ensure that the mobile device and backend server are connected to the same network.

Verify that the configured server address is accessible from the device and that the system firewall permits the required local connection.

### 8. Enable Voice Call Integration (Optional)

To enable real phone call webhooks, expose the local backend server using ngrok.

```bash
ngrok http 8000
```

Copy the generated public HTTPS URL and update the following variable in the `.env` file:

```env
PUBLIC_SERVER_URL=https://your-ngrok-url.ngrok-free.app
```

Ensure that the Twilio account credentials and registered phone number are correctly configured.

Configure the corresponding Twilio webhook settings according to the backend voice endpoints and restart the backend server.

Voice advisory functionality requires valid Twilio credentials, an active public webhook URL, and internet connectivity.

### 9. Hardware Setup and Field Deployment

The hardware subsystem consists of an STM32 Nucleo-based embedded sensing unit, agricultural sensors, LoRa communication modules, and a portable field-deployment enclosure.

The hardware setup involves:

1. Connecting the agricultural sensors to the STM32-based sensing unit according to the project-specific circuit configuration.
2. Configuring the microcontroller peripherals using STM32CubeMX.
3. Building and uploading the embedded firmware using STM32CubeIDE.
4. Calibrating the sensors according to their specifications and measurement requirements.
5. Configuring LoRa communication between the transmitting and receiving units.
6. Verifying sensor data acquisition and communication.
7. Integrating the acquired field measurements with the agricultural decision-support platform.

Hardware configuration must follow the actual circuit design, sensor specifications, firmware configuration, and communication parameters used in the prototype.

### 10. Verify the Application

After completing the setup, verify the following components:

- Backend availability through the health-check endpoint.
- Availability of the required AI model weights.
- Successful connection between the Flutter application and backend server.
- Crop-image processing and AI-powered diagnostics.
- Structured agricultural data processing.
- Sensor data acquisition and communication, when hardware is connected.
- Village Officer Admin Portal functionality.
- Voice advisory integration, if Twilio and ngrok are configured.

The AgriSync platform can now be used for local execution, agricultural diagnostics, API testing, system integration, and prototype demonstration, subject to the availability of the required hardware, model weights, dependencies, and service configurations.

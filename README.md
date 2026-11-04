# SmartBin+ – IoT-Based Smart Waste Management System

SmartBin+ is an IoT-based waste-management project designed to monitor waste-bin fill levels using an ESP32 and ultrasonic sensors. Sensor readings are sent to the application and displayed through a web dashboard to support bin monitoring and more informed waste collection.

## Project repository

[View the SmartBin+ source code on GitHub](https://github.com/awesomeizing/SmartBin-)

## Technology and components

- React, TypeScript and Vite web application
- ESP32 microcontroller and ultrasonic sensor-based distance measurement
- Firebase integration for application data
- API endpoints for telemetry and related application operations
- Four-bin monitoring configuration documented in the project

## Run locally

1. Install Node.js (LTS recommended).
2. Clone the repository:

   ```bash
   git clone https://github.com/awesomeizing/SmartBin-.git
   cd SmartBin-
   ```

3. Install dependencies using `npm install`.
4. Configure the required environment variables using the deployment documentation. Do not commit real credentials or private keys.
5. Start the Vite development server using `npm run dev`.
6. Create a production build using `npm run build`.

## Project documentation

- [Appendix IV – GitHub repository and deployment details](docs/APPENDIX-IV-GITHUB-AND-DEPLOYMENT.md)
- [Production deployment checklist](DEPLOYMENT.md)
- [IoT setup guide](docs/IOT_SETUP.md)
- [Testing documentation](TESTING.md)
- [System architecture](PHASE-1-ARCHITECTURE.md)

## Deployment

Vercel is the recommended platform for deploying the complete application because the project includes server-side API functionality as well as a Vite frontend. GitHub Pages can host only a static frontend build; backend/API and live IoT functionality must be hosted separately. See [DEPLOYMENT.md](DEPLOYMENT.md) for the project-specific setup.

## Security

Never commit `.env` files, Firebase service-account credentials, device API keys, Wi-Fi passwords or other secrets. Configure deployment secrets in the hosting provider's environment-variable settings.

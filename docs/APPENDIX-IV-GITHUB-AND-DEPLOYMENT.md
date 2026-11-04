# APPENDIX – IV
## GitHub Repository and Deployment Details

### 1. GitHub repository link

**Project title:** SmartBin+ – IoT-Based Smart Waste Management System

**GitHub repository:** https://github.com/awesomeizing/SmartBin-

The above public GitHub repository contains the SmartBin+ project source code and supporting project files. The repository includes the React and TypeScript frontend, Vite configuration, API endpoints, Firebase-related configuration, ESP32 firmware, hardware documentation, and deployment/testing guides.

**Final project report:** The final printed project report, including the plagiarism report and other required institutional documents, should be submitted separately with this appendix. It is not currently included in this repository as a verified final-report file.

### 2. Repository screenshot and project description

**Screenshot evidence to be inserted:** Add a screenshot of the GitHub repository's main page showing the repository name, owner, branch, and project files.

Suggested screenshot:
- Open https://github.com/awesomeizing/SmartBin-
- Ensure the repository name and the main-branch file listing are visible.
- Capture the screen and save the image as `docs/appendix-iv-github-screenshot.png`.
- Add that image to the repository and replace the placeholder below with the actual screenshot.

![Screenshot of the SmartBin+ GitHub repository](appendix-iv-github-screenshot.png)

*Figure IV.1: GitHub repository of SmartBin+, showing the project source code and supporting files. Insert the actual repository screenshot at the image path above before final report printing.*

**Brief description of the project**

SmartBin+ is an IoT-based smart waste-management system designed to monitor waste-bin fill levels and support more efficient waste collection. The system uses an ESP32 microcontroller and ultrasonic sensors to measure the distance between the sensor and the waste inside each bin. The readings are sent to the application, where the dashboard presents bin status and fill-level information. The project also includes a web interface, telemetry API and Firebase integration for data handling. The repository documents a four-bin setup, device firmware, hardware configuration, testing and deployment.

### 3. Steps to deploy the project using GitHub

The SmartBin+ repository is connected to a Vite-based React application and includes server-side API endpoints and IoT telemetry functionality. **Vercel is the recommended deployment platform for the complete application.** GitHub Pages can host a static frontend build only; it does not run the project's server-side API endpoints or replace Firebase and IoT configuration.

#### A. Deploy using Vercel through GitHub (recommended)

1. Ensure the latest working project code is committed and pushed to the `main` branch of the GitHub repository.
2. Sign in to [Vercel](https://vercel.com/) using a GitHub account.
3. Select **Add New → Project**.
4. Import the repository: `awesomeizing/SmartBin-`.
5. Confirm the project framework/build settings. The repository uses Vite; the package scripts define:
   - Build command: `npm run build`
   - Output directory: `dist`
   - Install command: `npm install` (or the package manager's lockfile-matched install command).
6. Open **Project Settings → Environment Variables** in Vercel.
7. Configure the Firebase frontend variables required by the application:
   - `VITE_FIREBASE_API_KEY`
   - `VITE_FIREBASE_AUTH_DOMAIN`
   - `VITE_FIREBASE_DATABASE_URL`
   - `VITE_FIREBASE_PROJECT_ID`
   - `VITE_FIREBASE_STORAGE_BUCKET`
   - `VITE_FIREBASE_MESSAGING_SENDER_ID`
   - `VITE_FIREBASE_APP_ID`
   - `VITE_SMARTBIN_DEMO_MODE` (set according to the intended deployment mode; the production deployment checklist specifies `false` for live mode).
8. Configure the server-side variables required by the deployed API, as applicable:
   - `FIREBASE_DATABASE_URL`
   - `FIREBASE_SERVICE_ACCOUNT_JSON`
   - `IOT_DEVICE_API_KEY`
   - `RESEND_API_KEY`
   - `ALERT_FROM_EMAIL`
9. Keep service-account JSON, device API keys and email-service keys server-side. Do not place them in `VITE_` variables, commit them to Git, or expose them in frontend code.
10. Click **Deploy** and wait for the build and deployment to complete.
11. Open the generated Vercel URL and test the application. Verify the dashboard, Firebase connection, API routes and device telemetry according to the repository's `DEPLOYMENT.md` checklist.
12. For subsequent updates, push commits to the connected GitHub branch. Vercel can automatically build and deploy the new commit.

For the complete project-specific environment setup and ESP32 configuration, refer to [DEPLOYMENT.md](../DEPLOYMENT.md).

#### B. Deploy a static frontend using GitHub Pages (limited use)

GitHub Pages serves static files. It cannot execute the SmartBin+ server-side API endpoints, telemetry processing, or server-side Firebase administration. Use this option only if a static/demo frontend is sufficient and the required backend services are hosted separately.

1. In the local project folder, install dependencies:
   ```bash
   npm install
   ```
2. Build the frontend:
   ```bash
   npm run build
   ```
3. Confirm that the production files are generated in the `dist` directory.
4. Push the source code to the GitHub repository.
5. In GitHub, open **Settings → Pages**.
6. Select **Deploy from a branch** only if you have committed the generated static site to a suitable publishing branch/folder, or configure a GitHub Actions workflow to build the Vite project and publish the `dist` directory.
7. Save the Pages configuration and wait for the deployment workflow to finish.
8. Open the GitHub Pages URL shown in the Pages settings and test the static frontend.

**Important:** The repository's Vite configuration currently uses `base: './'`. If the site is published under a GitHub project subpath, verify that all assets and routes load correctly at that URL. Configure the Vite base path and client-side routing fallback as needed. The API and live IoT features must remain hosted on a compatible backend; GitHub Pages alone is not a complete SmartBin+ deployment.

### 4. Additional settings and requirements

1. **Repository access:** Keep the repository public so project evaluators can access the source code without requesting permission.
2. **Environment variables:** Add the required Firebase and server-side environment variables in the deployment platform. Never commit real credentials or private keys.
3. **Firebase configuration:** Create/verify the Firebase project and Realtime Database, enable the authentication method required by the application, and apply the repository's database security rules after reviewing them for the intended deployment.
4. **ESP32 configuration:** Configure Wi-Fi credentials, the device API key and the deployed telemetry endpoint in the firmware before flashing the ESP32.
5. **Production verification:** Test all four bin readings, live/offline status, fill-level updates, authentication and alert functionality where configured. Follow the checks in `DEPLOYMENT.md`.
6. **Screenshot evidence:** Insert the actual GitHub repository screenshot at the image path specified in Section 2 before including this appendix in the final printed report.
7. **Final report and plagiarism report:** Keep the final approved report and its plagiarism report with the institutional submission. Add them to the repository only if permitted by the department and ensure no confidential information is exposed.
8. **GitHub Pages limitation:** No additional GitHub Pages setting can make it run server-side API code. Use Vercel or another backend-capable hosting platform for the complete application.

### Conclusion

The SmartBin+ source code is maintained in a public GitHub repository. Vercel is the recommended platform for deploying the complete web application because the project includes server-side API functionality in addition to its Vite frontend. GitHub Pages may be used for a static frontend demonstration only, with backend services hosted separately. Deployment requires the appropriate Firebase settings, protected server-side environment variables, ESP32 endpoint configuration and functional testing. The actual GitHub screenshot must be inserted as evidence before final submission.

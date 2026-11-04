# APPENDIX – IV
## GitHub Repository and Deployment Details

### 1. GitHub Repository Link

**Project:** SmartBin+ – IoT-Based Smart Waste Management System  
**GitHub repository:** https://github.com/awesomeizing/SmartBin-  
**Default branch:** `main`  
**Repository visibility:** Public

The repository contains the project source code and supporting files, including the React and TypeScript web application, Vite configuration, API endpoints, Firebase-related configuration, ESP32 firmware, hardware setup documentation, testing notes, and deployment instructions.

### 2. Project Description and Screenshot Evidence

SmartBin+ is an IoT-based smart waste management system designed to monitor waste-bin fill levels and provide a centralized dashboard for monitoring multiple bins. The project repository includes the web dashboard and the supporting software required for communication with ESP32-based bin sensors. The application is structured to support four bins (BIN-01 to BIN-04), telemetry updates, bin-status monitoring, and Firebase-backed application services.

**Evidence screenshot:**  
_Insert a genuine screenshot of the SmartBin+ GitHub repository page or the running project dashboard below this heading before submitting the final report. The screenshot should clearly show the project/repository name and relevant project content. Do not use a placeholder or an unrelated image as evidence._

Suggested screenshot file location in the repository: `docs/images/appendix-iv-github-evidence.png`

### 3. Steps to Deploy the Project

#### A. Deploy through Vercel using GitHub (recommended)

The repository includes Vite frontend code and server-side API endpoints under the `api/` directory. Vercel is the recommended deployment platform for the complete web application because it supports frontend hosting and serverless API routes.

1. Sign in to [Vercel](https://vercel.com/) using a GitHub account.
2. Select **Add New → Project**.
3. Import the repository: [awesomeizing/SmartBin-](https://github.com/awesomeizing/SmartBin-).
4. Select the `main` branch.
5. Set the project root directory to the repository root.
6. Confirm the Vite build settings:
   - Framework preset: **Vite**
   - Install command: `npm install`
   - Build command: `npm run build`
   - Output directory: `dist`
7. Open **Project Settings → Environment Variables** and configure the variables required by the application. Refer to the repository's [DEPLOYMENT.md](../DEPLOYMENT.md) for the complete variable list and setup instructions. These include the Firebase client configuration and server-side values for Firebase Admin, the IoT device API key, and email alerts where those services are enabled.
8. Add the variables for the appropriate environments (Production, Preview, and Development as required).
9. Click **Deploy**.
10. After deployment, open the generated Vercel URL and verify the application.
11. Whenever changes are pushed to the connected GitHub branch, Vercel can automatically build and deploy the updated project.

**Post-deployment checks**

- Confirm that the dashboard loads successfully.
- Confirm Firebase Authentication and Realtime Database configuration.
- Confirm that the API routes respond as expected.
- Verify telemetry using the ESP32 device and the configured API key.
- Check that the four configured bins and their status information are displayed correctly.
- Verify notification functionality only after the required email and Firebase settings have been configured.

For the full production procedure, firmware configuration, environment-variable names, and verification checklist, refer to [DEPLOYMENT.md](../DEPLOYMENT.md).

#### B. Publish a static frontend through GitHub Pages (limited deployment)

GitHub Pages can host static website files, but it does not run server-side API functions. The SmartBin+ repository contains API routes and IoT/Firebase integrations; therefore, GitHub Pages alone is **not suitable for the complete live IoT application**.

If only a static frontend demonstration is required:

1. Open the repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **GitHub Actions**.
4. Configure a workflow to install dependencies, run `npm run build`, and publish the generated `dist` directory.
5. Configure the Vite base path for the repository name (`/SmartBin-/`) before building, if the site is served from the project GitHub Pages URL.
6. Push the workflow and source changes to GitHub.
7. Wait for the Pages workflow to complete, then open the published URL shown under **Settings → Pages**.

**Limitation:** A GitHub Pages deployment provides only the static frontend. Server-side API routes under `api/` will not execute on GitHub Pages. Live telemetry, server-side Firebase Admin operations, and other backend-dependent features must be hosted on a backend-capable platform such as Vercel and configured with the required environment variables. The frontend must be configured to call that separately hosted backend.

### 4. Additional Settings and Requirements

1. Keep the GitHub repository public if evaluators must access the source code without special permissions.
2. Ensure the latest working source code, firmware, documentation, and README are committed to the repository.
3. Configure Firebase Authentication and Realtime Database as described in `DEPLOYMENT.md`.
4. Add all required environment variables in the Vercel project settings. Keep private credentials and service-account JSON values server-side.
5. Never commit passwords, private keys, service-account JSON files, or production API secrets to GitHub.
6. Ensure the ESP32 firmware uses the correct Wi-Fi settings, telemetry endpoint, and device API key. Do not publish real Wi-Fi credentials in the repository.
7. Test the public repository link in an incognito/private browser window to confirm evaluator access.
8. Test the deployed application URL and the relevant backend functions before presenting the project.
9. Add the actual screenshot evidence in the location indicated in Section 2 before using this appendix in the final printed report.
10. Attach the final printed project report and its plagiarism report separately as required by the department. These documents were not part of the GitHub-upload instruction PDF supplied for preparing this appendix.

### 5. Conclusion

The SmartBin+ source code is maintained in the public GitHub repository linked above. Vercel is the recommended platform for deploying the complete application because the project uses both a Vite frontend and server-side API functionality. GitHub Pages may be used for a static frontend demonstration only, with backend-dependent features hosted separately. Correct environment-variable configuration, Firebase setup, firmware configuration, and testing are required before the live system can operate as intended.

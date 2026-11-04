# Appendix – IV: GitHub Repository

**Project:** SmartBin+ – IoT-Based Intelligent Waste Monitoring and Route Optimization System  
**Course:** Major Project Phase – II (CSEP23706), Department of CSE, Global Academy of Technology, Bengaluru  
**Academic Year:** 2026-27

---

## 1. GitHub Repository Link

**GitHub Repository Link:** https://github.com/awesomeizing/SmartBin-

The repository contains the SmartBin+ project source code and supporting documentation. The final printed project report and plagiarism report must also be added to the locations listed below before the repository is treated as containing the complete submission package.

| Item | Location in repository | Status |
|---|---|---|
| Working source code | `/` (root) and source folders | Present |
| Final project report (PDF) | `/docs/SmartBin_Final_Report.pdf` | To be uploaded |
| Plagiarism report | `/docs/Plagiarism_Report.pdf` | To be uploaded |
| README | `/README.md` | Present |

---

## 2. Screenshot of the Repository (Evidence)

![SmartBin+ GitHub repository main page](screenshots/github-repo.png)

*Figure A4.1: Main page of the SmartBin+ GitHub repository. Insert the actual screenshot at `screenshots/github-repo.png` before final submission.*

**Brief description of the project:**

SmartBin+ is an IoT-based waste management system. Sensors fitted in the bins measure the fill level and send the data to a central platform, where it is monitored in real time. When a bin approaches its capacity, an alert is raised, and the collection route can be optimized so that only the bins that need attention are visited. This is intended to reduce overflowing bins, fuel use, and collection time. A web interface presents bin status and includes a 3D bin simulator.

---

## 3. Steps to Deploy the Project via GitHub

The repository contains a React and TypeScript web application built with Vite, as well as API endpoints and IoT telemetry functionality. **Vercel is the recommended option for deploying the complete application.** GitHub Pages can be used for a static frontend demonstration only; it cannot run the server-side API or telemetry endpoints.

### Option A: GitHub Pages (static frontend only)

1. Open the repository: https://github.com/awesomeizing/SmartBin-.
2. Confirm that the latest source code is committed to the `main` branch.
3. Build the frontend using:

   ```bash
   npm install
   npm run build
   ```

4. The production frontend files are generated in the `dist` directory.
5. In GitHub, open **Settings → Pages**.
6. Under **Build and deployment**, configure a GitHub Actions workflow to publish the contents of `dist`. Alternatively, publish the built files from a dedicated deployment branch.
7. Ensure the Vite base path and client-side routing are configured for the GitHub Pages project URL, which has the form `https://awesomeizing.github.io/SmartBin-/`.
8. Wait for the Pages deployment workflow to complete, then open the URL shown in **Settings → Pages**.
9. Test the frontend and confirm that its assets and routes load correctly.

**Limitation:** GitHub Pages serves static files only. The project's API endpoints, live telemetry processing and server-side Firebase operations must be hosted separately on a backend-capable platform. The static site must be configured to call that hosted backend.

### Option B: Vercel (recommended for the complete application)

1. Sign in at https://vercel.com using **Continue with GitHub**.
2. Select **Add New → Project**.
3. Import the `awesomeizing/SmartBin-` repository and grant access if requested.
4. Confirm the Vite project settings:
   - Framework preset: **Vite**
   - Build command: `npm run build`
   - Output directory: `dist`
   - Install command: `npm install`
5. Open **Project Settings → Environment Variables** and add the Firebase frontend variables required by the application:
   - `VITE_FIREBASE_API_KEY`
   - `VITE_FIREBASE_AUTH_DOMAIN`
   - `VITE_FIREBASE_DATABASE_URL`
   - `VITE_FIREBASE_PROJECT_ID`
   - `VITE_FIREBASE_STORAGE_BUCKET`
   - `VITE_FIREBASE_MESSAGING_SENDER_ID`
   - `VITE_FIREBASE_APP_ID`
   - `VITE_SMARTBIN_DEMO_MODE` (set to `false` for the live-mode configuration described in the deployment guide).
6. Add the required server-side variables where applicable, including `FIREBASE_DATABASE_URL`, `FIREBASE_SERVICE_ACCOUNT_JSON`, `IOT_DEVICE_API_KEY`, `RESEND_API_KEY` and `ALERT_FROM_EMAIL`.
7. Keep service-account JSON, device API keys and email-service keys server-side. Do not put secrets in `VITE_` variables or commit them to GitHub.
8. Click **Deploy** and wait for the build and deployment to complete.
9. Open the generated Vercel URL and verify the frontend, API routes, Firebase integration and device telemetry using the checks in `DEPLOYMENT.md`.
10. Subsequent commits pushed to the connected GitHub branch can trigger automatic deployments.

Refer to the repository's [DEPLOYMENT.md](../DEPLOYMENT.md) for the full environment-variable list, Firebase setup, ESP32 configuration and production verification checklist.

---

## 4. Additional Settings and Notes

- Keep the repository **Public** so evaluators can access it without requesting permission. If it is private, add evaluators as collaborators under **Settings → Collaborators**.
- Use correct asset paths and verify the Vite base path for the selected hosting platform. GitHub Pages serves a project site under `/SmartBin-/`, so root-relative paths and client-side routes may need adjustment.
- A `.nojekyll` file may be added to the published GitHub Pages output if Jekyll processing interferes with files or folders in the static build.
- Do not upload passwords, API keys, Firebase service-account credentials, Wi-Fi passwords or `.env` files. Configure secrets through the hosting provider's environment-variable settings.
- GitHub Pages hosts only the frontend. The backend/API and live sensor feed must be hosted separately. Vercel is recommended for the current repository's frontend and API deployment structure.
- Keep the `README.md` updated with the project title, objectives, technologies used and instructions to run the project.
- Upload the final printed report and plagiarism report to the specified `/docs/` paths only after confirming they are the final approved versions and that sharing them in a public repository is permitted by the department.
- Insert the actual GitHub repository screenshot at `screenshots/github-repo.png` before final report printing.
- Test the repository link and deployed application link in an incognito/private browser window before submission.

### Conclusion

The SmartBin+ working source code is maintained in the public GitHub repository. Vercel is the recommended platform for deploying the complete application because the repository includes a Vite frontend together with server-side API and IoT telemetry functionality. GitHub Pages can be used for a static frontend demonstration if the backend is hosted separately. Before final submission, upload the final project report and plagiarism report, insert the actual repository screenshot, configure the required deployment environment variables and verify the deployed application.

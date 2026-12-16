# My Medication Dashboard

A patient-facing SMART on FHIR app for GitHub Pages. The patient signs in against the SMART Health IT R4 sandbox. The app builds an interactive dashboard that lets patients easily review their current and past prescriptions, medication details, and recent health results. Patients can also select and share their health information using a SMART Health Link and QR code. 

## Files

| File | Purpose |
| --- | --- |
| `index.html` | App home and OAuth redirect target. Displays an interactive medication dashboard, retrieves FHIR data, and allows patients to review and share selected health information. |
| `launch.html` | Patient standalone launch. Calls `FHIR.oauth2.authorize()`. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Application documentation, launch and sign-in instructions and credential requirement explanations. |


## Launch and Sign-In Instructions 
This application is preconfigured to use the SMART Health IT R4 sandbox through a patient standalone launch. No additional configuration is required. 
1. Open [My Medication Dashboard] (https://ebro03.github.io/My-Medication-Dashboard/). 
2. Click **Sign in**.
3. Select a synthetic patient from the SMART Health IT R4 sandbox.
4. Complete the authorization process if prompted.
5. After successful sign-in, the application will display the selected patient's medication dashboard. 

## Publish and verify

1. Put these files, including `.nojekyll`, at the root of a GitHub project repository and push them to `main`.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then **main** and **/(root)**. Save.
3. After deployment, open `launch.html` and sign in as a patient. The app opens `index.html` and shows the summary sections. **Create health link** encrypts the summary, hosts it on the public [SHL demo API](https://api.vaxx.link), and shows a QR code you can scan right away.

| Page | Default GitHub Pages URL |
| --- | --- |
| App, after sign-in | `https://<owner>.github.io/<repo>/` |
| Health check | `https://<owner>.github.io/<repo>/health.html` |
| Patient sign-in | `https://<owner>.github.io/<repo>/launch.html` |

These URLs assume a project site with the default domain. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/`, with the file paths directly under that root. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Requirement 1: Working App and Clear Purpose 

## Requirement 2: FHIR Data Retrieval and Use

## Requirement 3: Smart Workflow and Settings 

## Patient sign-in

`launch.html` starts a standalone launch at the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). The scope includes `patient/Patient.read` plus the summary resources (AllergyIntolerance, Condition, MedicationRequest, Immunization, Observation). The sandbox does not implement `Patient/$summary`, so `index.html` assembles the [International Patient Summary](https://hl7.org/fhir/uv/ips/) in the browser. **Create health link** encrypts that document and hosts it on the public [SHL demo API](https://api.vaxx.link), then builds a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) you can scan in the [viewer](https://viewer.tcpdev.org/). [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)

## Requirement 4: Accurate and Understandable Information 

## Requirement 5: Responsible Development 

## Requirement 6: Kill the Clipboard

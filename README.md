# My Medication Dashboard
A patient-facing SMART on FHIR app for GitHub Pages. The patient signs in against the SMART Health IT R4 sandbox. The app builds an interactive dashboard that lets patients easily review their current and past prescriptions, medication details, and recent health results. Patients can also select and share their health information using a SMART Health Link and QR code. 

## Files

| File | Purpose |
| --- | --- |
| `index.html` | App home and OAuth redirect target. Displays an interactive medication dashboard, retrieves FHIR data, and allows patients to review and share selected health information. |
| `launch.html` | Patient standalone launch. Calls `FHIR.oauth2.authorize()`. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Application documentation, launch and sign-in instructions, and credential requirement explanations. |


## Launch and Sign-In Instructions 
This application is preconfigured to use the SMART Health IT R4 sandbox through a patient standalone launch. No additional configuration is required. 
1. Open [My Medication Dashboard](https://ebro03.github.io/My-Medication-Dashboard/). 
2. Click **Sign in**.
3. Select a synthetic patient from the SMART Health IT R4 sandbox and click **Login**.
4. Review the requested permissions and click **Approve** if prompted.
5. After successful sign-in, the application will display the selected patient's medication dashboard. 

## Publish and verify

1. Put these files, including `.nojekyll`, at the root of a GitHub project repository and push them to `main`.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then **main** and **/(root)**. Save.
3. After deployment, open `launch.html` and sign in as a patient. The app opens `index.html` and displays My Medication Dashboard. Patients can review their medication history, allergies, medical problems, and recent results. Under Share My Health Record, patients can select information to share, preview their summary, and create a SMART Health Link and QR code.

| Page | Default GitHub Pages URL |
| --- | --- |
| App, after sign-in | `https://<owner>.github.io/<repo>/` |
| Health check | `https://<owner>.github.io/<repo>/health.html` |
| Patient sign-in | `https://<owner>.github.io/<repo>/launch.html` |

These URLs assume a project site with the default domain. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/`, with the file paths directly under that root. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Requirement 1: Working App and Clear Purpose 
My Medication Dashboard is designed for patients who have difficulty keeping track of their current and past medications, especially those who have multiple prescribers, take several medications, or have complex medical needs. Some patients may recognize their medications only by the color and shape of their pills rather than by name or purpose. This dashboard helps patients organize their medication information before visiting their healthcare provider or pharmacist. 

I expanded the original application by incorporating a medication timeline and filters that allow patients to search by drug class, prescriber, and prescription year. Patients can also review their prescriptions and indicate whether they are taking their medications as prescribed, taking them differently, no longer taking them, or are unsure.

## Requirement 2: FHIR Data Retrieval and Use
My application retrieves synthetic patient data from the SMART Health IT R4 sandbox using FHIR resources. Once the patient signs in, the app uses the patient ID provided through SMART authorization to retrieve their specific health information and display it on the dashboard. 

| FHIR Resource | Information Retrieved | Dashboard Functionality |
| --- | --- | --- | 
| Patient | Patient name, gender, and date of birth | Displays patient demographics and calculates age using the date of birth |
| MedicationRequest | Medication name, prescription status, date prescribed, prescriber, dosage instructions, and refill information | Displays current and past prescriptions and allows patients to search, filter, sort, and review their medications in card or timeline view | 
| Medication | Medication name and RxNorm code, when available | Helps identify and classify a medication when the prescription links to a separate medication record |
| MedicationDispense | Dispensing status, original prescription reference, and fill location | Matches completed dispensing records to the corresponding prescription and allows patients to filter by fill location when available | 
| Observation | Height, weight, blood pressure, HDL, and LDL cholesterol | Displays the most recent results along with the units of measurement and date recorded when available | 
| AllergyIntolerance | Documented allergies, intolerances, clinical status, reactions, and severity | Displays the patient's allergies and intolerances along with their recorded reactions and severity when available | 
| Condition | Documented medical conditions, clinical status, verification status, and date recorded | Displays the patient's medical problems along with their clinical status and date recorded when available | 
| Practitioner | Prescriber's name | Displays the prescriber's name on medication cards and allows patients to filter prescriptions by prescriber | 
| PractitionerRole | Reference to the associated practitioner | Helps identify the prescriber and display their name when the prescription references a practitioner role | 
| Organization | Requested pharmacy name | Displays the requested pharmacy on medication cards and allows patients to filter prescriptions by pharmacy when available | 
| Location | Dispensing location name and address | Displays the recorded fill location on medication cards and allows patients to filter prescriptions by fill location when available | 

### FHIR Resource Relationships
FHIR resources are connected through references. For example, my application uses the `requester` reference in `MedicationRequest` to retrieve the prescriber's name and matches completed `MedicationDispense` records to the original prescription through the `authorizingPrescription` field. The `location` field in `MedicationDispense` identifies where the medication was filled when that information is available. When a prescription links to a separate `Medication` record, my application uses the `medicationReference` field in `MedicationRequest` to look up the medication name and RxNorm code. 

### FHIR Data Retrieval Functions 
The functions responsible for retrieving FHIR data are located in `index.html`. The `start()` function retrieves the patient's information, `loadPrescriptions()` retrieves their prescription history, and `loadFills()` retrieves completed dispensing records. The `loadResults()` function retrieves specific health measurements and laboratory results using standardized LOINC codes, while `loadClinical()` retrieves documented allergies, intolerances, and medical conditions. The `setMedication()` function reads the linked medication's `code` field. If several prescriptions reference the same record, my application only requests it once while loading the dashboard. 

## Requirement 3: SMART Workflow and Settings 

My application uses the SMART on FHIR JavaScript client library (`fhirclient` version 3.0.1) provided in the original starter application to manage authorization and retrieve patient information from the FHIR server.

### Launch Type 
My application uses a patient standalone launch. The patient opens the app through GitHub Pages and clicks Sign in. The SMART Health IT R4 sandbox server is preconfigured in `launch.html`, and the patient context is provided through SMART authorization after the user selects a synthetic patient.

### FHIR Server Base URL (iss)
My application uses the SMART Health IT R4 sandbox. The `iss` parameter in `launch.html` tells my application which FHIR server to connect to. The FHIR server base URL is generated in launch.html using the SMART Health IT sandbox address and the patient standalone launch settings. The SMART client library uses this URL to automatically discover the server's authorization settings.

### Client ID 
The client ID `my_web_app` identifies my application to the authorization server. My application does not use a client secret because it runs in the browser and cannot securely store confidential credentials. A client secret is used to authenticate an application. An access token allows my application to retrieve authorized patient information.

### Scopes
Scopes are permissions my application requests during authorization to access patient information. The authorization server determines which requested scopes are granted, so my application may not receive all the permissions it requests.

My application requests 14 scopes. I added six scopes to look up medication names and codes, review dispensing history, identify prescribers, and display requested pharmacies and fill locations when available.

| Scope | Purpose | 
| --- | --- |
|  `launch/patient` | Requests the selected patient's ID during authorization so my application knows which patient's information to retrieve. | 
| `openid` | Requests authentication through OpenID Connect to verify the identity of the person signing in. | 
| `fhirUser` | Requests a reference to the FHIR resource representing the person signed in. |
| `patient/Patient.read` | Requests access to patient demographics to display the patient's name, gender, date of birth, and calculated age. |
| `patient/AllergyIntolerance.read` | Requests access to documented allergies, intolerances, and reactions for medication review. |
| `patient/Condition.read` | Requests access to documented medical conditions to provide additional context when reviewing medications. |
| `patient/MedicationRequest.read` | Requests access to current and past prescriptions to display the patient's medication history. |
| `patient/Medication.read` | Requests read access to separate medication records referenced by the patient's prescriptions. |
| `patient/Observation.read` | Requests access to clinical measurements and laboratory results to display height, weight, blood pressure, HDL, and LDL cholesterol. |
| `patient/MedicationDispense.read` | Requests access to dispensing records to identify where prescriptions were filled when available. |
| `user/Practitioner.read` | Requests access to practitioner information to display prescriber names instead of identification numbers. |
| `user/PractitionerRole.read` | Requests access to practitioner roles to identify prescribers when a prescription references their professional role. |
| `user/Organization.read` | Requests access to organization information to identify the requested pharmacy when available. |
| `user/Location.read` | Requests access to location information to display the name and address of the fill location when available. |

### Redirect URI 
The redirect URI is configured in `launch.html` and directs the patient's browser back to `index.html` after authorization. This URL must match the registered URI to prevent authorization codes from being sent to an unauthorized website.

The full redirect URI for my deployed application is `https://ebro03.github.io/My-Medication-Dashboard/index.html`.

### Starting Authorization
The `FHIR.oauth2.authorize()` function in `launch.html` uses the FHIR server base URL, client ID, scopes, and redirect URI to start the authorization process and direct the patient's browser to the SMART Health IT sandbox to sign in.

### Completing Authorization
After signing in, the patient's browser is redirected to `index.html` with an authorization code. `FHIR.oauth2.ready()` exchanges the code for an access token and returns an authorized FHIR client. My application uses `client.patient.read()` to retrieve the patient's information.

## Requirement 4: Accurate and Understandable Information 
### Information Presentation 
I organized my dashboard so patients can review their current and past prescriptions in either a card or timeline view. Patients can search for a medication by name or filter their prescriptions by status, drug class, prescriber, or year. Selecting a medication allows them to review additional information, such as dosage instructions and authorized refills, when available. Patients can also indicate whether they are taking a medication as prescribed, taking it differently, no longer taking it, or are unsure.

Patients can also review their allergies, medical problems, and recent results in separate sections. My application displays measurements along with their units and the date recorded when available.

### Missing or Unavailable Information
If a measurement is missing, my application displays “Not recorded.” When fill location information is unavailable, the application hides the fill location filter. If the search returns no allergy records, the dashboard displays “No allergy or intolerance records were returned for this patient.” This does not mean the patient has no known allergies. If the application cannot load the allergy records, it asks the patient to try again later. If my application cannot retrieve a medication name, it still displays the prescription with "Medication name unavailable." Several prescriptions with this label may refer to different medications. 

### Data Limitations 
An active prescription does not confirm that the patient is still taking the medication or taking it as prescribed. The number of refills originally authorized by the prescriber does not indicate how many refills remain. A requested pharmacy does not confirm where a prescription was actually filled. Drug classes are initially estimated from medication names and may be inaccurate. The information displayed on the dashboard is also limited by the completeness and accuracy of the patient's electronic health record. 

Patients can turn on Automatic Drug Classification to check unclassified prescriptions with RxClass. If a drug code is missing, my application looks for an exact name match in a public RxNorm list on the patient’s device. Prescriptions without a reliable match remain unclassified.

## Requirement 5: Responsible Development 

### Synthetic Patient Data
I used synthetic patient records from the SMART Health IT R4 sandbox to develop and test my application. No real patient information was used during development or testing.

### Protecting Sensitive Information
Patients sign in through the SMART Health IT R4 sandbox, so my application does not collect their passwords. The SMART client library obtains an access token during authorization. Access tokens are not hardcoded into my application or stored in my GitHub repository. My application runs in the browser and does not use a client secret. Only synthetic patient information will be displayed during my recorded demonstration, and authentication credentials will remain private.

Automatic Drug Classification is off by default. When patients choose a drug class lookup, my application sends numeric drug codes to the National Library of Medicine. These codes can reveal which medications were prescribed. The lookup does not send the patient’s name, patient ID, prescription text, or SMART access token.

### Application Limitations
My application can read information from the patient's FHIR record but cannot update it. Patients can indicate if they are taking a medication as prescribed, taking it differently, not taking it, or are unsure. Refreshing the page or signing out clears the answers from the dashboard. The answers do not change the patient's medical record. Patients can choose to include them in a shared summary. 

My application is currently configured to connect to the SMART Health IT R4 sandbox and has not been tested with a production electronic health record system.

## Requirement 6: "Kill the Clipboard" Feature

### Share My Health Record
I kept the original application's SMART Health Link and QR code functionality and expanded it by allowing patients to select which categories of health information they would like to share with a healthcare provider or pharmacist. Patients can include their name, gender, date of birth, allergies and intolerances, recorded medical problems, prescription history, and recent results. They can select active, past, and other prescriptions separately. Each selection includes all records in that group, even if the patient used filters on the dashboard.

I also added an option called "Include My Medication Review Answers." This option is off by default. Patients can choose to include their medication review answers for the prescription groups they have selected. These answers are labeled as patient-reported information to distinguish them from the original prescription records.

### How It Works
After selecting the desired categories of health information, the patient selects Preview My Summary to review the information before sharing it. Patients can also see their medication review answers in the preview if they have chosen to include them. No information is uploaded during the preview process. When the patient selects Create SMART Health Link, my application encrypts the summary in the browser and uploads the encrypted file to the vaxx.link demo service. The application then generates a SMART Health Link and a QR code. The recipient can open the link or scan the QR code to view the selected information without signing in to the patient's account.

### Reducing Repeated Information Collection
When patients visit a new healthcare provider, pharmacy, or hospital, they are often asked to provide their medication history and allergies. Patients can share their documented health information through a SMART Health Link or QR code, reducing the need to repeatedly recall or manually enter medication names, strengths, and allergies. By including their medication review answers, patients can also communicate how they are actually taking their medications. Healthcare professionals can then review the information with the patient, verify what medications they are currently taking, and identify any discrepancies during medication reconciliation.

### Limitations and Future Improvements
Anyone with the link or QR code can view the shared summary. Signing out or changing the selection does not revoke a previously created link. The shared summary reflects the information available at the time the link was created. If a patient changes their medication review answers, they must create a new link to share the updated information.

Future improvements could include allowing patients to deactivate previously generated links and set expiration dates to give them more control over access to their shared health information.

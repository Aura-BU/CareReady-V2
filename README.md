# CareReady
*Your health, connected.*

**Developer:** Aura Leonard  
**Institution:** Boston University  
**Program:** MS in Health Informatics  
**Project:** HL7 Break the Code — Fall 2026

## 1. About CareReady

CareReady is a patient-centered health information application developed using SMART on FHIR as part of the HL7 Break the Code program.

The idea behind CareReady is that having access to medical records does not necessarily mean that patients can understand or effectively use their health information. Medical terminology, fragmented medical records and differences between healthcare systems can make it difficult for patients to keep track of their health.

I wanted to create an application that not only allows patients to access their medical records but also helps them understand, organize, monitor, verify and share their health information in one place.

The application was designed around six main concepts:

- **Understand** — Make medical information easier to understand.
- **Connect** — Connect patients with their available electronic health records.
- **Monitor** — Help patients visualize changes in their health over time.
- **Verify** — Allow patients to review and compare their medical information.
- **Participate** — Encourage patients to take a more active role in their healthcare.
- **Share** — Make it easier for patients to share their health information with healthcare providers.

## 2. Application and project links

- **Live application:** https://aura-bu.github.io/CareReady-V2/
- **GitHub repository:** https://github.com/Aura-BU/CareReady-V2
- **Video demonstration:** https://youtu.be/SEV_b9j0c3o
- **Deployment branch:** `main`
- **Hosting platform:** GitHub Pages
- **Deployment directory:** `/ (root)`
  
## 3. Application features

### My health at a glance

This section provides patients with a quick overview of their available health information, including active medical conditions, current medications, allergy records and test results that need review.

### My health journey

Patients can explore their medical records using an interactive body diagram or through five main categories:

- Health overview
- Test results and imaging
- Visits and admissions
- Medications and pharmacy
- My health records

The interactive body diagram was designed to make it easier for patients to find information related to different areas of their body without having to know the exact medical terminology.

Patients can also search for information directly using the search function.

### Health overview

This section organizes available medical conditions, allergies, immunizations and procedure history.

Patients can review their existing information and add missing information for their own reference.

### Test results and imaging

Clinical trend visualization is one of the main features of CareReady.

Rather than looking at individual test results from different appointments, patients can view changes in their clinical measurements over time.

This section includes:

- Interactive graphs for available laboratory results and vital signs.
- Combined systolic and diastolic blood pressure trends.
- Adjustable date ranges and zoom functions.
- Clinical events that can be displayed alongside test trends.
- Simple explanations of selected clinical measurements.
- Identification of abnormal and critical results based on available source information.
- Options to mark results as reviewed.

The clinical events are intended to provide additional context to the test results. They do not determine whether a medication, diagnosis or treatment caused a change in the patient's health.

### Visits and admissions

Healthcare visits are organized by year and encounter type to make it easier for patients to review their medical history.

Patients can expand individual encounters to review available information associated with the visit.

### Medications and pharmacy

This section separates current and historical prescription records.

Patients can review their available medication information and identify information that may be missing or different from what they are currently taking.

Prescription records do not necessarily reflect whether a medication was dispensed or taken by the patient.

### Import and verify medical records

One of the challenges in healthcare interoperability is that patients may receive care from different healthcare providers, and their medical information may not always be available in one system.

CareReady allows patients to import supported documents, review extracted information and compare it with their available electronic records.

The application helps identify possible duplicates, discrepancies and additional information that may not be available in the original records.

Patients are responsible for reviewing the information and confirming its accuracy.

Patient-reported and imported information are identified separately from the original healthcare provider records. The application does not make changes to the original electronic health record.

### Personalized medical reports

Patients can create a medical report based on the information available in CareReady.

They can choose the type of report, select clinical categories and adjust the date range when applicable.

The generated report can be previewed, downloaded, printed, saved as a PDF or copied.

This feature is intended to help patients prepare for healthcare appointments and organize information received from different healthcare providers.

## 4. Kill the Clipboard — IPS and SMART Health Links

CareReady incorporates an International Patient Summary (IPS) prototype and SMART Health Link sharing to support the Kill the Clipboard initiative.

Patients are often asked to provide the same medical information when visiting different healthcare providers. This process can be time-consuming and may result in incomplete or inaccurate information.

CareReady allows patients to review and select available clinical information before generating a sharing link and QR code.

The application provides options to share a standard IPS prototype or supported clinical information based on selected report categories.

The personalized CareReady report and the IPS are two separate features. The personalized report is intended for patient use, while the IPS is intended to demonstrate standardized electronic health information sharing.

Formal IPS conformance has not been validated.

The SMART Health Link feature uses an external sharing service and viewer to demonstrate electronic health information exchange. Patients must review the selected information and confirm their consent before generating a sharing link. This feature is intended for demonstration using synthetic patient information only.

## 5. How to launch CareReady

1. Open the CareReady live application.
2. Click **Sign in to my health records**.
3. Complete the patient sign-in process through the SMART Health IT sandbox.
4. Select a synthetic patient and complete authorization if prompted.
5. Once redirected to CareReady, explore the available medical records using the interactive body diagram, search function or navigation menu.

For demonstration purposes, Abdul Koepp is an example of a synthetic patient with historical medical conditions, clinical measurements, medications and healthcare encounters.

No real patient information should be entered or uploaded into this application.

## 6. SMART on FHIR implementation

CareReady uses SMART on FHIR to connect to the SMART Health IT FHIR R4 sandbox and retrieve available patient information.

The application uses the JavaScript FHIR client library to support authorization and communication with the FHIR server.

### SMART launch configuration

The application uses a standalone patient launch.

The main components of the launch configuration include:

- **Issuer (iss):** Identifies the FHIR server that the application connects to and allows the application to discover its authorization configuration.
- **Client ID:** Identifies the application requesting access. It is different from a client secret or access token.
- **Scope:** Defines the patient context and the types of information that the application is requesting permission to access.
- **Redirect URI:** Defines where the user is redirected after completing authorization. This must be compatible with the authorization server's configuration.

### CareReady launch settings

| Configuration | Value |
|---|---|
| Launch type | Patient standalone |
| FHIR version | R4 |
| Authorization | SMART on FHIR / OAuth 2.0 |
| Client ID | `my_web_app` |
| Client type | Public client |
| Issuer | Dynamically generated SMART Health IT R4 sandbox URL |
| Redirect URI | `index.html` |
| SMART client library | FHIR Client JavaScript 3.0.1 |

The issuer URL is generated using the SMART Health IT sandbox simulation settings to initiate a standalone patient launch.

The application requests the following authorization scopes:

`launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/Condition.read patient/MedicationRequest.read patient/Immunization.read patient/Observation.read`

These scopes request patient context, identity information and read access to selected clinical resources. The actual permissions granted depend on the authorization server.

Although CareReady also attempts to retrieve Encounter, DiagnosticReport and Procedure resources, these resources are not explicitly included in the current launch authorization scopes. Access to these resources depends on the permissions granted by the sandbox. This is a limitation of the current implementation that would need to be addressed when integrating CareReady with other FHIR servers.

### Authorization process

The `launch.html` file uses `FHIR.oauth2.authorize()` to initiate the SMART authorization process.

The user is redirected to the SMART Health IT sandbox to complete the patient sign-in and authorization process.

Once authorization is completed, the user is redirected back to the application.

The `index.html` file uses `FHIR.oauth2.ready()` to initialize the authorized FHIR client.

The application then uses the authorized client to retrieve available patient information.

The `loadSummary()` function organizes the retrieval of different FHIR resources, while the `search()` function requests resources associated with the authorized patient.

### FHIR resources

CareReady attempts to retrieve the following FHIR resources:

| FHIR resource | Information |
|---|---|
| Patient | Patient demographics |
| Condition | Medical conditions and diagnoses |
| AllergyIntolerance | Allergy and intolerance information |
| MedicationRequest | Prescription information |
| Immunization | Immunization history |
| Observation | Laboratory results and vital signs |
| Encounter | Healthcare visits and admissions |
| DiagnosticReport | Diagnostic and imaging reports |
| Procedure | Procedure history |

The availability of these resources depends on the information available in the FHIR server and the permissions granted during authorization.

Not all requested resources may be available for every patient.

## 7. Changes made to the original application

CareReady was developed by expanding the original SMART on FHIR starter application provided through the Break the Code program.

The main changes include:

- CareReady branding and patient-centered interface.
- Interactive anatomical navigation.
- Patient health dashboard.
- Search functions and patient-friendly clinical explanations.
- Interactive clinical trend graphs.
- Clinical event visualization.
- Organization of medical records by category and date.
- Patient-reported information and review functions.
- Document import and record comparison.
- Personalized medical report generation.
- IPS and SMART Health Link sharing options.
- Step-by-step patient instructions.

The application went through multiple stages of development, testing and revision to improve its functionality, usability and presentation.

## 8. Design considerations

An important part of developing CareReady was making the application approachable for patients with different levels of health literacy and technical knowledge.

The application uses a combination of soft colors, simple navigation, interactive visualizations and expandable sections to reduce the amount of information displayed at one time.

Clinical information and graphs are intended to remain the main focus of the application, rather than the navigation and adjustable functions.

The application also maintains the distinction between original healthcare provider records and information added by patients.

## 9. Disclosure of AI use and development contributions

CareReady is an original application concept that I developed as part of the HL7 Break the Code program. The application was built by expanding the original SMART on FHIR starter application, with assistance from generative artificial intelligence, specifically ChatGPT by OpenAI.

I took an active role throughout the development process, from identifying the problems I wanted to address to determining how the application should function and present clinical information to patients.

My contributions included:

- Developing the application concept, purpose and patient-centered approach.
- Identifying healthcare interoperability challenges and patient needs that the application should address.
- Determining the application features, functional requirements and clinical workflows.
- Selecting how clinical information should be categorized, organized, interpreted and displayed.
- Developing the concept of interactive clinical trends and their relationship to healthcare events.
- Defining the requirements for document import, record comparison, duplicate identification and discrepancy review.
- Determining how patient-reported information should be distinguished from original healthcare provider records.
- Establishing the requirements for personalized medical reports and patient-controlled information sharing.
- Directing the application branding, visual design, navigation, color palette and user experience.
- Testing the application using different synthetic patient records and clinical scenarios.
- Identifying functional errors, inaccurate clinical displays, usability issues and limitations.
- Providing detailed instructions for code modifications and guiding multiple stages of development and revision.
- Managing the application files, GitHub repository, deployment and version updates.

ChatGPT was used as a technical development tool to assist with code generation, implementation, debugging, troubleshooting, technical explanations and documentation.
While AI assisted with the technical implementation, the application's original concept, clinical reasoning behind its features, functional requirements, development direction and final decisions were guided by me.

The use of AI is disclosed for transparency and does not establish the clinical accuracy, security or production readiness of the application.

## 10. Limitations and privacy considerations

CareReady is an educational prototype developed for the HL7 Break the Code program. It is not intended for clinical or production use.

The current limitations include:

- The application is intended for synthetic patient data only.
- Medical information retrieved from the FHIR server may be incomplete.
- Missing information does not necessarily mean that a patient does not have a particular medical condition or allergy.
- Patient-reported information and review activities are session-based.
- The application does not write changes back to the original electronic health record.
- Imported documents and extracted information require manual verification.
- Identification of possible duplicates and discrepancies does not replace clinical reconciliation.
- The application does not provide medical diagnoses or treatment recommendations.
- Clinical explanations are intended for general educational purposes.
- Formal IPS conformance, production-level security, regulatory compliance and clinical validation have not been established.
- Anyone with access to a generated sharing link may be able to access the shared information.

Real patient information, protected health information and confidential medical documents should not be entered, uploaded or shared through this prototype.

## 11. Future development

Potential areas for future development include:

- Integration of additional healthcare providers and data sources.
- Improved clinical terminology mapping.
- More advanced document extraction and record reconciliation.
- Secure and persistent storage of patient-reported information.
- Healthcare provider and care team information.
- Appointment and referral management.
- Preventive care and health monitoring tools.
- Further accessibility, security and interoperability testing.
- Formal IPS validation.

These features are potential areas of development and are not represented as completed features in the current application.

## 12. What I learned

Through this project, I learned more about how SMART on FHIR allows applications to connect to electronic health records and retrieve clinical information using standardized FHIR resources.

I also learned that healthcare interoperability is not only about exchanging information between systems. It is also important to consider how the information is presented, how patients understand it and how they can participate in reviewing and sharing their own health information.

Developing CareReady helped me better understand the challenges of working with incomplete clinical data, maintaining the original source of information and designing an application around the needs of its intended users.

## 13. Resources and acknowledgments

- HL7 Break the Code Program — https://www.hl7.org/
- HL7 FHIR R4 — https://hl7.org/fhir/R4/
- SMART on FHIR — https://smarthealthit.org/
- SMART App Launch — https://hl7.org/fhir/smart-app-launch/
- SMART Health IT Sandbox — https://launch.smarthealthit.org/
- FHIR JavaScript Client Library — https://docs.smarthealthit.org/client-js/
- International Patient Summary — https://hl7.org/fhir/uv/ips/
- SMART Health Links — https://docs.smarthealthit.org/smart-health-links/
- ChatGPT by OpenAI — https://chatgpt.com/
- QRCode.js — https://github.com/davidshimjs/qrcodejs
- PDF.js — https://mozilla.github.io/pdf.js/
- Tesseract.js — https://tesseract.projectnaptha.com/
- JOSE — https://github.com/panva/jose
- MedlinePlus — https://medlineplus.gov/
- jsDelivr — https://www.jsdelivr.com/
  
CareReady was developed as an educational project for the HL7 Break the Code Fall 2026 program.

*Your health, connected.*

# CareReady.
### Your health, connected.

**Developed by:** Aura Leonard  
**Institution:** Boston University  
**Program:** MS in Health Informatics  
**Project:** HL7 Break the Code – Fall 2026  
**Version:** Stage 3 – Stable Release

## About CareReady

CareReady is a patient-centered health information application that allows patients to access, understand, organize, verify and share their medical information.

As a registered nurse, I have seen how difficult it can be for patients to keep track of their medical history, especially when they receive care from different healthcare organizations. Patients are often asked to provide the same medical information at every visit. In some cases, patients may not remember their previous diagnoses, medications, procedures or the results of their medical tests.

Although patients have access to their medical records through patient portals, not all patients understand the medical information presented to them. Medical terminology can be difficult to understand, and reviewing multiple pages of medical records can be overwhelming.

This was the main reason I wanted to develop CareReady. I wanted to create an application that not only allows patients to access their medical information but also helps them understand and manage it in a more meaningful way.

CareReady uses SMART on FHIR to retrieve clinical information and organize it into a more visual and user-friendly interface. The application also allows patients to participate in reviewing their medical records, contribute additional information and share their health information with others.

## Application and Source Code

- **Live application:** https://aura-bu.github.io/CareReady-V2/
- **Source code:** https://github.com/Aura-BU/CareReady-V2/tree/stage-3-stable
- **FHIR environment:** SMART Health IT R4 Sandbox
- **Application version:** Stage 3 – Stable Release

CareReady is an educational prototype developed using synthetic patient data. It is not intended for clinical use or the storage of real patient information.

## How to Launch the Application

CareReady is a web-based application. No additional software installation is required.

1. Open the live application using the link provided above.
2. Click **Sign in** on the homepage.
3. The application will redirect you to the SMART Health IT sandbox.
4. Select a synthetic patient from the available patient list.
5. Complete the sandbox login and authorization process.
6. The application will redirect you back to CareReady.
7. Once the patient information is retrieved, you can explore the medical records using the interactive body diagram or the navigation categories.

The amount of medical information available may be different for each patient. Some patients may have more medical history, laboratory results or medication records than others.

If a section does not contain any information, it does not necessarily mean that the patient does not have a medical condition or history related to that section. The information may not be available from the connected FHIR server.

## Application Features

### My Health Journey

One of the main changes I made to the starter application was the design of the user interface.

Rather than displaying all medical information on one page, I wanted to create a more organized and interactive experience for patients.

The homepage includes a patient profile, a medical record search function and an interactive body diagram. The medical information is organized into five main categories:

- Health Overview
- Test Results & Imaging
- Visits & Admissions
- Medications & Pharmacy
- My Health Records

The interactive body diagram allows patients to explore available medical information related to different body systems.

I also wanted the application to have a less intimidating appearance. I chose softer colors, expandable sections and a simpler layout to make it easier for patients to navigate through their medical information.

### Health Overview

The Health Overview section allows patients to review their available medical history, including medical conditions, allergies, immunizations and procedures.

The information is organized into separate sections so that patients do not have to review all their medical records at once.

When available, the application displays the documented status of medical conditions to help patients distinguish between active and historical conditions.

Allergy information is also displayed separately because of its importance in patient safety.

### Test Results & Imaging

Patients can review their available laboratory results, vital signs and diagnostic reports.

One of the features I wanted to include was the ability to visualize changes in medical test results over time. Patients may receive multiple results for the same test but may have difficulty understanding how their results have changed.

CareReady includes interactive graphs that allow patients to review these changes. Patients can select available tests and view the recorded values and dates.

For blood pressure, systolic and diastolic measurements are displayed together when the necessary information is available.

The application also identifies abnormal and critical results when these interpretations are provided in the original clinical records.

These indicators are based on the information retrieved from the FHIR server rather than an independent medical diagnosis made by the application.

### Medical Terminology and Search

Medical terminology is another challenge that patients may experience when reviewing their medical records.

CareReady provides explanations for selected medical terms using simpler language. The application also includes a search function that allows patients to look for medical information using clinical terms and selected commonly used words.

For example, a patient may be more familiar with the term high blood pressure than hypertension.

I wanted patients to be able to find relevant medical information without having to know the exact terminology used by their healthcare providers.

### Visits & Admissions

This section allows patients to review their available encounter history, including outpatient visits, hospital admissions and emergency department visits.

The encounters are organized by date and visit type. When the necessary information is available, patients can also review the diagnoses and other medical records associated with each encounter.

I included this feature because patients may remember visiting a healthcare facility but may not remember the exact diagnosis or treatment they received during that visit.

### Medications & Pharmacy

Patients can review their available prescription records, including medication names, prescription status, instructions and other documented information.

The application separates active prescriptions from historical prescriptions based on the status provided in the FHIR records.

However, an active prescription does not necessarily mean that the patient is currently taking the medication. Similarly, a prescription record does not confirm that the medication was dispensed by a pharmacy.

Patients can contribute additional information about their medications through the patient record review process.

### My Health Records

This section is one of the main features I wanted to develop beyond the original starter application.

Patients may have medical records from different healthcare organizations that are not available in the connected electronic health record. They may also have information that has not been documented or updated by their healthcare providers.

CareReady allows patients to:

- Add patient-reported medical information.
- Import supported medical documents.
- Review information extracted from imported documents.
- Identify possible duplicate or conflicting information.
- Review the source of medical information.
- Edit or remove their own contributions.
- Generate customizable medical reports.
- Prepare and share an International Patient Summary.

The record import and verification process is separated from the IPS sharing process so that patients can review their information before deciding what they want to share.

## SMART on FHIR Implementation

CareReady uses SMART on FHIR to connect to the SMART Health IT R4 sandbox.

FHIR provides a standardized way for healthcare applications to request and exchange medical information. SMART on FHIR provides an authorization framework that allows an application to access this information based on the permissions granted to it.

The application uses the SMART JavaScript client library, also known as fhirclient, to support the authorization process and communication with the FHIR server.

### SMART Configuration

| Component | Description |
|---|---|
| Launch type | Patient standalone launch |
| Issuer (iss) | SMART Health IT R4 simulated FHIR server |
| Client ID | my_web_app |
| Scope | Patient context, identity information and patient-level read permissions |
| Redirect URI | index.html |
| Authorization | FHIR.oauth2.authorize() |
| Authorized FHIR client | FHIR.oauth2.ready() |

### Launch Type

CareReady uses a patient standalone launch.

This means that patients can open the application directly rather than launching it from within an electronic health record system.

The patient context is established during the SMART sandbox login and authorization process.

### Issuer (iss)

The issuer identifies the FHIR server that the application connects to.

In CareReady, the issuer is configured in the `launch.html` file using the SMART Health IT R4 sandbox.

The simulated FHIR server URL follows this structure:

`https://launch.smarthealthit.org/v/r4/sim/.../fhir`

The simulation configuration is used to establish the patient standalone launch environment.

The SMART client library uses the FHIR server information to discover the authorization settings needed to connect to the server.

### Client ID

The client ID identifies the application during the authorization process.

CareReady uses the public sandbox client identifier:

`my_web_app`

The client ID is different from a client secret or access token. It identifies the application but does not independently provide access to patient information.

### Scopes

Scopes define the permissions and patient context requested by the application.

The original SMART launch configuration includes the following scopes:

- `launch/patient`
- `openid`
- `fhirUser`
- `patient/Patient.read`
- `patient/AllergyIntolerance.read`
- `patient/Condition.read`
- `patient/MedicationRequest.read`
- `patient/Immunization.read`
- `patient/Observation.read`

The `launch/patient` scope allows the application to request patient context during authorization.

The `openid` and `fhirUser` scopes are related to user identity.

The patient read scopes allow the application to request specific types of medical information.

The application also attempts to retrieve encounters, diagnostic reports and procedures. Access to these additional resources depends on the permissions and capabilities of the FHIR server.

CareReady does not request permission to modify the original healthcare provider records.

### Redirect URI

The redirect URI determines where the patient is redirected after completing the authorization process.

CareReady uses `index.html` as the return page.

The relative redirect address is resolved to the full application URL. The redirect URI must be consistent with the authorization configuration for the application to complete the login process successfully.

## SMART Authorization Workflow

The SMART authorization process is divided between two main application files: `launch.html` and `index.html`.

### launch.html

When the patient clicks Sign in, the application opens the `launch.html` file.

This file contains the SMART configuration and calls the following function:

`FHIR.oauth2.authorize()`

This function initiates the authorization process and redirects the patient to the SMART authorization server.

The patient then selects a synthetic patient and completes the login process.

### index.html

After the authorization process is completed, the browser returns to `index.html`.

The application calls:

`FHIR.oauth2.ready()`

This function completes the SMART authorization process and provides the application with an authorized FHIR client.

The application then uses this client to retrieve the patient profile and other available clinical resources.

### Simplified Authorization Workflow

1. Patient opens CareReady.
2. Patient clicks Sign in.
3. `launch.html` initiates SMART authorization.
4. The browser redirects to the SMART authorization server.
5. The patient completes the login and authorization process.
6. The browser returns to `index.html`.
7. `FHIR.oauth2.ready()` provides an authorized FHIR client.
8. CareReady requests available patient information from the FHIR server.
9. The retrieved information is organized and displayed in the application.

The authorization process allows the application to access medical information without requiring the patient to provide their healthcare login credentials directly to CareReady.

## FHIR Resources and Data Retrieval

CareReady attempts to retrieve the following FHIR R4 resources.

| FHIR Resource | Use in CareReady |
|---|---|
| Patient | Patient identity and demographic information |
| Condition | Medical conditions and diagnoses |
| AllergyIntolerance | Allergies and adverse reactions |
| MedicationRequest | Prescription and medication information |
| Immunization | Vaccination history |
| Observation | Laboratory results, vital signs and clinical observations |
| Encounter | Medical visits and hospital admissions |
| DiagnosticReport | Available diagnostic and imaging reports |
| Procedure | Documented medical procedures |

The Patient resource is retrieved using the authorized patient context.

Other clinical resources are requested using the patient's identifier. For example, the application can request Condition resources associated with the selected patient.

The application also attempts to retrieve additional pages of results when they are available.

Once the information is retrieved, JavaScript is used to organize the resources into the appropriate clinical categories.

One of the challenges I encountered during development was that not all resources contain the same amount of information. Some records may have missing descriptions, dates or other clinical details.

For this reason, I wanted the application to distinguish between information that is unavailable, information that could not be retrieved and sections where no records were returned.

This is important because incomplete medical information should not be presented to patients in a way that may lead to misunderstanding.

## Kill the Clipboard

The Kill the Clipboard concept was one of the main motivations behind the patient record management features in CareReady.

Patients are often asked to complete medical history forms and provide the same information when visiting different healthcare organizations.

This process can be time-consuming for both patients and healthcare providers. It may also lead to incomplete or inaccurate information, especially when patients have a complicated medical history or take multiple medications.

CareReady supports this concept by allowing patients to review their available medical information, contribute additional information and prepare a health summary that can be shared.

### Patient Participation

Patients can add information that may be missing from their available medical records, such as allergies, medications or previous medical conditions.

They can also import supported medical documents and review the information before including it in their health summary.

I wanted to give patients more control over their medical information while maintaining a clear distinction between information documented by healthcare providers and information reported by patients.

### Record Verification and Data Integrity

One important implementation decision was to keep the original healthcare provider records separate from patient-reported information.

The application identifies information from different sources, including:

- Original healthcare provider records.
- Patient-reported information.
- Information extracted from imported documents.

Patients can review possible duplicate or conflicting information before generating a report or sharing their records.

However, the original healthcare provider records are not directly modified by the application.

I believe this distinction is important because patients should be able to contribute to their medical information without compromising the integrity of the original clinical documentation.

Patient-reviewed information should also not automatically be considered clinically verified information.

### Customizable Medical Reports

CareReady allows patients to generate different types of medical reports based on the information available in the application.

Patients can review a general health summary, a more complete medical report, a chronological medical history or a customized report based on selected categories.

For example, a patient preparing for a medical appointment may only want to share their medication list, allergies and relevant laboratory results.

The purpose of this feature is to allow patients to organize and share information that is relevant to their needs rather than having to provide their entire medical record.

## International Patient Summary and SMART Health Links

### International Patient Summary (IPS)

CareReady includes the ability to prepare an International Patient Summary.

The IPS is a standardized summary of important medical information that may be useful when a patient receives care from another healthcare provider.

It can include information such as medical conditions, allergies, medications and other relevant clinical information.

CareReady allows patients to review their information before preparing the summary.

The application also allows patients to select the information they want to include, subject to the capabilities of the implemented sharing workflow.

### SMART Health Links

CareReady uses SMART Health Links to demonstrate how patients can share health information electronically.

After reviewing and selecting their medical information, patients can prepare a shareable summary and generate a SMART Health Link.

A QR code is also generated to provide another way to access the shared information.

The intended workflow is to reduce the need for patients to manually enter the same medical information at different healthcare organizations.

It also demonstrates how standardized health information can support patient-directed information sharing.

The IPS and SMART Health Link features are implemented for educational purposes using synthetic patient data. Formal conformance, security and production interoperability testing have not been completed.

## Customizations and My Contributions

The original starter application provided the foundation for SMART authorization, FHIR data retrieval and health information sharing.

I wanted to expand the application beyond simply retrieving and displaying medical information.

My main focus was to improve the patient experience and address some of the challenges I have observed in clinical practice.

The main customizations include:

- Creating the CareReady name, logo and visual identity.
- Redesigning the user interface and navigation.
- Adding an interactive body diagram.
- Organizing medical information into five clinical categories.
- Adding a medical record search function.
- Providing explanations for selected medical terminology.
- Adding interactive clinical trend graphs.
- Improving the presentation of abnormal and critical results.
- Organizing medical visits and associated clinical information.
- Adding patient-reported information and document import workflows.
- Improving duplicate identification and record reconciliation.
- Identifying the source of medical information.
- Developing customizable medical reports.
- Improving the workflow for patient record review and IPS sharing.

Throughout the development process, I reviewed the application from both a clinical and patient perspective.

I wanted to make sure that the application was not only functional but also easy to understand and navigate.

I tested the application using different synthetic patients, identified issues and made changes based on the results of the testing.

## AI-Assisted Development Disclosure

Generative AI, specifically ChatGPT, was used throughout the development of CareReady.

AI was used to generate and modify portions of the application source code, assist with debugging and troubleshooting, develop the user interface and prepare technical documentation, including this README.

The application concept, clinical workflow, feature requirements and design preferences were based on my clinical experience as a registered nurse and my studies in health informatics.

I provided instructions and feedback throughout the development process. I also tested the application, identified functional issues and requested changes when the application did not perform as intended.

The development of CareReady was an iterative process involving both my input and AI-generated implementation. Not all source code was written manually by me.

Although the application has undergone functional testing using synthetic patient data, the AI-generated code has not been independently validated for production-level security, clinical safety, accessibility or regulatory compliance.

CareReady is intended for educational and demonstration purposes only. It should not be used with real patient information or for clinical decision-making.

## Technical Environment

CareReady is a browser-based application hosted through GitHub Pages.

The main technologies and healthcare standards used in the application include:

- HTML
- CSS
- JavaScript
- OAuth 2.0
- SMART on FHIR
- FHIR R4
- SMART JavaScript client library (fhirclient)
- International Patient Summary
- SMART Health Links
- QR code generation

### Main Application Files

| File | Purpose |
|---|---|
| index.html | Main application, user interface, FHIR data retrieval, clinical information display, record management and sharing |
| launch.html | SMART authorization configuration and launch process |
| health.html | Application health check |
| .nojekyll | GitHub Pages deployment configuration |
| README.md | Project documentation and application instructions |

The current stable version of CareReady is maintained in the `stage-3-stable` branch.

## Current Limitations

Although CareReady demonstrates several ways that patients can access and manage their medical information, it is still an educational prototype.

Some of the current limitations include:

- The medical information displayed depends on the resources and permissions available from the connected FHIR server.
- Medical records may be incomplete or unavailable.
- Medical terminology explanations are limited to selected clinical terms.
- Clinical graphs depend on the availability of comparable and dated test results.
- Abnormal and critical result indicators depend on interpretations provided in the original clinical records.
- Patient-reported information and record review changes are managed within the application session and are not written back to the original electronic health record.
- Imported information requires review and may contain incomplete or incorrectly extracted information.
- The application does not provide medical diagnoses or treatment recommendations.
- The IPS and SMART Health Link implementations require further validation before production use.

Additional security, privacy, accessibility, interoperability and clinical safety testing would be required before CareReady could be used in a real healthcare environment.

## Future Development

There are several additional features that I would like to explore in the future.

These include:

- A healthcare provider directory and care coordination features.
- Referral and appointment management.
- Pharmacy and medication dispensing information.
- A personal health journal.
- Preventive care and follow-up reminders.
- An emergency medical summary.
- Improved integration with multiple healthcare organizations.
- More comprehensive medical terminology support.

These features are not part of the current stable release.

I decided to focus on completing and testing the existing features before expanding the application further.

## Recorded Demonstration

The recorded demonstration will include:

- An introduction to CareReady and its intended purpose.
- SMART launch and patient authorization.
- Retrieval and presentation of patient information.
- Main application features and customizations.
- Patient record review and reconciliation.
- International Patient Summary generation.
- SMART Health Link and QR code generation.
- An explanation of the SMART configuration and FHIR requests.
- Implementation decisions, AI-assisted development and current limitations.

**YouTube demonstration:** Link will be added after recording.

## What I Learned

Through this project, I gained a better understanding of how SMART on FHIR allows healthcare applications to retrieve medical information using standardized resources and authorized permissions.

I also learned that healthcare interoperability is not only about exchanging information between different systems. It is also important to consider the quality of the information, how the information is presented and whether patients can understand and use it.

One of the challenges I encountered during this project was trying to balance the number of features with the usability and functionality of the application.

Adding more features does not necessarily make an application better if those features are difficult to use or do not function properly.

As a registered nurse and a graduate student in health informatics, this project allowed me to apply my clinical experience to application development and better understand how healthcare technology can support patient engagement, information sharing and continuity of care.

I hope to continue exploring how health informatics can help reduce some of the challenges experienced by both patients and healthcare providers.

## Acknowledgments

CareReady was developed as part of the HL7 International Break the Code Fall 2026 program.

I would like to acknowledge the HL7 Break the Code team for providing the educational resources, technical guidance and starter application that supported the development of this project.

Generative AI was also used to assist with the development and documentation of CareReady, as described in the AI-Assisted Development Disclosure.

### Additional Resources

- HL7 FHIR R4: https://hl7.org/fhir/R4/
- SMART Health IT: https://smarthealthit.org/
- SMART App Launch: https://hl7.org/fhir/smart-app-launch/
- International Patient Summary: https://hl7.org/fhir/uv/ips/
- SMART Health Links: https://docs.smarthealthit.org/smart-health-links/

---

**CareReady. Your health, connected.**

Helping patients access, understand, organize, verify and share their health information.

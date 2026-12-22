# SMART Patient App

A read-only, patient-facing SMART on FHIR R4 app hosted on GitHub Pages with the goal of helping improve patient and clinican communication in a pain-clinic priavte pratice. 
THIS APP IS ONLY DESIGNED TO READ SYNTHETIC DATA FROM A PRACTICE PATIENT DATA BASE. NO ACTUAL PATIENT DATA OR INFORMATION IS USED. ANY SUGGESTIONS OF SIMILARITIES BETWEEN REAL PATIENTS IS ONLY HAPPENSTANCE. . 
This app uses SMART launch flow, and the app reads data associated with that patient's FHIR record and presents in in a clean format to promote ease of sharing and validating information prior to sharing. 

## Patient data displayed

After sign-in, the app displays the following information when it is available in the connected FHIR record:

| Data section | What the app reads and displays | Look-back period |
| --- | --- | --- |
| Patient identity | Patient name, gender, birth date, and calculated age. | Current Patient resource |
| Summary measurements | Height, blood pressure (systolic and diastolic), HDL cholesterol, and LDL cholesterol. | Most recent matching observations available |
| Laboratory results | Laboratory-category Observation records, including test name, result/value, units when supplied, effective date, status, interpretation, and reference range. Panel components are displayed as individual results. | Last 12 months |
| Advanced Imaging and diagnostic studies | Only Imaging Study and Diagnostic Report records matching MRI, CT, CTA, X-ray, ultrasound (US), or DEXA are identified. This app displays and shares only the study type and date. No other Data is transfered or gathered. | Last 12 months |
| Schedule I and II medication matches | Medication prescriptions and dispense records are compared against a public limited list of potential Schedule I and Schedule II medication names/ingredients. The app displays only potential Schedule I or II matches, with the available medication name, code, and prescription or dispense date. | Available medication request and dispense records returned by the FHIR server |
| Medical appointments and treating clinicians | Encounter records identify other treating clincians with their speicality, credentials and appointment over the last 36 months. | Last 36 months |
| Hospital facility (Organization) | Organization names for inpatient hospitalization facilities, when supplied by the Encounter record. | Last 12 months |
| Hospitalizations | Inpatient Encounter records, including facility when available, admission and discharge dates, status, admission source, discharge disposition, and encounter type. | Last 12 months |

### Important data limitations

- The app is read-only. It does not create or update FHIR resources.
- The app can display only data that the connected FHIR server returns and that the patient has authorized the app to read. A missing section or field does not necessarily mean the event, test, medication, or clinician does not exist.
- Missing or incomplete FHIR fields are displayed as **Not recorded** where possible. A malformed record may be omitted or identified as incomplete; other sections are designed to continue loading independently.
- The Schedule I/II medication comparison is **not a complete medication list**. It shows only potential matches found by comparing medication names/ingredients against a limited reference list. It is not an authoritative or legal determination of a drug's schedule. Confirm the exact ingredient, formulation, strength, and current federal and state rules using authoritative sources.
- Hospitalizations are identified from inpatient Encounter records coded as inpatient (for example, class code `IMP`). Other encounter classifications may not appear as hospitalizations.
- The physician section depends on Encounter, Practitioner, and PractitionerRole data being available and authorized.

## QR-code sharing

The app can create a QR code and share page containing the categories selected by the patient:

- Patient identity
- Summary measurements
- Laboratory results from the last 12 months
- MRI, CT, CTA, X-ray, ultrasound (US), and DEXA study types and dates from the last 12 months only (no general clinical notes, images, or report contents/results)
- Potential Schedule I/II medication matches
- Medical appointments, treating clinicians, specialties, and healthcare organizations from the last 36 months
- Hospitalizations from the last 12 months

The selected data is embedded in the share URL (compressed when the browser supports it); it is not uploaded to a separate app database. **Anyone who has the share URL or QR code may be able to view the information it contains.** Share it only with someone the patient intends to receive the selected health information. Very large selections may exceed the practical size limit for a single QR code.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Patient dashboard, FHIR data readers, and QR sharing workflow. |
| `launch.html` | Starts the standalone SMART launch and OAuth authorization. |
| `share.html` | Decodes and displays the patient-selected information embedded in a share URL and generates its QR code. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Project description, data coverage, limitations, and publishing instructions. |

## Publish and verify

1. Put these files, including `.nojekyll`, at the root of a GitHub project repository and push them to `main`.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then **main** and **/(root)**. Save.
3. After deployment, open `launch.html`. The SMART sandbox asks you to sign in as a patient. Before sign-in, `launch.html` presents a plain-language review of the requested data categories and look-back periods. After the patient chooses to continue and authorizes access, the app opens `index.html` and displays the available patient information.

| Page | Default GitHub Pages URL |
| --- | --- |
| App, after sign-in | `https://<owner>.github.io/<repo>/` |
| Health check | `https://<owner>.github.io/<repo>/health.html` |
| Patient sign-in | `https://<owner>.github.io/<repo>/launch.html` |

These URLs assume a project site with the default domain. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/`, with the file paths directly under that root. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)


## Launch instructions

1. **First URL to open:** Open the published patient sign-in page:
   [https://slaypmr-cell.github.io/Smart-App/launch.html](https://slaypmr-cell.github.io/Smart-App/launch.html).
   Do not start with the SMART sandbox URL or the dashboard URL; the app's launch page presents the patient-facing data-access review first.

2. **Sandbox or launcher to use:** Use the **SMART Health IT R4 sandbox** at [https://launch.smarthealthit.org/](https://launch.smarthealthit.org/). The app's `launch.html` page is the launcher for this workflow and constructs the sandbox FHIR endpoint. You do not need to configure a separate launcher.

3. **Launch mode:** Use the **patient standalone** launch mode (the app's sandbox configuration uses launch type `3`). This is a standalone patient sign-in, not an EHR-launched workflow.

4. **Public configuration values and settings:** The current app is configured with these non-secret values:
   - SMART client ID: `my_web_app` (public client; no client secret is used).
   - FHIR version: R4.
   - Redirect URI: `index.html` relative to the published app URL, which resolves to `https://slaypmr-cell.github.io/Smart-App/index.html`.
   - Requested scopes: `launch/patient`, `openid`, `fhirUser`, and read-only patient scopes for `Patient`, `Observation`, `ImagingStudy`, `DiagnosticReport`, `MedicationRequest`, `MedicationDispense`, `Encounter`, `Practitioner`, `PractitionerRole`, and `Organization`.
   - No client secret or other private credential should be entered. If adapting the app for another SMART server, its public client registration, issuer URL, and redirect URI must be configured for that server.

5. **Steps to launch, in order:**
   1. Publish the repository to GitHub Pages using the settings in **Publish and verify** above.
   2. Open `https://slaypmr-cell.github.io/Smart-App/launch.html`.
   3. Read the data-access review, including the categories and look-back periods the app requests.
   4. Select **Continue to patient sign-in**.
   5. Complete the patient sign-in in the SMART Health IT R4 sandbox and authorize the requested read-only access.
   6. Allow the sandbox to redirect back to the app's `index.html` dashboard.
   7. Review the patient information that is available. Use **Generate QR Code** to choose the categories to share, if desired.

6. **What a successful launch should show:** After authorization, the app should return to the GitHub Pages dashboard and display the signed-in patient's identity plus any available measurements, laboratory results, qualifying imaging studies, potential Schedule I/II medication matches, treating clinicians/appointments, and hospitalizations. Some sections may show **Not recorded**, an empty-state message, or an access/data limitation when the sandbox has no matching records; that does not by itself mean launch failed. The **Generate QR Code** control should be available once the patient session has loaded.

## Patient sign-in and FHIR access

`launch.html` starts a standalone launch at the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). The app uses SMART authorization and the signed-in patient's ID to scope its FHIR searches to that patient. The requested read scopes include:

```text
launch/patient openid fhirUser
patient/Patient.read
patient/Observation.read
patient/ImagingStudy.read
patient/DiagnosticReport.read
patient/MedicationRequest.read
patient/MedicationDispense.read
patient/Encounter.read
patient/Practitioner.read
patient/PractitionerRole.read
patient/Organization.read
```

The app uses the SMART JavaScript client to restore the authorized session and read the Patient resource before requesting the other patient data. [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)

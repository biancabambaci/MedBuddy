# MedBuddy

A SMART on FHIR app for caregivers. MedBuddy helps a caregiver keep track of the medicines of someone they look after. It shows each current medicine with its dose, how often to take it, status, who prescribed it, why, and when a refill is due, next to the person's allergies and upcoming appointments. The caregiver can print the list or share it with a clinic as a SMART Health Link QR code.

All data is synthetic, from the SMART Health IT sandbox. Nothing here is a real person.

## Launch instructions (for reviewers)

| | |
| --- | --- |
| First URL to open | https://biancabambaci.github.io/Smart-App/launch.html |
| Sandbox | [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/) (synthetic patients) |
| Launch mode | Patient standalone launch. No EHR or launcher setup is needed. |
| Settings to enter | None. The public client ID `my_web_app`, the scopes and the sandbox address are already in `launch.html`. There is no client secret. |

Steps:

1. Open https://biancabambaci.github.io/Smart-App/launch.html.
2. The browser goes to the sandbox's **Patient Login** page. Choose **Bret Abdul Hayes** from the list (he has 16 current medicines) and select **Login**. The sandbox says any password is accepted.
3. On **Authorize App Launch**, select **Approve**.
4. The browser returns to https://biancabambaci.github.io/Smart-App/index.html.

**A successful launch shows:**
- A yellow "Synthetic test data" banner.
- **Medicines for** the person's name, with their age, birth date and gender, and three numbers: current medicines, high-risk allergies, and the next appointment date.
- **Medicines**, with a choice between *Current* and *All on record*, and a **Print for the pharmacy** button. Each medicine card shows its dose, how often, status, who prescribed it, why, when it was last prescribed, and its refill. When the prescription only has written directions, they appear as "How to take: …" instead of the dose and how-often chips.
- **Allergies**, **Upcoming appointments**, and **Share with a clinic** (a **Create QR code** button).
- On a phone, Allergies come first, then Medicines.

Some sandbox patients have no prescriptions, and MedBuddy then says so instead of showing an empty list. For a fuller example, use these links. Each one signs in straight away with that sample patient:

- **Robert James Miller** (5 current medicines and a high-risk allergy): https://biancabambaci.github.io/Smart-App/launch/launch.html?patient=5118361
- **Bret Abdul Hayes** (16 current medicines): https://biancabambaci.github.io/Smart-App/launch/launch.html?patient=brownbag-bret

Approve access if the sandbox asks. **Choose any sample patient** on the MedBuddy home page offers the same examples, plus **Browse patients**. That opens every sample patient in a new window: allow pop-ups, pick one, and select the submit button there.

To try sharing, select **Create QR code**. A QR code appears. Scan it with a phone, or select **Open what the clinic will see**.

Health check: https://biancabambaci.github.io/Smart-App/health.html shows "OK" when GitHub Pages is serving the files.

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Starts the SMART standalone patient launch with `FHIR.oauth2.authorize()` |
| `index.html` | Redirect target. Completes sign-in with `FHIR.oauth2.ready()`, reads the FHIR data, shows MedBuddy, prints, and shares |
| `launch/launch.html` | Optional patient browser that starts the same launch for any sandbox patient |
| `health.html` | Static hosting smoke check |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Requirement 1: Working app and clear purpose

- **Intended user:** a caregiver, such as an adult child, helping a family member who takes several medicines.
- **Problem:** medicine information is scattered across prescriptions written over many years. At every new appointment or pharmacy visit, the caregiver is asked to list the medicines and allergies from memory.
- **What the user can do:**
  - See current medicines in plain language, with dose and how often as separate items ("1 dose", "once a day") instead of coded timing, plus status, who prescribed each one and why.
  - See upcoming appointments and when each refill is due.
  - Check allergies first, with high-risk ones labelled in words.
  - Switch to the full medicine history.
  - Print the list for the pharmacy.
  - Share it with a clinic as a QR code.
- **Changes from the starter app:** the starter showed a patient summary list. MedBuddy is a new, caregiver-focused medicine view:
  - Prescriptions grouped by medicine (RxNorm code), keeping the newest. A medicine prescribed many times shows once, with a "Times prescribed" count.
  - Current vs all filter based on the status of the newest prescription.
  - Dosing directions written in plain language from `dosageInstruction` timing and dose.
  - Prescriber and reason looked up by following FHIR references to Practitioner and Condition.
  - Summary counts and a printable layout.
  - Honest missing-data messages, and checks of the granted scopes before each read.
  - Upcoming appointments, and refill due dates from pharmacy fill records.
  - A medicine-focused IPS with patient-facing sharing.
- **Planned in Week 7, now built:**

  | Planned information | FHIR resource | Shown as |
  | --- | --- | --- |
  | The person being cared for | Patient | Name, birth date, age, gender |
  | Current medicines | MedicationRequest | Medicine name, dose, how often, status |
  | Who prescribed each medicine | Practitioner | Prescriber name |
  | Allergies | AllergyIntolerance | Substance, reaction, severity, risk (criticality) |
  | Upcoming appointments | Appointment | Date and time, reason, status |
  | When a refill is due | MedicationDispense | Last fill date + days' supply |

## Requirement 2: FHIR data retrieval and use

**Sandbox:** SMART Health IT R4 (`https://launch.smarthealthit.org/v/r4/sim/<launch options>/fhir`), FHIR R4.

**Requests** (in `loadEverything()` and `resolveAll()` in `index.html`; `<id>` is `client.patient.id`, the patient chosen at sign-in):

| Purpose | Resource | Request |
| --- | --- | --- |
| Who is being cared for | Patient | `client.patient.read()` → `GET Patient/<id>` |
| Medicines | MedicationRequest | `GET MedicationRequest?patient=<id>&_count=200` (up to 5 pages) |
| Allergies | AllergyIntolerance | `GET AllergyIntolerance?patient=<id>&_count=100` |
| Who prescribed it | Practitioner | `GET Practitioner/<id>` for each distinct `MedicationRequest.requester` |
| Why it was prescribed | Condition | `GET Condition/<id>` for each distinct `MedicationRequest.reasonReference` |
| Upcoming appointments | Appointment | `GET Appointment?patient=<id>&date=ge<today>&_sort=date&_count=20` |
| Refills | MedicationDispense | `GET MedicationDispense?patient=<id>&_count=200` |

**How the resources relate:**
- `MedicationRequest.subject`, `AllergyIntolerance.patient`, `MedicationDispense.subject` and `Appointment.participant.actor` point to the Patient. Searching with `patient=<id>` returns only that person's records.
- Each MedicationRequest points to a **Practitioner** (`requester`) and often to a **Condition** (`reasonReference`). MedBuddy reads each referenced resource once and uses its name or code text.
- A MedicationDispense records a fill of a medicine. MedBuddy links fills to medicines by the same RxNorm code.

**How the app uses the responses:**
- `medicineRows()` groups MedicationRequests by `medicationCodeableConcept` code and keeps the newest by `authoredOn`. The current view keeps medicines whose newest `status` is `active` or `on-hold`, and `entered-in-error` is ignored.
- `doseText()` reads `dosageInstruction[0].doseAndRate[0].doseQuantity`. `howOften()` reads `timing.repeat.frequency/period/periodUnit` and `asNeededBoolean`. `writtenDirections()` shows `dosageInstruction[0].text` when present.
- `refillText()` matches MedicationDispense to the medicine by RxNorm code: refill due = newest `whenHandedOver` + `daysSupply`.
- `renderAppointments()` keeps appointments starting today or later (not cancelled) and shows `start`, `description` (or `serviceType`/`reasonCode`) and `status`.
- Allergies use `code`, `reaction[0].manifestation`, `reaction[0].severity`, `criticality` and `clinicalStatus`.

## Requirement 3: SMART workflow and settings

Library: [fhirclient.js 3.0.1](https://docs.smarthealthit.org/client-js/).

| Component | In MedBuddy |
| --- | --- |
| Launch type | **Standalone patient launch.** The user starts at `launch.html`, not inside an EHR. The server address is set in `launch.html` (`iss`). The launch context (which patient) is chosen at the sandbox's Patient Login because the app requests `launch/patient`. The sandbox then returns the patient id with the token. |
| FHIR server base URL (`iss`) | `https://launch.smarthealthit.org/v/r4/sim/<options>/fhir`. The `<options>` segment tells the sandbox to run a patient standalone launch. fhirclient reads `<iss>/.well-known/smart-configuration` to discover the authorization and token endpoints. |
| Client ID | `my_web_app`. It is a public name that identifies MedBuddy to the authorization server and is not a secret. A **client secret** is a password that only server-side (confidential) apps have; MedBuddy runs in the browser and has none. An **access token** is issued after each sign-in and is what actually unlocks data. |
| Scopes | `launch/patient`: pick a patient at sign-in and tell the app which. `openid fhirUser`: identify who signed in. `patient/Patient.read`: the person's details. `patient/MedicationRequest.read`: prescriptions. `patient/AllergyIntolerance.read`: allergies. `patient/Condition.read`: the reasons for prescriptions. `patient/Practitioner.read`: prescriber names. `patient/Appointment.read`: upcoming appointments. `patient/MedicationDispense.read`: pharmacy fills, for refill dates. The server may grant fewer. MedBuddy reads the granted list from the token response (`grantedScopes()` in `index.html`) and skips anything not granted, showing a "Not shown: MedBuddy was not given access…" message instead. |
| Redirect URI | `index.html`, which fhirclient expands to `https://biancabambaci.github.io/Smart-App/index.html` (`../index.html` from `launch/launch.html`). After sign-in, the sandbox redirects the browser there with `?code=…&state=…`. It must match the app's registered or expected URL so that an authorization code can only be delivered to this app. |
| Starting authorization | `launch.html`: `FHIR.oauth2.authorize({ clientId, scope, redirectUri, iss })`. It discovers the endpoints, stores a random `state`, and sends the browser to the sandbox's authorize endpoint. |
| Completing authorization | `index.html`: `FHIR.oauth2.ready()`. It reads `code` and `state` from the address bar, checks the state, and POSTs the code to the token endpoint (the **authorization-code → access-token exchange**). It receives the access token, granted `scope` and `patient`, keeps them in `sessionStorage`, and returns a `client`. Every `client.request()` then sends `Authorization: Bearer <access token>`. |

Flow: `launch.html` → `authorize()` → sandbox Patient Login and Approve → redirect to `index.html?code=…&state=…` → `ready()` exchanges the code for an access token → `client.request("MedicationRequest?patient=<id>")` and the other reads, each with the token.

## Requirement 4: Accurate and understandable information

- Each medicine is a card styled like a pharmacy label, in Atkinson Hyperlegible, a typeface designed for low-vision readers. Every detail has its own label (Prescribed by, Why, Last prescribed, Refill), set in two aligned columns.
- Status ("Active", "On hold") and allergy risk ("High risk") are written in words, not shown by colour alone.
- Dates are written out ("Nov 21, 2023"), and SNOMED's technical tags such as "(disorder)" are removed from condition names.
- The layout works on a phone, with allergies first.
- Missing information is never turned into "none":
  - **No allergy records:** "No allergy records were found. That is not the same as 'no known allergies': ask the person or their doctor before any new medicine."
  - **No active prescriptions:** "…does not confirm the person takes no medicines: over-the-counter medicines and prescriptions from other clinics may be missing."
  - **Request failed:** "…could not be loaded. This section is unavailable; it does not mean there are none."
  - **Scope not granted:** "Not shown: MedBuddy was not given access to … records."
  - **Missing fields:** dashed chips read "Dose not recorded" or "How often not recorded". Other fields read "Not recorded", or "Not available" when a prescriber or reason could not be looked up.
  - **No upcoming appointments:** "…were found in this record. Appointments booked at other clinics will not show here."
  - **No refill data:** "No pharmacy fill records". No date is guessed.
- In the shared IPS, empty sections use the `emptyReason` code `unavailable`, never `nilknown`.
- **Shown limitations:** a synthetic-data and "not medical advice" banner, and a reminder to check with the pharmacist before changing any medicine.

## Requirement 5: Responsible development

- **Synthetic data:** MedBuddy connects only to the SMART Health IT sandbox, whose patients are generated (Synthea). The page says so. Only synthetic data is ever shared to the public SHL demo server.
- **Secret protection:** the repository has no secrets. The client ID is public and there is no client secret. The access token lives only in the browser's `sessionStorage` for that tab and is cleared by **Sign out**. It is never logged, committed, put in a URL or shown on screen. The SHL encryption key is generated in the browser for each link and travels only inside the link, never to the server. The SHL `managementToken` is used once and not stored. Demo recordings avoid DevTools storage panels.
- **Limitations:**
  - Read-only. The medicine list comes from prescriptions (MedicationRequest). Medicines the person reports taking (MedicationStatement) are not read, so over-the-counter medicines and outside prescriptions can be missing.
  - "Current" means the newest prescription is active or on hold, which is not proof the person still takes the medicine.
  - No drug–allergy or drug–drug interaction checking.
  - Up to 5 pages of prescriptions.
  - Dose and how often come from structured fields. When a prescription only has written directions, MedBuddy shows them as written and does not interpret them.
  - The IPS is assembled in the browser and has not been checked by a validator.
  - Link expiry is set in the link but may not be enforced by the demo server, and links can't be revoked.
  - No passcode.
  - **Refills:** the SMART Health IT sandbox has no MedicationDispense records, so every refill reads "No pharmacy fill records" there. MedBuddy never estimates a refill date without a fill record.
  - **Appointments:** only a few sandbox patients have upcoming appointments. Appointments booked at other clinics are not shown.

## Requirement 6: Kill the Clipboard feature

- **What it shares:** an International Patient Summary (FHIR `Bundle` of type `document`) with the Patient, current medicines (with prescriber names and reasons inlined), allergies, and the conditions that are reasons for those medicines.
- **How it works:** when the user selects **Create QR code**, MedBuddy runs five steps.
  1. **Retrieve:** uses the FHIR data already loaded after sign-in.
  2. **Assemble:** `ipsBundle()` builds the document. A `Composition` comes first, with Medications (`10160-0`), Allergies (`48765-2`) and Problems (`11450-4`) sections.
  3. **Encrypt:** `jose` encrypts it as a JWE (`alg: dir`, `enc: A256GCM`) with a random 32-byte key made in the browser.
  4. **Upload:** `POST https://api.vaxx.link/api/shl` returns an `id` and `managementToken`. `POST /api/shl/{id}/file` with that token uploads the encrypted file.
  5. **Share:** builds `{url, key, exp, label}`, encodes it as a `shlink:/` link, puts the viewer address in front, and draws a QR code.
- **What the recipient sees:** scanning the QR code opens the SMART Health Links viewer. It downloads the encrypted file, decrypts it with the key from the link, and shows the medicines and allergies.
- **How it reduces repeated entry:** the clinic gets the medicine list, allergies and reasons directly from the record, already coded, instead of the caregiver writing them on an intake form from memory. **Print for the pharmacy** covers places that don't scan QR codes.
- **Works now:** link, QR code, recipient view, printed list, and 7-day expiry in the link.
- **Planned:** choosing what to include, a passcode (`P` flag), revoking links, a medication reminder schedule, and IPS validation.

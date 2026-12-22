# MedBuddy

**Every medicine, in one place.** MedBuddy is a SMART on FHIR web app for caregivers. It shows a family member's current medicines with their dose, how often to take them, who prescribed them and why, and when a refill is due. Allergies and upcoming appointments sit alongside. The list can be printed or shared with a clinic as an encrypted QR code.

**Live demo:** https://biancabambaci.github.io/MedBuddy/ (synthetic test data only)

![MedBuddy showing a sample patient's medicines, allergies and upcoming appointments](docs/screenshot-desktop.png)

## Why

At every appointment and pharmacy visit, caregivers are asked the same questions: what medicines does she take, how often, what for, and is she allergic to anything? The answers already exist in the health record, spread across years of coded prescriptions. MedBuddy reads them with the standards health systems use and turns them into a list a family member can read, check and share.

## Features

- **A portal-style medicine list:** each medicine shows its dose, how often, what it is for and its status. It opens to show what the medicine is (its main ingredient and what it is often used for, in everyday words), the prescriber, last prescribed date and refill due date. Repeat prescriptions are grouped, so each medicine appears once.
- **New medicines flagged:** anything first prescribed in the last 90 days is tagged "New".
- **Allergies:** substance, reaction, severity and risk.
- **Upcoming appointments** and **care team**: who prescribes what.
- **Current or full history**, and a print layout for the pharmacy.
- **Share with a clinic:** an International Patient Summary, encrypted in the browser, as a SMART Health Link QR code.
- **Honest about gaps:** missing data is never shown as "none". For example, "No allergy records were found" is not "no known allergies".

## Try it

[Sign in as Reyna Ziemann](https://biancabambaci.github.io/MedBuddy/launch/launch.html?patient=76d2fa2d-66a6-4823-8dab-52cd70822844), a sample patient with 5 medicines and 10 allergies, then select **Approve**.

## How it works

MedBuddy is a static site with no server of its own. The browser signs in with SMART on FHIR and reads FHIR R4 data directly from the sandbox.

```mermaid
sequenceDiagram
    actor C as Caregiver
    participant L as launch.html
    participant S as SMART sandbox
    participant A as index.html
    C->>L: Sign in to the record
    L->>S: authorize() with client ID, scopes, redirect URI
    S->>C: Approval page
    S->>A: Redirect with an authorization code
    A->>S: ready() exchanges the code for an access token
    A->>S: Read FHIR resources for this patient
    A->>C: Medicines, allergies, appointments, refills
```

| Need | FHIR resource |
| --- | --- |
| The person being cared for | Patient |
| Medicines: dose, how often, status | MedicationRequest |
| Who prescribed it, and why | Practitioner, Condition |
| Allergies | AllergyIntolerance |
| Upcoming appointments | Appointment |
| Refill due dates | MedicationDispense |

**Built with:** HTML, CSS and JavaScript, with no framework or build step, hosted on GitHub Pages. It uses [fhirclient.js](https://docs.smarthealthit.org/client-js/) for SMART on FHIR, the [SMART Health IT sandbox](https://launch.smarthealthit.org/) for synthetic patients, [RxClass](https://lhncbc.nlm.nih.gov/RxNav/APIs/RxClassAPIs.html) for medicine information, [IPS](https://hl7.org/fhir/uv/ips/) and [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) for sharing, and the [Atkinson Hyperlegible](https://www.brailleinstitute.org/freefont/) typeface, made for low-vision readers.

## Accessibility

Every page passes an [axe-core](https://github.com/dequelabs/axe-core) WCAG 2.2 AA check at desktop and phone widths. Everything works by keyboard, with a skip link and visible focus. Status and risk are written in words, not shown by colour alone. The layout reflows to one column on phones and at 200% zoom.

| Phone | Home page |
| --- | --- |
| ![MedBuddy on a phone](docs/screenshot-phone.png) | ![MedBuddy home page](docs/screenshot-home.png) |

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The app: completes sign-in, loads and shows the data, prints and shares |
| `launch.html` | Starts sign-in; each SMART setting is labelled in comments |
| `launch/launch.html` | Sign in as a chosen sample patient |
| `health.html` | Confirms the site is online; no data |
| `docs/` | README screenshots |

To run it locally, clone the repository, run `python3 -m http.server 8000` in its folder, and open http://localhost:8000/launch.html.

---

## Technical details

I used HL7's Break the Code FHIR course to support this learning. The sections below explain how MedBuddy works in more depth.

### How to launch it

| | |
| --- | --- |
| First URL to open | https://biancabambaci.github.io/MedBuddy/launch.html |
| Sandbox | [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/) (synthetic patients) |
| Launch mode | Standalone patient launch. No EHR or launcher setup. |
| Settings to enter | None. The public client ID (`my_web_app`), scopes and sandbox address are in `launch.html`. There is no client secret. |

1. Open https://biancabambaci.github.io/MedBuddy/launch.html.
2. On **Authorize App Launch**, select **Approve**. MedBuddy signs in as the sample patient Reyna Ziemann, so the sandbox's patient list is skipped.
3. MedBuddy opens at `index.html` and shows the patient's name, age and birth date, shortcut tiles, then the medicines, allergies, appointments and care team, and a **Create QR code** button.

To see another sample patient, select **choose a sample patient** on the MedBuddy home page and use **Browse patients**. The sandbox's own login list shows only 10 people, often other testers' records, so MedBuddy doesn't use it. Some patients have no prescriptions, and MedBuddy then says so.

### 1. Purpose

- **User:** a caregiver helping a family member who takes several medicines.
- **Problem:** medicine information is scattered across years of prescriptions, and caregivers are asked to repeat it from memory at every visit.
- **What they can do:** review current medicines in plain language, check allergies, see appointments, refills and the care team, print the list, and share it as a QR code.
- **Beyond the course starter app:** the starter showed a general patient summary. MedBuddy adds:
  - prescriptions grouped by medicine
  - a current or full-history view
  - dose and how often in plain words
  - prescriber and reason, found by following FHIR references
  - what each medicine is and what it is often used for, from the National Library of Medicine, in plain language
  - "New" medicine flags
  - appointments, refills from pharmacy fills, and the care team
  - honest missing-data messages, a print layout and an accessible design

### 2. FHIR data retrieval and use

**Sandbox:** SMART Health IT, FHIR R4. All searches use `client.patient.id`, the patient chosen at sign-in (`loadEverything()` in `index.html`):

| Request | Used for |
| --- | --- |
| `Patient/<id>` | Name, birth date, gender |
| `MedicationRequest?patient=<id>` | Medicines: `medicationCodeableConcept`, `dosageInstruction`, `status`, `authoredOn` |
| `Practitioner/<id>`, `Condition/<id>` | Each prescription's `requester` and `reasonReference` |
| `AllergyIntolerance?patient=<id>` | `code`, `reaction`, `criticality`, `clinicalStatus` |
| `Appointment?patient=<id>&date=ge<today>` | `start`, `description`, `status` |
| `MedicationDispense?patient=<id>` | Refill due = `whenHandedOver` + `daysSupply` |

The clinical resources point to the patient (`subject`, `patient` or `participant`). Each prescription points to a Practitioner and often a Condition, which MedBuddy reads once each. `medicineRows()` groups prescriptions by RxNorm code and keeps the newest. `doseText()` and `howOften()` turn dosage data into words, and `refillText()` matches pharmacy fills to medicines by code.

**What each medicine is:** `addWhatItIs()` sends the prescription's RxNorm code (RxCUI) to the National Library of Medicine's [RxClass API](https://lhncbc.nlm.nih.gov/RxNav/APIs/RxClassAPIs.html). It shows the main ingredient and the conditions the medicine is often used for (MED-RT `may_treat` only; "should not be used with" entries are ignored). `plainWords()` turns common medical terms into everyday words, such as "Hypertension" into "high blood pressure". Only the medicine code is sent, never the patient's name or ID.

### 3. SMART on FHIR sign-in and settings

Library: [fhirclient.js 3.0.1](https://docs.smarthealthit.org/client-js/). Each item is labelled in the code comments.

| Component | MedBuddy |
| --- | --- |
| Launch type | Standalone patient launch. The user opens `launch.html` directly. The server and the sample patient are set in code, and the sandbox returns the patient (launch context) with the token because the app requests `launch/patient`. |
| `iss` | `https://launch.smarthealthit.org/v/r4/sim/<options>/fhir`. fhirclient discovers the authorize and token endpoints from `<iss>/.well-known/smart-configuration`. |
| Client ID | `my_web_app`, a public name for the app. A client secret is a password for server-side apps, and MedBuddy has none. An access token is issued at each sign-in and grants data access. |
| Scopes | `launch/patient` and `openid fhirUser`, plus `patient/<Type>.read` for Patient, MedicationRequest, AllergyIntolerance, Condition, Practitioner, Appointment and MedicationDispense. The server may grant fewer. MedBuddy checks the granted list (`grantedScopes()`) and shows "Not shown: MedBuddy was not given access…" for anything missing. |
| Redirect URI | `index.html`, which becomes `https://biancabambaci.github.io/MedBuddy/index.html`. The sandbox returns the browser there with `?code=…&state=…`. It must match the registered address, so a code can only reach this app. |
| `FHIR.oauth2.authorize()` | In `launch.html`: discovers the endpoints, saves a random `state` and redirects to the sandbox's authorize endpoint. |
| `FHIR.oauth2.ready()` | In `index.html`: reads `code` and `state`, checks the state, and exchanges the code for an access token, granted scopes and patient id at the token endpoint. Then every `client.request()` sends `Authorization: Bearer <token>`. |

### 4. Accurate and understandable information

- Each medicine is a labelled row that opens for details. Status and allergy risk are written in words. Dates are written out, and technical SNOMED tags such as "(disorder)" are removed.
- Missing data says what is actually known:
  - "No allergy records were found. That is not the same as 'no known allergies'."
  - "No active prescriptions were found… over-the-counter medicines and prescriptions from other clinics may be missing."
  - A failed request says the section could not be loaded, not that there is nothing.
  - Missing fields read "Not recorded", and refills without fill records read "No pharmacy fill records". Dates are never guessed.
- In the shared summary, empty sections use `emptyReason` "unavailable", never "nilknown".
- A banner states that the data is synthetic and not medical advice.

### 5. Responsible development

- **Synthetic data:** MedBuddy connects only to the SMART Health IT sandbox of generated patients. Only synthetic data is shared to the public demo server. The medicine lookup sends the National Library of Medicine only the medicine code, never patient details.
- **Secrets:** the repository has no secrets and no client secret. The access token stays in the browser tab's session storage and is cleared on sign-out. It is never logged, committed or shown. The QR sharing key is created in the browser and travels only inside the link.
- **Limitations:**
  - Read-only.
  - Medicines come from prescriptions only, so over-the-counter medicines may be missing. "Current" means the newest prescription is active.
  - There is no interaction checking. "Often used for" describes the medicine in general, not this patient's reason for taking it, which comes only from the prescription. The everyday-words list covers common terms; others are shown as written.
  - The sandbox has no pharmacy fill records, so refills always read "No pharmacy fill records" there. Few sandbox patients have upcoming appointments.
  - The shared summary has not been checked by a validator, and the demo server may not enforce the link's expiry.

### 6. Sharing with a clinic (Kill the Clipboard)

- **What it shares:** an International Patient Summary with the patient, current medicines (prescriber and reason included), allergies, and the conditions those medicines treat.
- **How it works:** **Create QR code**
  1. assembles the IPS document Bundle (`ipsBundle()`)
  2. encrypts it with `jose` (`dir`, `A256GCM`) using a random key
  3. uploads the encrypted file to `api.vaxx.link`
  4. builds a `shlink:/` link holding the address and key, with a 7-day expiry
  5. shows it as a QR code

  Scanning opens the SMART Health Links viewer, which downloads, decrypts and displays the summary.
- **Why it matters:** the clinic receives coded medicines and allergies from the record, instead of the caregiver rewriting them on an intake form.
- **Planned:** choosing what to share, a passcode, and revoking links.

# AushadhProof 💊🔍

Check a medicine pack before you trust it. AushadhProof compares a photo of a medicine package with one verified reference image, marks every layout difference in red, checks the barcode and printed expiry date, and gives the patient practical safety information in the same place.

Built at DevNexus, a 36-hour hackathon, by Team Ami tomake valobasi. Demo video: not recorded yet (the matching physical packs were not available during the event) · Live demo page: none yet

## The problem
- Counterfeit and substandard medicines are hard to spot, and manual packaging checks are slow and inconsistent.

- Patients rarely know the right time to take a medicine, whether a cheaper generic exists, or what side effects to watch for.

- Expiry dates and labels can be altered, and every company prints dates in its own format.

## Our solution
A lightweight web app that works with no AI model training and no cloud. One reference image per product is enough.

1. **Verify the pack:** align the sample photo to the reference, subtract the two images, and highlight differences in red.
2. **Check the identity details:** barcode match and per-company expiry date validation (OCR).
3. **Inform the patient:** best time to take it, cheaper alternatives, side effects, and cautions for newborns and older adults.

## Features

| Feature | Status |
|---------|--------|
| Email OTP login (5-minute expiry, 5 tries, demo-mode fallback)| | ✅ Built |
| Pack layout check: image diff with noise filtering, red-box highlights, defect % and PASS / FLAGGED verdict | | ✅ Built |
| Auto-align for tilted photos (SIFT feature matching + homography) | ✅ Built |
| Barcode check against the medicine database (pyzbar, or typed fallback) | ✅ Built |
| Expiry date check with OCR and a per-company date format table | ✅ Built |
| Medicine search with pack photo, uses, best time to take, warnings, interactions, storage | ✅ Built |
| Cheaper generic options, savings %, and why the brand costs more | ✅ Built |
| Animated side-effect cards (green, amber, pulsing red for serious ones) | ✅ Built |
| Newborn / elderly caution banners | ✅ Built |
| "My schedule": save dose times per medicine | ✅ Built |
| Check history and pass/flag statistics | ✅ Built |
| Multi-medicine "do not take together" alerts | 🛠 Roadmap |
| Price-change alerts (too high / too low) | 🛠 Roadmap |
| RFID tag verification (needs a hardware reader) | 🛠 Roadmap |
| Watermark detection | 🛠 Roadmap |
| Logo-update tolerance (logo may change, barcode and RFID may not) | 🛠 Roadmap |
| Animated 3D interface with dark/light switch | 🛠 Roadmap |

## How it works

```text
Browser (HTML/CSS/JS)  --JSON/upload-->  Flask API  -->  OpenCV engine
                                            |              1. resize / SIFT align
                                            v              2. blur + absdiff + threshold
                                         SQLite            3. ignore tiny regions (noise)
                                                           4. red boxes + defect score
                                                           5. barcode + OCR date check
```

Tuning knobs (top of `cv_engine.py`): `THRESH`, `MIN_AREA_FRAC`, `FAIL_PCT`. A pack passes only if the layout, barcode, and date checks all pass.

## Tech stack
Python · Flask · OpenCV · NumPy · SQLite · (optional) pytesseract + Tesseract, pyzbar · HTML · CSS · vanilla JavaScript

## Run it locally

```bash
pip install -r requirements.txt
python run.py
```

Open http://127.0.0.1:5000. `run.py` creates the database and sample images automatically. If something fails, run `python check_setup.py`.

Real OTP emails (optional): create a Gmail App Password and set `SMTP_USER` and `SMTP_PASS`. Without them the OTP is shown on screen (demo mode).

## Demo walk-through
1. Sign in with any email and use the OTP shown on screen.
2. Medicine info: search "Crocin" and explore timing, cheaper option, side effects, and the newborn/elderly banners.
3. Verify package: choose Crocin 500, pick `crocin_ok.png`, barcode `8901000001`, date `08/2028` → PASS.
4. Try `crocin_shift.png` or `crocin_logo.png` → FLAGGED with red boxes. `crocin_tilted.png` needs "photo at an angle" ticked.
5. Use a wrong barcode on the genuine sample → FLAGGED.

## Standalone browser demo
The `demo/` folder holds a browser-only preview that needs no backend. It is a simplified front-end prototype, not the OpenCV engine. Pack verification is a basic pixel-similarity preview, the OTP login is generated locally (no email is sent), and live camera barcode scanning only works in browsers that support it (otherwise upload a barcode image or type the code). It also includes a medicine library (7 sample records), a medicine schedule (reminders are stored in the browser and are not sent as notifications), local verification history, prescription upload (a local preview, no OCR) and a help desk.

## Screenshots

These screenshots are from the standalone browser demo in `demo/`. It is a simplified preview and not the OpenCV engine.

![Medicine library](./screenshots/medicine-library.png)
*Medicine library with 7 sample medicine records.*

![Pack verification preview](./screenshots/pack-verification-dark.png)
*Pack verification preview (dark mode). It is a basic similarity preview, not the OpenCV engine.*

![Medicine schedule](./screenshots/medicine-schedule.png)
*Medicine schedule: dose reminders saved in the browser.*

![Medicine scanner](./screenshots/medicine-scanner.png)
*Medicine scanner: barcode upload or manual entry.*

![Prescription upload](./screenshots/prescription-upload.png)
*Prescription upload: a local preview with no OCR.*

![Help desk](./screenshots/help-desk.png)
*Help desk with FAQs about what the tool can and can't do.*

![Login screen](./screenshots/login-email.png)
*Sign-in screen with a test email.*

![OTP screen](./screenshots/login-otp.png)
*Demo OTP shown on screen. No email is sent in standalone mode.*

## Project structure

```text
app.py            Flask API (auth, medicines, checks, schedule, history)
db.py             SQLite schema + sample data
cv_engine.py      Image diff, alignment, barcode, OCR date check
make_samples.py   Generates reference images and test samples
run.py            One-command start
check_setup.py    Environment self-check
static/           index.html, app.js, style.css, images
demo/             Standalone front-end prototype
```

## API
- `POST /api/auth/request-otp` · `POST /api/auth/verify` · `POST /api/auth/logout` · `GET /api/me`
- `GET /api/medicines?q=` · `GET /api/medicines/<id>` · `GET /api/samples`
- `POST /api/check` · `GET /api/checks` · `GET /api/stats`
- `GET|POST /api/reminders` · `DELETE /api/reminders/<id>`

## Database
`users`, `medicines`, `generics`, `side_effects`, `company_formats` (date format and position per company), `checks`, `reminders`

## Limitations (we want to be upfront)
- All medicine data, prices, and safety notes are sample data. They must be replaced with verified label data before any real use.

- We tested with generated sample packs, not a large set of real packs, so we do not claim an accuracy figure.

- A pixel-perfect counterfeit would pass the layout check. This tool catches careless fakes and flags packs for human review.

- OCR works best on flat, well-lit, printed dates. Glossy or curved packs need more work.

- This is an information and screening tool, not medical advice. Always consult a doctor or pharmacist.

## Roadmap
Combination-conflict alerts · price anomaly alerts · RFID reader support · watermark detection · logo-update tolerance · mobile camera capture · verified drug database · animated 3D interface with dark/light mode

## Team - Ami Tomake Valobasi

| Name | Role |
|------|------|
| Souvik Dey (team lead) -- OpenCV engine , Flask backend , database, JavaScript , deployment, project management, representative,organisation and manegment, idea explorer , promting ai. Presented the introduction and problem statement. |

| Nilanjana Acharyya -- Frontend (HTML,CSS), testing, main GitHub repo setup and collaborate teammates, main theme idea, pitch, helped with deployment, prompting ai, presentation .Presented medicine information, safety warnings and reminders. |

| Sucheta Das -- GitHub management , frontend help and  frontend testing,frontend idea ,    presentation slides and submission , worked as collaborator, pitch . Presented pack verification and how it works. |

| Subhayu Kar -- Worked as collaborator , email management , testing . Presentation: usefulness and future scope. |

## Disclaimer & license
For education and demonstration only. Not a substitute for professional medical advice. Released under the MIT License (see the `LICENSE` file).
# InspectIQ: Complete UI Spec for Stitch

Paste this whole file into Stitch and ask it to generate ALL screens in one go, keeping one consistent design system.

---

## 1. Product in one line
InspectIQ is a phone-first web app that helps small factories inspect products with AI, shows exactly where the defect is, and issues a QR-verifiable "Quality Passport" that buyers can trust.

Team: Nexus Impact | Tech4Bharat HackCulture | Problem Statement 4.2

---

## 2. Design system (apply to every screen)

**Look and feel:** clean, professional, industrial-tech. Bold, confident, high contrast. Mobile first (390 px wide), fully responsive up to desktop.

**Colors**
- Navy (primary dark): #0F1B33
- Teal (primary accent): #0E8F9C
- Light teal tint: #E3F3F5
- Page background: #FFFFFF, card background: #F3F6F9
- Text: #22304A, muted text: #6B7585, borders: #DDE3EA
- Success (PASS / VERIFIED): #1E9E5A
- Danger (FAIL / TAMPERED): #D64545
- Warning (retake / check): #E8A317

**Typography**
- Font: Inter (or Poppins). Headings ExtraBold, labels and buttons Bold, body SemiBold.
- Sizes: H1 32, H2 24, H3 18, body 15, caption 12.

**Components**
- Cards: 16 px radius, 1 px border, light shadow.
- Buttons: height 56 px, 14 px radius, bold text. Primary = teal filled. Secondary = navy outline. Danger = red filled.
- Status chips: pill shape with a dot icon (green, red, amber).
- Large tap targets everywhere (operators wear gloves and use phones on the shop floor).
- Icons: simple line icons (camera, mic, check, cross, shield, QR, chart, box).

**Navigation**
- Bottom tab bar on mobile: Home, Inspect, Batches, Passport.
- Top bar on desktop with the same four links plus "Verify".
- Language switch (English, Hindi, Marathi) available on Live Inspection, Result and Settings.

**3D areas:** wherever the spec says "3D Canvas", draw a large rounded rectangle with a faint grid and the label "3D Canvas". A developer will place a Three.js scene there.

---

## 3. Screens (generate all 12)

### Screen 1: Home (landing)
- Sticky top bar: logo "InspectIQ", links (How it works, Demo, Verify), teal "Start Inspection" button.
- Hero: headline "Detect defects. Prove quality." Subline: "Phone-based AI inspection with QR-verifiable quality records for small factories." Buttons: "Start Inspection" (filled), "Verify a Passport" (outlined). Right side: large "3D Canvas" (rotating voltmeter on a stand with red defect hotspots).
- Stats strip, three big numbers: "10-15%" defects missed by eye; "Rs 8-15 lakh" industrial machine vision; "about Rs 1,500" InspectIQ setup.
- How it works: four cards with icons: Capture, Detect, Explain, Certify, one short line each.
- Why different: three cards: Quality Passport, Voice mode, Assembly check.
- Footer: "Team Nexus Impact | Tech4Bharat HackCulture | PS 4.2".

### Screen 2: Dashboard
- Greeting "Good morning, Operator" and today's date.
- Four stat cards: Units checked (120), Passed (113), Defects (7), Defect rate (5.8%).
- Small line chart: defect rate over the last 7 days.
- Large primary button "Start Inspection".
- "Recent batches" list: batch ID, unit type, units, defect rate, status chip.

### Screen 3: Setup Unit Type
- Title "Set up a new product".
- Field: Product name (example "Voltmeter V-100").
- Upload area: "Add 20-50 photos of GOOD units" with a progress counter (example 24 / 50) and a thumbnail grid.
- Component checklist builder: add rows like Screw (4), Needle (1), Knob (1), Dial (1). Each row has a name, a count and a remove icon.
- Buttons: "Train model" (primary) and "Save draft" (secondary).
- Training status card: progress bar and the text "Learning what a good unit looks like".

### Screen 4: Live Inspection
- Top: product name and batch ID, language switch.
- Large camera view with a centered frame guide (corner brackets).
- Three live status chips under the camera: Sharpness, Lighting, Centering (green or red each).
- Amber banner when the image is bad: "Image too blurry. Please retake."
- Bottom controls: big round Capture button in the center, mic button (voice) on the right, flash/light toggle on the left.
- Small counter: "Unit 18 of this batch".

### Screen 5: Result: PASS
- Big green banner: "PASS".
- Clean photo of the unit.
- Assembly checklist, all green ticks (Screw x4, Needle, Knob, Dial).
- Confidence meter (example 98%).
- Buttons: "Confirm" (primary), "Override" (secondary), mic button for voice confirm.
- "Next unit" button.

### Screen 6: Result: FAIL (with heatmap)
- Big red banner: "FAIL".
- Photo with a red heatmap overlay on the defect and a bounding box.
- Plain-language reason card: "Missing screw, lower-left corner."
- Assembly checklist with one red cross (Screw 3 of 4).
- Side or below: a "3D Canvas" showing the unit with the problem spot highlighted in red.
- Buttons: "Confirm defect" (danger), "Override as good" (secondary), mic button.
- Language switch: English, Hindi, Marathi.

### Screen 7: Batches
- Search bar and filter chips (All, Open, Closed, Has defects).
- List of batch cards: batch ID, product, date, units, defect rate, status chip (Open, Closed, Passport issued).

### Screen 8: Batch Summary
- Header: batch ID, product, date.
- Stat cards: Units, Defects, Defect rate.
- Bar chart: defects by type (Missing screw, Bent needle, Scratch).
- Defect photo gallery (6 thumbnails).
- Primary button: "Generate Quality Passport".

### Screen 9: Quality Passport
- Formal report card with a teal header "QUALITY PASSPORT".
- Fields: Batch ID (A-014), Product, Date, Units inspected (120), Defects (7, 5.8%), Operator.
- Sample defect photos row.
- "Signed" badge with a shield icon.
- Large QR code with the caption "Scan to verify".
- "3D Canvas" strip showing linked hash-chain blocks.
- Buttons: "Download PDF", "Share link".

### Screen 10: Public Verify: VERIFIED (opened by scanning the QR, no login)
- Big green shield with "VERIFIED".
- Batch details (ID, product, units, defect rate, date).
- Hash chain shown as linked blocks, all green (Record 1, Record 2, Record 3, Batch seal).
- Sample defect photos.
- Small text: "Records are signed and cannot be edited without detection."

### Screen 11: Public Verify: TAMPERED
- Same layout as Screen 10, but the header is red with "TAMPERED".
- One block in the chain is red and the link after it is broken.
- Message: "A record in this batch was changed after signing. Do not trust this report."

### Screen 12: Settings
- Language selector (English, Hindi, Marathi).
- Voice mode toggle.
- Operator name field.
- Factory name field.
- Camera selection (phone camera or webcam).
- "About InspectIQ" card with the team name Nexus Impact.

---

## 4. Copy and sample data (use these so screens look real)
- Product: Voltmeter V-100
- Batch IDs: A-012, A-013, A-014
- Batch A-014: 120 units, 7 defects, 5.8% defect rate
- Defect types: Missing screw, Bent needle, Scratch
- Operator: Ravi K.
- Factory: Sri Lakshmi Instruments

## 5. Interaction notes
- Capture button gives a short flash and goes to Result.
- Result screen auto-shows PASS or FAIL banner with a small slide-in animation.
- Verify page loads straight from a QR link with no sign-in.
- Everything must be readable and usable with one thumb on a phone.

## 6. Do not
- No clutter, no tiny text, no more than two buttons competing on one screen.
- No stock photos of people. Use product and instrument imagery only.

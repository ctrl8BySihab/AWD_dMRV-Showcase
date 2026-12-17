# AWD dMRV: Krishi Bondhu & Krishi Setu

**Two Android apps that help Bangladeshi rice farmers earn carbon credits for saving water, and give field officers the evidence to prove it.**

> This repository is a showcase only. The source code is private.

---

## The problem

Flooded rice paddies release methane, a powerful greenhouse gas. **Alternate Wetting and Drying (AWD)** is a simple fix: instead of keeping the field flooded all season, the farmer lets the water drop below the soil surface before flooding it again. It saves irrigation water and cuts methane sharply.

Those savings can be sold as carbon credits, but only if a verifier trusts the evidence. Every water level, drainage and field activity has to be recorded with a photo, a location and a trustworthy time, and checked. Paper logbooks can't do that at scale.

## The solution

| | **Krishi Bondhu** (কৃষি বন্ধু, "farmer's friend") | **Krishi Setu** (কৃষি সেতু, "farm bridge") |
| --- | --- | --- |
| **Who** | Farmers | Field officers, supervisors and technicians |
| **What** | Log water levels and field work, get advice, see earnings | Enrol farmers, map fields, take gas and yield samples, verify records |

Both apps are in **Bangla first**, built for low-cost Android phones, and **work fully offline** in the field. Everything is saved on the phone and sent when a signal returns.

## How it works

1. **The farmer logs a reading.** A photo of the field's water pipe, with the location and time stamped automatically.
2. **The app guides the season.** It tracks each drying cycle and tells the farmer when to re-flood.
3. **Checks run automatically.** Each record is checked for photo quality, location, timing and consistency.
4. **The officer decides.** Anything unclear goes to the officer's queue to approve, hold or reject.
5. **The farmer sees the result.** Verified records turn into credits and payments in the farmer's wallet.

---

## Krishi Bondhu: the farmer app

<table>
  <tr>
    <td align="center" width="33%"><img src="screenshots/bondhu/s3_home_plots.png" width="220" alt="Home screen with plot cards and irrigation advice"><br><b>Home</b><br>Every plot's water state at a glance, with traffic-light advice and re-flood reminders</td>
    <td align="center" width="33%"><img src="screenshots/bondhu/s5_log_water_plot.png" width="220" alt="Logging a water level"><br><b>Log water level</b><br>Set the level on the pipe and take a photo. No photo, no save</td>
    <td align="center" width="33%"><img src="screenshots/bondhu/s4_plot_detail.png" width="220" alt="Plot detail with water gauge and drying progress"><br><b>Plot detail</b><br>Current level, days of drying so far, and when to re-flood</td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/bondhu/s6_log_event.png" width="220" alt="Logging field work"><br><b>Field work</b><br>Fertiliser, compost, straw, transplanting, harvest and end-of-season drainage</td>
    <td align="center"><img src="screenshots/bondhu/s7_earnings_mixed.png" width="220" alt="Earnings wallet"><br><b>Earnings</b><br>Credits per season, from verified to issued to paid, in taka</td>
    <td align="center"><img src="screenshots/bondhu/s2_consent.png" width="220" alt="Consent screen"><br><b>Consent</b><br>Clear, separate choices for farm data, photos and location, which the farmer can change at any time</td>
  </tr>
</table>

## Krishi Setu: the field-officer app

<table>
  <tr>
    <td align="center" width="33%"><img src="screenshots/setu/o11_verify.png" width="220" alt="Verification queue"><br><b>Verification queue</b><br>Farmer records that need a human decision, with the reason for each</td>
    <td align="center" width="33%"><img src="screenshots/setu/o4_new.png" width="220" alt="Farmer enrolment"><br><b>Enrolment</b><br>Register a farmer step by step, including consent and water history</td>
    <td align="center" width="33%"><img src="screenshots/setu/o8_install_blocked.png" width="220" alt="Chamber installation checklist"><br><b>Equipment setup</b><br>The app checks every rule before gas sampling can start</td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/setu/o9_timer.png" width="220" alt="Gas sampling timer"><br><b>Gas sampling</b><br>A timer with alarms tells the officer exactly when to draw each sample</td>
    <td align="center"><img src="screenshots/setu/o10_custody.png" width="220" alt="Sample custody"><br><b>Sample custody</b><br>Every vial is tracked from the field to the lab, with warnings before samples expire</td>
    <td align="center"></td>
  </tr>
</table>

Officers also map field boundaries, classify soil, pair project and reference fields, record yields and rainfall, read pump meters, and watch the health of field sensors on a cluster map.

---

## Why the evidence holds up

- **Can't be faked from the gallery.** Photos come only from the in-app camera, stamped with satellite time and location.
- **Can't be quietly changed.** Records are never edited or deleted; a correction is saved as a new version next to the original.
- **Checked twice.** Automatic checks first, then a trained officer for anything doubtful, with every decision on record.
- **Works where farmers are.** No signal needed in the field; nothing is lost while offline.
- **Respects the farmer.** Consent comes first, and only the last four digits of a national ID are kept.

## Status

Both apps are complete as a working prototype and have been tested together end to end. Field trials on real handsets are next.

---

© 2026 ctrl8BySihab. All rights reserved. The screenshots and text in this repository may not be copied or reused without permission.

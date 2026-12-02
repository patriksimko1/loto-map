# LOTO MAP v0.4 – review

Test-only. No production layouts or real employee data in public repository.

Implemented: dashboard, four main navigation destinations, nine manually selectable areas, map zoom and scrolling, JPEG snapshot with fresh database query, browser print-to-PDF, required record fields and recorder display. Area stored as prefix in location for backward compatibility.

Static checks:
- PASS: Dashboard
- PASS: 9 oblastí
- PASS: Export fresh query
- PASS: JPG
- PASS: PDF print
- PASS: Offline guard

Not yet verified in browser or with multiple authenticated users. Remaining: private layout polygon editor, PDF input, separate owner/key fields, owner directory access, export layout validation, PWA update, browser and RLS integration tests. Do not merge before review. No production release.

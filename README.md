# BT · Plate washing, DLF Cyber City Building 14, Gurgaon

Static client dashboard by InfinityBox (no build step). Private: client data, to be hosted behind the client login before any link goes to BT.

- `index.html` the page: Service record and Escalations tabs, month toggle (Nov 2026, Dec 2026)
- `data/daily.json` one row per day: plates delivered, collected, stock at site (red 4CP, yellow 6CP, white 6CP, glasses, spoons), whether a stock report was posted, photo counts
- `data/photos.json` every photo: date, time, kind (dc = InfinityBox delivery challan, gp = BT gate pass, checkin, other), caption, src
- `data/escalations.json` escalations raised by BT, with response and status
- `data/meta.json` last updated time and item labels
- `photos/` challans, gate passes and check-in photos (max 1400 px)

Sources: Satish's nightly "Closing stock at BT" report and the challans and gate passes posted in the "Project Infinity Box <> BT" WhatsApp group. Reviewed by Keshav and Harsh (Dec 2026).

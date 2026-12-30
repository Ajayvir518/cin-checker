ClearCheck — Indian CIN & LLPIN Bulk Format Checker

A fast, client-side bulk format validator for Indian Corporate Identity Numbers (CIN) and LLP Identification Numbers (LLPIN) built for Chartered Accountants, corporate lawyers, and compliance teams.
Live Demo: https://ajayvir518.github.io/cin-checker/
Disclaimer: This tool validates official MCA identifier syntax, structural rules, and configured RoC/company-class lookup tables. It runs 100% in your browser without sending data to any server and does not verify live entity existence on the MCA portal.

Key Features

• Bulk Multi-Line Validation: Paste dozens or hundreds of CINs and LLPINs at once (one per line); blank lines are ignored while preserving original line numbers.
• Complete 21-Character CIN Decoding:
	• Position 1: Listing status (L Listed / U Unlisted)
	• Positions 2–6: 5-digit NIC industry code (preserved verbatim without legacy-edition guessing)
	• Positions 7–8: All 36 Indian States/UTs, historical aliases (OD/OR, TS/TG, UR/UT, DD, DH), named RoC offices (PN Pune, TZ Coimbatore), and the 16 February 2026 split-office RoC codes (DC Delhi-II, MR Mumbai-II, ME Nagpur, UW Noida, WR Kolkata-II)
	• Positions 9–12: Year of incorporation (1850 to current year)
	• Positions 13–15: All 12 MCA company classes (PTC, PLC, OPC, NPL, GOI, SGC, FTC, FLC, GAP, GAT, ULL, ULT)
	• Positions 16–21: 6-digit RoC registration number (rejecting 000000)
• Actionable "Did You Mean?" Hints & Mistake Detection:
	• Catches common non-CIN state/class mistakes (CG → CT, UK → UT/UR, LA → LH, PVT → PTC) with plain-English suggestions.
	• Detects when a user accidentally pastes a PAN, GSTIN, 8-digit DIN, or multiple IDs on a single line, and reports all simultaneous segment errors on a 21-character CIN at once.
• LLPIN Normalization & Handling: Validates AAA-1234 format (rejecting 0000), automatically normalizes missing hyphens, spaces, or Unicode dashes (AAA1234 → AAA-1234), and clearly marks non-encoded fields (Listing status, State, Year, Company type) as Not applicable / not encoded in LLPIN.
• Three-Tier Status System (Valid, Check, Invalid): Flags plausible-but-unusual compliance combinations under Check—such as L paired with PTC/OPC, pre-2013 OPC incorporation years, 2026 RoC codes paired with pre-2026 years, and repeat duplicate rows (Duplicate of Line X).
• Power-User Workflow: Interactive summary filter cards, Show only problems toggle, Ctrl/⌘ + Enter shortcut, one-click Copy Valid IDs, formula-safe Export CSV, and responsive mobile card layout.

AI Steering Decisions & Edge Cases Caught During Testing

This project was built iteratively using AI (Claude for MCA rule verification and edge-case design, followed by ChatGPT for single-file implementation and refinement). Full unedited conversation transcripts are available in ./ai-chats/.
1. First-Occurrence Duplicate Preservation: Initial generated logic downgraded every occurrence of a repeated identifier to Check (Duplicate). Steered the parser to preserve the first occurrence's Valid status and only flag subsequent repeats with a back-reference (Duplicate of Line X).
2. Ladakh State Code Disambiguation (LA vs. LH): Added explicit guidance when users enter LA (Ladakh's GST/ISO code) instead of MCA's CIN code LH, matching the CG → CT and UK → UT/UR hints.
3. Multi-ID Display Preservation: Prevented space-stripping normalization from concatenating two space-separated IDs into a single unreadable string on Unclassified error cards.
4. Empty-Input & Long-List UX: Added an explicit inline alert for empty submissions, clickable status summary cards, Copy Valid IDs, and a floating Back to top button for 250+ line batches.

Tech Stack

• HTML5, CSS3, Vanilla JavaScript (ES6+) — Zero external dependencies, zero build step, 100% client-side execution.
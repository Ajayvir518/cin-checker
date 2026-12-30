# 01 Claude Rules and Planning

**Created:** 12/30/2026 18:50:28  
**Updated:** 12/30/2026 19:14:07  
**Exported:** 12/30/2026 19:22:26  
**Link:** [https://claude.ai/chat/6dba3704-d2e4-3a84-aaa7-72fcdb2e9e9a](https://claude.ai/chat/6dba3704-d2e4-3a84-aaa7-72fcdb2e9e9a)  

## User:

> 12/30/2026 18:50:28

I want to build a clean, responsive single-page web app (just one self-contained `index.html` with html, css, and js so it deploys easily on github) for checking indian CINs and LLPINs in bulk. Imagine CAs, lawyers, and founders pasting a list—one per line—and immediately seeing what each one means.
Before writing any code first lock down the exact MCA rules and lookup tables so there are zero silly bugs:

1. For a 21-character CIN: break down every character position, and give me the full lookup tables for all states and UTs RoC codes (make sure historical/alternate codes like OR/OD, TG/TS, UR/UK, and CT/CG are covered) and all 3-letter company class codes (PTC, PLC, OPC, GOI, SGC, NPL, ULT, FTC, FLC, GAP, GAT, etc.).
2. For an LLPIN (like `AAA-1234`): confirm its exact pattern and how we should display fields like listing status, state, year of incorporation, and company type since an LLPIN doesn't encode those.
3. Messy input edge cases: how we should handle blank lines, accidental spaces, lowercase letters, an LLPIN typed without a hyphen (`AAA1234`), wrong lengths, impossible incorporation years, or invalid state/company codes—and make sure our error messages explain specifically what is wrong rather than just saying "Invalid".

Walk through these rules first so we're on the same page, and hold off on generating the code until I give the go-ahead.

## Assistant:

> 12/30/2026 18:51:28

> Planning how to check the CIN and LLPIN rules.
>
> - Planning how to check the CIN and LLPIN rules.
> - **Done**

I'll check the code tables against current sources first, because MCA has reorganised its Registrars recently and a few codes are easy to get wrong from memory.

> Designing the validation rules for the error table.
>
> - Updated memory
> - CIN 21 digit structure RoC state codes PN TZ UR CT OR company class codes list
> - CIN company classification codes FLC FTC GAP GAT ULL ULT NPL meaning
> - MCA new Registrar of Companies jurisdictions 2026 notification CIN change
> - LLPIN format AAA-1234 LLP identification number structure
> - Checking which new registration codes apply.
> - Read a page
> - CIN new RoC code DC UW MR ME WR 2026 company incorporated example U62099DC2026PTC
> - Designing the validation rules for the error table.
> - **Done**

Here are the rules to agree before any code. **I found no official MCA master list for either set of codes.** These tables come from recent secondary sources, so the app should say it checks format only, not whether an entity exists.

## 1. CIN: 21 characters

Sample (made up): `U72900PB2019PTC012345`

| Position | Field | Rule | Sample |
|---|---|---|---|
| 1 | Listing status | `L` listed, `U` unlisted | U |
| 2–6 | NIC industry code | 5 digits, shown as is | 72900 |
| 7–8 | State / RoC code | from the table below | PB |
| 9–12 | Incorporation year | 1850 to the current year | 2019 |
| 13–15 | Company class | from the table below | PTC |
| 16–21 | Registration number | 6 digits, not `000000` | 012345 |

I wouldn't translate the NIC code, because older CINs use older NIC editions.

### State and RoC codes

| Code | State / UT | Code | State / UT |
|---|---|---|---|
| AN | Andaman & Nicobar | LD | Lakshadweep |
| AP | Andhra Pradesh | MP | Madhya Pradesh |
| AR | Arunachal Pradesh | MH, PN, MR, ME | Maharashtra |
| AS | Assam | MN | Manipur |
| BR | Bihar | ML | Meghalaya |
| CH | Chandigarh | MZ | Mizoram |
| CT | Chhattisgarh | NL | Nagaland |
| DN | Dadra & Nagar Haveli | OR, OD | Odisha |
| DD | Daman & Diu | PY | Puducherry |
| DL, DC | Delhi | PB | Punjab |
| GA | Goa | RJ | Rajasthan |
| GJ | Gujarat | SK | Sikkim |
| HR | Haryana | TN, TZ | Tamil Nadu |
| HP | Himachal Pradesh | TG, TS | Telangana |
| JK | Jammu & Kashmir | TR | Tripura |
| JH | Jharkhand | UP, UW | Uttar Pradesh |
| KA | Karnataka | UR, UT | Uttarakhand |
| KL | Kerala | WB, WR | West Bengal |
| LH | Ladakh | | |

- **Newer codes:** since 16 February 2026, new CINs can carry DC (Delhi-II), MR (Mumbai-II), ME (Nagpur), UW (Noida) and WR (Kolkata-II). A checker without them would wrongly reject new companies.
- **Named RoC offices:** `PN` is Pune and `TZ` is Coimbatore.
- **Uttarakhand:** the alternate code is `UT`, with `UR` on older CINs, not `UK`.
- **Chhattisgarh:** the code is `CT`. I'd reject `CG` and `UK` with "did you mean CT / UR or UT?".

### Company class codes

| Code | Meaning |
|---|---|
| PTC | Private limited |
| PLC | Public limited |
| OPC | One Person Company |
| NPL | Section 8 (not-for-profit) |
| GOI | Central Government company |
| SGC | State Government company |
| FTC | Private subsidiary of a foreign company |
| FLC | Public company (see note) |
| GAP | General association, public (limited by guarantee) |
| GAT | General association, private (limited by guarantee) |
| ULL | Public, unlimited liability |
| ULT | Private, unlimited liability |

Sources disagree on `FLC`: some say Financial Lease Company (public), others a public subsidiary of a foreign company. I'd show "Public company (FLC; meaning varies by source)".

## 2. LLPIN

The pattern is `^[A-Z]{3}-[0-9]{4}$`, for example `AAB-1234`, and I'd reject `0000`. It carries no coded information, so display:

| Field | Shown as |
|---|---|
| Entity type | Limited Liability Partnership |
| Listing status | Not applicable |
| State | Not encoded in LLPIN |
| Year of incorporation | Not encoded in LLPIN |

## 3. Messy input

Each line gets **Valid**, **Check** (plausible but unusual) or **Invalid**.

**Cleaned automatically, with a note**
- Blank lines are skipped, but original line numbers are kept.
- Lowercase is uppercased.
- Stray spaces, invisible characters, quotes and trailing commas are removed.
- `AAA1234`, `AAA 1234` or a long dash becomes `AAA-1234`.

**Invalid, with the exact reason**

| Problem | Message |
|---|---|
| Wrong length | "20 characters; a CIN needs 21" |
| First letter | "Position 1 is 'X'; expected L or U" |
| State | "'CG' (positions 7–8) is not a known code. Did you mean CT?" |
| Year | "Year 2091 is in the future" |
| Class | "'PVT' (positions 13–15) is not a known class. Did you mean PTC?" |
| O typed for 0 | "Position 18 is the letter O; expected a digit" |
| Two IDs on a line | "Put one identifier per line" |
| Another ID type | "This looks like a PAN / GSTIN / DIN, not a CIN or LLPIN" |

A 21-character CIN lists **all** its errors at once. We never guess a correction for O/0 or I/1.

**Check, not Invalid**
- A 2026 RoC code with an earlier year (an older company may have moved office)
- `OPC` with a year before 2013 (it may have converted)
- `L` with `PTC` or `OPC`
- Duplicate lines

## Decisions for you

1. Should `CG` and `UK` be rejected with a hint, as I suggest, or accepted with a warning?
2. Do you want CSV export and a "show only problems" filter? I'd include both.

If you're happy with these defaults, just say "go".

Sources:
- [FalconEbiz: CIN format and state codes (updated November 2026)](https://www.falconebiz.com/blogs/cin-number-meaning-format-and-state-codes-explained.html)
- [InstaFinancials: CIN structure](https://blog.instafinancials.com/2018/07/06/all-about-cin-and-its-structure/)
- [IncorpX: LLPIN format](https://www.incorpx.io/blog/llpin-llp-identification-number)

---

**Sources:**

- [GitHub - sahil2448/cin-llpin-checker · GitHub](https://github.com/sahil2448/cin-llpin-checker)
- [GitHub - yogesh-chandel/FileSure · GitHub](https://github.com/yogesh-chandel/FileSure)
- [GitHub - Sandeep17022005/CIN-checker · GitHub](https://github.com/Sandeep17022005/CIN-checker)
- [GitHub - altamashfrgn472/cin-llpin-checker: Paste a list of CINs and LLPINs and get each one checked and decoded: listing status, state, year, company type, with the exact failing field named. · GitHub](https://github.com/altamashfrgn472/cin-llpin-checker)
- [GitHub - chanchalvyass/cin-llpin-checker · GitHub](https://github.com/chanchalvyass/cin-llpin-checker)
- [GitHub - anandkr30-glitch/cin-llpin-checker: Client-side Indian CIN & LLPIN format checker and decoder built for CAs, lawyers, and business owners. Paste bulk identifiers to validate syntax, decode state/RoC, year, listing status, and company type with exact error pinpointing. · GitHub](https://github.com/anandkr30-glitch/cin-llpin-checker)
- [GitHub - naveen27022005/cin-check · GitHub](https://github.com/naveen27022005/cin-check)
- [Corporate Identification Number](https://en.wikipedia.org/wiki/Corporate_Identification_Number)
- [GitHub - shubh-2601s/cin_checker · GitHub](https://github.com/shubh-2601s/cin_checker)
- [CIN Number: Meaning, Format and State Codes Explained](https://www.falconebiz.com/blogs/cin-number-meaning-format-and-state-codes-explained.html)
- [Rs. 2 lakh – Rs. 2 crore](https://www.bajajfinserv.in/what-is-cin)
- [cin number meaning](https://www.indiafilings.com/learn/cin-number-meaning)
- [टाटा कॅपिटल ॲपसह लोनकरिता अप्लाय करा आणि तुमचे अकाउंट मॅनेज करा.आत्ताच डाउनलोड करा](https://www.tatacapital.com/marathi/blog/?p=47605)
- [what is cin number know its full form meaning usage and decoding](https://www.muthootfinance.com/blog/what-is-cin-number-know-its-full-form-meaning-usage-and-decoding)
- [Get the Tata Capital App to apply for Loans & manage your account. Download Now](https://www.tatacapital.com/blog/?p=47605)
- [లోన్ల కోసం అప్లై చేసేందుకు మరియు మీ అకౌంటును నిర్వహించేందుకు టాటా క్యాపిటల్ యాప్ పొందండి.డౌన్‌లోడ్ చేయండి](https://www.tatacapital.com/telugu/blog/?p=47605)
- [टाटा कॅपिटल ॲपसह लोनकरिता अप्लाय करा आणि तुमचे अकाउंट मॅनेज करा.आत्ताच डाउनलोड करा](https://www.tatacapital.com/marathi/blog/loan-for-business/what-is-cin-number/)
- [Get the Tata Capital App to apply for Loans & manage your account. Download Now](https://www.tatacapital.com/blog/loan-for-business/what-is-cin-number/)
- [टाटा कॅपिटल ॲपसह लोनकरिता अप्लाय करा आणि तुमचे अकाउंट मॅनेज करा.आत्ताच डाउनलोड करा](https://www.tatacapital.com/marathi/blog/loan-for-business/what-is-cin-number/?paged=3)
- [લોન માટે અરજી કરવા અને તમારા એકાઉન્ટને મેનેજ કરવા માટે ટાટા કેપિટલ એપ.હમણાં જ ડાઉનલોડ કરો](https://www.tatacapital.com/gujarati/blog/loan-for-business/what-is-cin-number/)
- [Classification of Activity/Occupation |](https://rbi.org.in/Scripts/PublicationsView.aspx?id=4313)
- [Classifying%20Non Financial%20Private%20Corporate%20%28NFPC%29Sector%20%E2%80%93%20Issues%20and%20Efforts%2012.03.2021](https://mospi.gov.in/sites/default/files/publication_reports/Classifying%20Non-Financial%20Private%20Corporate%20%28NFPC%29Sector%20%E2%80%93%20Issues%20and%20Efforts%2012.03.2021.pdf)
- [website.rbi.org.in](https://website.rbi.org.in/documents/87730/30842423/27930.pdf)
- [Corporate Identification Number (CIN)](https://urbanmoney.com/blog/cin-number-blart)
- [all about cin and its structure](https://blog.instafinancials.com/2018/07/06/all-about-cin-and-its-structure/)
- [iv. code lists part 2 of 3 4312](https://website.rbi.org.in/ur/web/rbi/-/publications/iv.-code-lists-part-2-of-3-4312)
- [iv. code lists part 2 of 3 4312](https://website.rbi.org.in/hi/web/rbi/-/publications/iv.-code-lists-part-2-of-3-4312)
- [MCA Notifies 10 Registrar of Companies Offices Effective From Jan 1, 2026](https://www.taxmann.com/post/blog/mca-notifies-10-registrar-of-companies-offices)
- [MCA Establishes New ROCs under Companies Act 2013](https://taxguru.in/company-law/mca-establishes-rocs-companies-act-2013.html)
- [CA Anupam Sharma on X: "*🏛️MCA Notifies Reorganization of Registrar of Companies (LLP) Jurisdictions Effective from 1st January 2026* _📅Notification No. S.O. 4849(E)](https://x.com/caanupam7/status/1984107367575732365?lang=en)
- [New ROC Jurisdictions 2026: Company and LLP Mapping Changes](https://protax.co.in/guide/new-roc-jurisdictions-2026-company-llp-mapping)
- [List of Registrar of Companies (RoC) in India](https://learn.cspratik.com/docs/other-resources/registrar-of-companies-roc-jurisdiction-list-india/)
- [New ROC Jurisdictions 2026: Company and LLP Mapping Changes](https://www.incorpx.io/guide/new-roc-jurisdictions-2026-company-llp-mapping)
- [ROC Annual Filing for Companies Moved To A New Registrar](https://www.incorpx.io/roc-annual-filing-for-companies-moved-to-a-new-registrar)
- [MCA Master Data — Check Company & LLP Details Free on MCA21 V3](https://www.complykart.com/blog/mca-master-data-check-company-llp-details-guide)
- [What Is an LLP Identification Number (LLPIN)?](https://razorpay.com/rize/blogs/what-is-llpin-meaning-importance)
- [What Is an LLP Identification Number (LLPIN)?](https://razorpay.com/rize/blogs/?p=1097)
- [What Is an LLP Identification Number (LLPIN)?](https://prod-rize-internal.razorpay.com/rize/blogs/what-is-llpin-meaning-importance)
- [Indian LLP Registry Guide](https://paperli.ai/what-is-llpin)
- [Last Updated:](https://www.incorpx.io/blog/llpin-llp-identification-number)
- [Limited Liability Partnership Identification Number](https://www.kanakkupillai.com/learn/llpin-full-form-and-how-to-find-it/)
- [Talk to a lawyer](https://restthecase.com/knowledge-bank/business-and-compliance/what-is-llpin)
- [razorpay.com](https://razorpay.com/rize/blogs/wp-json/wp/v2/posts/1097)
- [what is llpin](https://www.infyner.com/research/what-is-llpin)
- [company details via llpin](https://docs.bureau.id/reference/company_details_via_llpin)
- [MIL STD 1168](https://wikipedia.com/wiki/MIL-STD-1168)
- [usbiotechnologyregulation.mrp.usda.gov](https://usbiotechnologyregulation.mrp.usda.gov/print/pdf/node/1114)
- [www.mda.state.mn.us](https://www.mda.state.mn.us/sites/default/files/2019-02/PINfactsheet2019.pdf)
- [GitHub - Ashitpatel001/CIN-Checker · GitHub](https://github.com/Ashitpatel001/CIN-Checker)
- [GitHub - hasif0007/cin-llpin-checker · GitHub](https://github.com/hasif0007/cin-llpin-checker)
- [APPMESOFT PRIVATE LIMITED](https://www.indiafilings.com/search/appmesoft-private-limited-cin-U62099DC2026PTC470893)
- [Company Registration Number Format in India: CIN Guide](https://ventureasy.com/blog/company-registration-number-format-in-india-complete-guide)

## User:

> 12/30/2026 19:12:26

Okay, thanks for the rules especially catching the feb 2026 RoC codes (DC,MR,ME, UW, WR) and flagging things like L  + PTC or pre-2013 OPC under "Check".
To answer your two questions:

1. Definitely reject CG, UK, and PVT as Invalid with those helpful "Did you mean CT / UT / PTC?" hints—that's much cleaner for compliance checks than silently accepting wrong codes.
2. Yes, include both CSV export and a "Show only problems" (Invalid + Check) filter.

Also, let's make sure the first-time experience feels like a polished tool built for filesure.in, clean typography, crisp spacing, great mobile layout (stacked cards on small screens, clean table on desktop), a clear disclaimer that this validates MCA format rules, and two quick sample buttons ("Load Valid Samples" and "Load Tricky Edge Cases") so anyone testing the page can see it in action immediately.
Go ahead and generate the complete, self-contained index.html file

## Assistant:

> 12/30/2026 19:14:06

> Checking how the table lays out on narrow screens.
>
> - Checking how the table lays out on narrow screens.
> - **Done**

I'll build the file now, then test it in a real browser at desktop and phone widths before sending it.

> Copying the file to a writable location.
>
> - Added to memory
> - Added a task
> - Added a task
> - Created a file
> - Set up for this session
> - Copying the file to a writable location.
> - Ran a command
> - **Done**

Powered by Claude Exporter (https://www.ai-chat-exporter.net)

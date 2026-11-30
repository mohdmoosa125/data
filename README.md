# Indian Legislation and Law Books: good-quality PDFs

8,236 English-language PDFs of Indian law. Every file comes from an official source: a Government of India, State or UT website, a legislature, Parliament, the National Judicial Academy, or IGNOU.

| Folder | PDFs |
|---|---|
| 1 Constitution of India (text, Preamble, amendment Acts, Constitution Orders) | 108 |
| 2 Central Acts | 1,793 |
| 3 Central Ordinances | 34 |
| 4 Central Regulations | 15 |
| 5 State Acts (one subfolder per State/UT) | 4,867 |
| 6 State Ordinances | 334 |
| 7 State Regulations (Andaman & Nicobar, Lakshadweep, Dadra & Nagar Haveli and Daman & Diu) | 64 |
| 8 Repeal Lists | 17 |
| 9 Law Books and Manuals (Parliament Library books, Constituent Assembly Debates, Manual of Election Law, Legal Glossary, Standard Forms of Legal Documents, NJA books and journal) | 337 |
| 11 Law Course Material (IGNOU School of Law course units) | 667 |

**States and UTs covered:** Andhra Pradesh, Arunachal Pradesh, Bihar, Himachal Pradesh, Jammu and Kashmir, Karnataka, Kerala, Madhya Pradesh, Manipur, Meghalaya, Mizoram, Nagaland, Odisha, Puducherry, Rajasthan, Sikkim, Tamil Nadu, Telangana, Tripura and Uttar Pradesh, plus the Union Territory regulations listed above.

## INDEX.csv

There is one row per PDF. Columns: field, state, title, year, status, page count, official source URL, quality notes, file path and SHA-256.

## What "good quality" means here

Each PDF was checked automatically:
- It downloaded completely and its checksum was recorded.
- It opens as a valid PDF.
- Its extracted text reads as English.
- It is not a byte-identical duplicate of another file.

Excluded: about 3,000 scanned images without a text layer (these need OCR), about 450 files with regional-language or garbled text, and exact duplicates.

Files are exactly as published by the source. Nothing has been edited.

## Not in this repository

- **22 PDFs over GitHub's 100 MB limit (4.5 GB), mostly large Parliament Library books.** They are still listed in INDEX.csv and in `.gitignore`.
- **India Code, West Bengal, Chhattisgarh, Punjab, Maharashtra and Uttarakhand.** These sites' robots.txt files were unreachable or disallowed access, so nothing was collected from them.
- **Law Commission of India reports.** They are hosted on a file server whose robots.txt is unreachable.
- **Court judgments.**

## Licences and status

- **Act status:** most rows say `unknown`, because the source sites do not publish whether an Act is in force or repealed.
- **Licences:** IGNOU course material is licensed by IGNOU as CC BY-NC-SA. Indian Acts are official legislation.

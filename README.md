# Indian Legislation: good-quality PDFs

6,260 English-language PDFs of Indian legislation, collected only from official Government of India and State Government websites (`*.gov.in` / `*.nic.in`).

| Folder | PDFs |
|---|---|
| 1 Constitution of India (text, Preamble, amendment Acts, Constitution Orders) | 108 |
| 2 Central Acts | 1,793 |
| 3 Central Ordinances | 34 |
| 4 Central Regulations | 15 |
| 5 State Acts (one subfolder per State/UT) | 4,046 |
| 6 State Ordinances | 215 |
| 7 State Regulations (Andaman and Nicobar Islands) | 32 |
| 8 Repeal Lists | 17 |

States covered so far: Uttar Pradesh, Karnataka, Madhya Pradesh, Bihar, Arunachal Pradesh, Tamil Nadu, Sikkim, Jammu and Kashmir, Odisha and Telangana.

## INDEX.csv

There is one row per PDF, with these columns: field, state, title, year, status, page count, official source URL, quality notes, file path and SHA-256.

## What "good quality" means here

Each PDF was checked automatically:
- It downloaded completely and its checksum was recorded.
- It opens as a valid PDF.
- Its extracted text reads as English (about 2,500 scanned images and roughly 450 files with regional-language or garbled text were excluded).
- It is not a byte-identical duplicate of another file.

Files are exactly as published by the source site. Nothing has been edited.

## Known limitations

- **Act status:** most rows say `unknown`, because the source sites do not publish whether an Act is in force or repealed.
- **Bilingual PDFs:** many state gazette PDFs contain English and Hindi side by side.
- **Odisha gazettes:** some files have stray bytes before the PDF header, and some are missing the last few bytes of the end-of-file marker. This is a server-side quirk. The files still open normally.
- **Not included:** India Code, whose robots.txt was not reachable. The corpus also leaves out court judgments, rules and notifications.

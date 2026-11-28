# OCR Document Automation

> **Academic project** · Bachelor's degree semester project · Source code not public

An automation tool that reads scanned documents such as forms and invoices, pulls out the important fields, and saves them as structured data. It replaces manual typing.

## Features

- **Image clean-up** before reading: greyscale, noise removal, deskewing and thresholding
- **Text recognition (OCR)** for English and Dari/Persian text
- **Field extraction**: finds values such as names, dates, ID or invoice numbers and amounts
- **Batch processing**: process a whole folder of scans in one run
- **Review screen** to check and correct extracted values
- **Export** to Excel / CSV or straight into a database

## Tech stack

| Layer | Tools |
|---|---|
| OCR | Tesseract OCR (pytesseract) |
| Image processing | OpenCV |
| Extraction | Python, regular expressions |
| Output | pandas, Excel / CSV |

---

Built by **Abdul Rahman Rahimi** as part of his bachelor's degree.

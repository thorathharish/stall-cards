# Stall cards

A phone web app for a stall. Scan a business card, check the details, save the person as a contact, send a thank you on WhatsApp, and download the whole list as an Excel sheet.

Everything runs on the phone. There is no server, no account and no sign in.

## What it does

1. **Scan.** Take a photo or pick one from the gallery. The card is read on the device with Tesseract, the free open source text reader that runs inside the browser.
2. **Check.** Nine fields are shown for correction: name, title, company, mobile, WhatsApp number, email, website, address, city. If the card has no person name, the company name is used.
3. **Save to contacts.** Writes a contact file (.vcf) that opens the phone's contact screen with the fields already filled in.
4. **WhatsApp.** Opens that number's chat with a thank you message already typed in the box. The message is editable first, and there is a copy button as a fallback.
5. **Excel.** One row per card, columns: Name, Title, Company, Mobile, WhatsApp, Email, Website, Address, City, Date scanned, Time scanned, Notes. Phone numbers carry the country code.
6. **Duplicates.** Scanning a number or email that is already saved warns first and offers a merge instead of a second row.

## Where the data lives

In this browser, on this phone. Cards and photos are kept in IndexedDB, so they survive closing and reopening the app. Nothing is uploaded anywhere. Clearing the site data in the browser deletes them. They do not appear on another phone.

On iPhone, add the page to the home screen so Safari keeps the data. Installed web apps are not subject to the seven day storage cleanup that applies to ordinary Safari tabs.

## Cost

Free. The text reader is Tesseract, which runs on the device and calls no paid service. Hosting is free.

## Reading a card

`src/extract/local.ts` does the reading. It is behind the `CardReader` interface in `src/extract/index.ts`, so a paid vision model can be swapped in later without touching the screens. `src/extract/vision.ts` is that adapter, unwired and unused.

The reader takes two passes. The first reads the card as one block of text. If it is not confident, it measures how far the card is tilted, levels it, and reads again, keeping whichever pass was more certain. If it is still unsure, the app says the card could not be read and offers a manual form rather than filling the fields with guesses.

## Build

```
npm install
npm run build
```

`dist/` holds the site. Open `dist/index.html` from a local web server (the camera and the contact file need https or localhost).

## Test

```
node test/e2e.mjs      # the eight acceptance checks, in a headless browser
node test/ocr.mjs <folder> <out.json>   # read every image in a folder and print the fields
```

PAPERLENS — AUTOMATIC SCIENTIFIC ARTICLE SUMMARIZATION

HOW TO RUN
1. Extract the ZIP folder.
2. Open index.html in Chrome, Edge, Firefox, or another modern browser.
3. Keep an internet connection available on first load because PDF.js is loaded from a CDN.
4. Select a text-based scientific PDF and click “Extract & summarize”.

WHAT WORKS IN THIS FRONT-END PROTOTYPE
- PDF upload and browser-side text extraction using PDF.js
- Text cleanup and sentence splitting
- TextRank-inspired extractive sentence ranking
- Summary display, copy, TXT download, and Print / Save PDF
- Recent history stored locally in the same browser using localStorage
- Responsive layout for laptop and mobile screens

IMPORTANT IMPLEMENTATION LIMITATIONS
The supplied report and seminar slides describe a proposed system, not a completed implementation. This website is an independently runnable front-end prototype. It does not include a Flask server, real user registration/login, SQLite/MySQL database, cloud storage, OCR for scanned PDFs, or pretrained BART/T5 abstractive inference. History is local to the browser and is not shared between devices or users. The extractive algorithm is TextRank-inspired and should not be described as a measured or validated production model.

PROJECT BASIS
Content and workflow follow the supplied “Automatic Scientific Article Summarization” report and Seminar II presentation: PDF upload, extraction, preprocessing, TextRank baseline, BART/T5 as proposed abstractive options, history/export, expected outputs, and future work.

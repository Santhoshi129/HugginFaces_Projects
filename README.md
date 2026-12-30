# Bank statement reader

Turns a bank statement into one clean table of transactions.

## What it does

1. Takes a PDF or Excel statement
2. Pulls out the text, with OCR for scanned pages
3. Uses a language model to find each transaction, with a rule-based parser as backup
4. Shows the date, description, amount, debit, credit, closing balance and category in a table

## How it's built

- **Interface:** Gradio
- **PDF and OCR:** pdfplumber, pdf2image, Tesseract
- **Language model:** Mistral 7B through Hugging Face
- **Tables:** pandas

The code is in the `ParseBank` folder. The Hugging Face token is read from the `HF_TOKEN` environment variable.

# DocMorph AI     

A full-stack web app that converts PDFs into editable Word documents. It uses OCR for scanned files and Google Gemini to clean up the extracted text before building the `.docx`. I built it to learn how a real document-processing pipeline works from upload to download.

<img width="1587" height="797" alt="DocMorph AI home screen" src="https://github.com/user-attachments/assets/20a70bbf-c44e-4b8b-be5a-2b9cf21acde0" />

<img width="1588" height="797" alt="Upload and conversion screen" src="https://github.com/user-attachments/assets/a470c6dd-7814-4536-a498-800f60c547fa" />

<img width="1585" height="787" alt="Download result screen" src="https://github.com/user-attachments/assets/4f71f922-a666-45de-bac7-4018c7ddd67a" />

## Features
- Drag and drop PDF upload with file size validation (up to 50 MB)
- Text extraction for normal PDFs and OCR for scanned ones
- Gemini corrects OCR mistakes like broken words, wrong characters, and missing punctuation
- Downloadable, editable `.docx` output
- Processing states and error messages for invalid uploads or failed conversions
- Temporary files are deleted after processing
- Responsive UI

## How It Works
1. The PDF is uploaded to the Express server with Multer
2. If it has real text, the text is extracted. If it's scanned, OCR runs instead
3. Gemini corrects the extracted text
4. The corrected text is turned into a Word document
5. The browser gets a download link

## Built With
- **Frontend:** React, Vite, Tailwind CSS, Axios, Lucide React
- **Backend:** Node.js, Express, Multer, OCR, Google Gemini API, DOCX generation

## What I Learned
- Handling file uploads with Multer and cleaning up temporary files
- Deciding between text extraction and OCR depending on the PDF
- Using an LLM to correct noisy text, and splitting long text into chunks for it
- Connecting a React frontend to an Express API
- Generating `.docx` files programmatically

## Run It
```bash
git clone https://github.com/Syeda-Fiza-Gilani/docmorph-ai.git
cd docmorph-ai
```

**Backend**
```bash
cd server
npm install
```
Create a `server/.env` file:
```env
PORT=5000
GEMINI_API_KEY=your_gemini_api_key
```
Then run `npm start`.

**Frontend** (in a second terminal)
```bash
cd client
npm install
npm run dev
```
Open `http://localhost:5173`.

## API
- `POST /api/upload`: accepts a PDF in the `pdf` form field and returns page count, whether OCR and AI were used, and a download URL
- `GET /api/download/:filename`: returns the generated Word file

## Limitations
- Complex layouts, tables, and images aren't reproduced perfectly
- OCR accuracy depends on the quality of the scan
- Needs a Gemini API key for the correction step
- Demo project, not deployed

## Next Up
- Better formatting preservation, including tables and images
- Page-by-page progress
- Rate limiting and deployment

Built by [Syeda Fiza Gilani](https://github.com/Syeda-Fiza-Gilani)

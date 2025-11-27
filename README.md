# Internship Certificate Parser

A web-based tool to extract structured data from internship certificates in PDF format using OCR and interactive cropping. This project leverages PDF.js for rendering, Tesseract.js for OCR, and XLSX.js for exporting extracted data to Excel, enabling enhanced document parsing and user-friendly data editing.

## Table of Contents

- [About The Project](#about-the-project)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

## About The Project

Internship Certificate Parser simplifies extracting key fields such as Name, Company, and Duration from internship certificates in PDF format. It supports multi-file uploads, displays PDF pages with zoomed canvas rendering, and allows users to select crop areas to improve OCR accuracy on specific parts of the document. Extracted data can be edited inline and exported as Excel sheets, making it practical for HR and internship coordinators.

## Features

- Upload multiple PDF internship certificates and navigate between them
- View rendered PDF pages with high-quality zoom scaling
- Interactive cropping tool to select regions for focused OCR extraction
- Automatic text extraction fallback to OCR when PDF text is not natively extractable
- Inline editable data table with extracted fields for fine-tuning
- Export all extracted data to Excel format for reporting and analysis

## Technologies Used

- [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
- [PDF.js](https://mozilla.github.io/pdf.js/) – PDF rendering in browser
- [Tesseract.js](https://tesseract.projectnaptha.com/) – OCR engine for text extraction
- [SheetJS (XLSX.js)](https://sheetjs.com/) – Excel export
- HTML5 and CSS3 for responsive user interface

## Getting Started

To get a local copy up and running:

1. Clone the repository:
git clone https://github.com/yourusername/internship-certificate-parser.git
2. Open the project folder and launch `index.html` in a modern web browser (Chrome, Firefox, Edge).

_No backend or server setup needed as it runs fully client-side._

## Usage

1. Click the file input to upload one or more PDF internship certificates.
2. Use the Previous/Next buttons to navigate documents.
3. View each certificate page on the canvas preview.
4. Click the "Crop for OCR" button, select the region containing desired text.
5. The cropped region is OCR processed and outputs extracted data.
6. Edit extracted fields directly in the table if needed.
7. Export all extracted records to an Excel file by clicking "Export to Excel".

## Roadmap

Potential future enhancements:

- Support multi-page PDFs per file for complete document parsing
- Improve accuracy with advanced OCR pre-processing filters
- Add cloud storage integration for uploaded documents
- Add more field extraction rules for additional data points
- Provide user authentication and role-based access control

## Contributing

Contributions are welcome! Please submit pull requests or open issues for bugs, feature requests, or improvements. Follow coding and documentation standards when contributing.

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.

## Contact

Nirubhama – nirubhamailamaran@gmail.com  


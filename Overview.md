PdfDocumentParser is intended to extract text/images from PDF documents which have a predefined graphic layout - such as invoices and the like. The main approach of parsing is based on finding certain text or image fragments in page and then extracting text from rectangle whose coordinates relate to them.

Within this scope PdfDocumentParser provides the following options:
* PDF elements processing (the main way to operate with text in PdfDocumentParser);
* OCR processing;
* Image processing;

PdfDocumentParser can process documents of different structures at the same time.

Every document type needs a template that contains information what text/image must be parsed and how. PdfDocumentParser provides GUI template editor where you can open a PDF file and create a parsing template for it.
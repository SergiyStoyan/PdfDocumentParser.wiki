Scanned documents are not the first subject for PdfDocumentParser but they are supported on a basic level. Usually such documents need to be preprocessed before feeding them to OCR engine. Such preprocessing includes auto-deskew, image rotation options.

Because of quality deviations in scanned documents the image comparison tolerance parameters may need to be tuned.

The image resolution in PdfDocumentParser must be set to not less than 300dpi, otherwise OCR will not work. On the other hand, increasing resolution increases processing time. Also, setting resolution in PdfDocumentParser higher than the resolution of original images will not make sense. Image resolution parameter is common for all templates and can be changed in the settings window.
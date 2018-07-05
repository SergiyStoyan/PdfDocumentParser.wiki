Field defines certain text that you want extract from document. Like with document recognition marks it can either be linked to an anchor or retain absolute position in page.

To create a field, select a new row in the fields table and select the area in page were text for this field must be extracted.

For conventional PDF documents you should never use OCR option but for scanned documents it is the only way to get text in digital form that can be recorded in a file or database, indexed, searched and so on.

Every field is looked for in every page. This means that if a field has no anchor, it will be extracted from every page and only the value from the last page of a document will be recorded which may be wrong. To detect the correct page a floating anchor is used. E.g. if you want to extract invoice number then create a floating anchor pointing to something like "Invoice #:" and then link the field to it. Now PdfDocumentParser will extract the field only when "Invoice #:" is found.

But when you definitely know that every document consists only of a single page and the field will always keep its location unchanged then there is no need to link it to a floating anchor.
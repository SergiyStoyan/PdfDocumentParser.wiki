Floating anchor is a fragment of either text or image that PdfDocumentParser will look in every page of a document. Then the found anchor is used to locate in the page Marks or/and Fields that are linked to it. While the only idea of floating anchors is detecting absolute coordinate points in page, it serves for the several tasks:

* finding marks/fields whose position in the page may vary e.g. for 'total amount' in the bottom of invoice table.
* recognizing marks/fields which may be met only in one page of a multipage document;
* detecting zero position in scanned documents because usually their margins vary;

To create a Floating anchor, select a new row in the floating anchors table and chose its type which can be one of the following:
* PDF text - which is text presented as PDF char boxes;
* OCR text - which is text recognized by OCR engine within the selected area;
* Image data - which is hash of the image bounded by the selection box;
Then select with mouse a rectangle in the document page. The text or image within the selection box will be that fragment that PdfDocumentParser will look for.

Upon creating a floating anchor you can create either document recognition marks or fields and link them to the anchor. Linking means that mark's or field's coordinates become relative to the floating anchor they are linked to. That's PdfDocumentParser first will look for the floating anchor and if it is found, it will locate the linked mark or field depending on it's location.
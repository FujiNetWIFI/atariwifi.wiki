# Introduction 
Several Atari printers are emulated to generate output available for download from the FujiNet's web server. So far these are:
* Atari 820
* Atari 822
* Atari 1020
* Atari 1027

There is also a file printer capability for capturing raw SIO buffers to a single binary file. This file printer can capture the entire buffer, trim the buffer after encountering an EOL (0x9B), or TRIM and convert EOL to \n.

Most of the printers are made to output PDF except the 1020 outputs SVG.

# PDF Development
The standard PDF document generation libraries are generally quite large and very flexible. For FujiNet a compact, custom, library was made to emulate the basic actions of the printers. For example, functions are implemented to output PDF code to start a new page, output a line of text, set the font, etc. The functions also keep track of file locations of all the PDF objects and builds a cross-reference table (xref) at the end of the PDF file. 

Several resources were used to figure out how to generate PDF files on FujiNet:
* [Make your own PDF file – Hello World](https://blog.idrsolutions.com/2013/01/understanding-the-pdf-file-format-overview/#helloworld)
* [PDF Reference, Third Edition - Adobe](https://www.adobe.com/content/dam/acom/en/devnet/pdf/pdfs/pdf_reference_archives/PDFReference.pdf) - PDF
* [TextToPDF Apache PDFBox CLI Utility] (https://pdfbox.apache.org/2.0/commandline.html#texttopdf) - Java program

MS Word and Scientific Workplace (LaTex PDF) were used to generate basic PDFs, which were examined and dissected to learn by example. 



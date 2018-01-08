## Document Template Errors

A common error is missing the bracket in this `«[#list child2.elements)! as l]»` when it should be this `«[#list (child2.elements)! as l]»`!


## Corrupted File Errors

If you get corrupted output with an error message saying something like `Location : Part: /word/footer1.xml, row :1, column:0`.  This due to corruption of the template file.  Best way to fix this is to save a RTF file.  Close and reopen and save as .docx file.
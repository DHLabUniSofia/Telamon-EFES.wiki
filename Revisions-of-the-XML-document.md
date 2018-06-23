## Revisions of the document 

It is important for the project and the publications to record the exact responsibilities for the encoding of each XML document. 
This is done in the `<revisionDesc>` section right before the closing tag of the `</teiHeader>`:    

`<revisionDesc>`
            
`<change when="" who="">text describing the work done on the file</change>       `

`</revisionDesc>`

The _@when_ attribute should be formatted **YYYY-MM-DD**, e.g. **2018-06-23**.
In the _@who_ attribute the names of the project member having worked on the file should be recorded in the following format: **"Dimitar-Iliev"**

_Example:_ 
`<revisionDesc>`
            
`<change when="2018-06-23" who="Dimitar-Iliev">Added Bulgarian translation</change>       `

`</revisionDesc>`

In this place in the document, the original publishers, editors and revisers of the monument are _not_ to be mentioned. They are mentioned as a part of the `<titleStmt> ` [here](https://github.com/polinayordanova/Telamon-EFES/wiki/Title-and-publication-of-the-XML-document#2-editors-of-the-document)
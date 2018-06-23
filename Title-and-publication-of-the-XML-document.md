For the respective section of the EpiDoc Guidelines see [here](http://www.stoa.org/epidoc/gl/latest/supp-publication.html) 

## 1. Title
The title of the inscription consists of a description of the document type taken from the Document type authority file and:
* a modern place name if the provenance of the inscription is from a small town or a village (i.e. this element should not be used in the case of places like Plovdiv and Stara Zagora);


* name(s) of attested ancient persons in the monument, especially if it is a honorific or funerary inscription, or, possibly, of the dedicator in the case of dedicatory inscriptions;

* name(s) of the deity/deities to which a monument is dedicated;

* name(s) of the attested ancient place in the case of boundary markers, founding inscriptions or other monument types directly concerning settlement history.

_Examples:_   

`<title xml:lang="bg">Граничен камък на Бендипара от Строево</title>`
`<title xml:lang="en">Boundary marker of Bendipara from Stroevo</title>   `

***

`<title xml:lang="bg">Надгробен надпис на Емилий и Сабина</title>`
 `<title xml:lang="en">Funerary inscription of Aemilius and Sabina</title>`

***

`<title xml:lang="bg">Посвещение на Асклепий от Баткун от Флавий Априлий</title>`
 `<title xml:lang="en">Dedication to Asclepius  from Batkun by Flavius Aprilis</title>`

## 2. Editors of the document

The principal editor(s) which have to be mentioned in this part of the file are the scholars that have studied and published the source inscription or have revised and corrected previous publications of it. This will almost always be Georgi Mihailov, the publisher of _Inscriptiones Graecae in Bulgaria repertae_, and on many occasions Nikolay Sharankov who has corrected many of Mihailov's readings and published many new inscriptions in the last years. Sometimes the main publisher of some epigraphic collections from the excavations of a particular place will be different from Mihailov: e.g. Velizar Velkov for Cabyle.

_Examples:_

` <editor>`

   `<persName xml:lang="bg">Георги Михайлов</persName>`

   `<persName xml:lang="en">Georgi Mihailov</persName>`

`</editor>`

`<editor>`

   `<persName xml:lang="bg">Николай Шаранков</persName>`

   `<persName xml:lang="en">Nikolay Sharankov</persName>`

`</editor> `   

## 3. Publication of the document

Τhe publisher of the XML document is always the Telamon project. The current year is also explicitly stated:

`<publicationStmt>`
   `<authority>Telamon Project</authority>`
   `<date>2018</date> `

Each XML record has an identification number as well. We follow the territorial division of _Inscriptiones Graecae in Bulgaria repertae_ and the first part of each ID is a Roman numeral according to the corresponding volume of _IGBulg_:

**I - the Greek colonies on the Black Sea coast and their territories**

**II - inscriptions between the Danube and the Balkan mountains**

**III - inscriptions between the Balkan mountains and the Rhodope mountains and Strandzha**

**IV - inscriptions from the region of Serdica (Sofia) and the valleys of Strymon and Nestos**

The Roman numeral is followed by an Arabic number according to the numeration in _IGBulg_: **I.367, II.774, III.958**, etc. 
The continuous numeration throughout the corpus is as follows:

**volume I: 1 to 479**

**volume II: 480 to 877**

**volume III: 878 to 1897**

**volume IV: 1902 to 2353**

_IGBulg_'s volume V with the _addenda et corrigenda_ to the corpus has its own numeration which is not taken into account in the Telamon collection. However, the original volumes are supplemented in the Telamon collection by the additions and corrections from vol. V as well as from publications elsewhere. The supplemented monuments receive their numbers in the following way. The Roman numeral from I to IV remains according to the original territorial division of the corpus. Then the old inscriptions, revised or not, follow the original numbering by Georgi Mihailov and the new inscriptions receive numeration in addition to the original numbering.

For example, the first new inscription added to the original corpus from the region of the Black Sea colonies should be given the ID no. **I.480** (and it will differ from the original inscription _IGBulg_ 480 which will be given the ID no. **II.480**).

The ID number is encoded in the following way:

`<idno type="filename">Ι.480</idno>`

All the information about the publications having served as a basis for the XML document are described elsewhere in the Bibliography section. Τhe original publication or corpus from where the inscription is taken, together with other publications and revisions of it, are described separately in the [Bibliography](https://github.com/polinayordanova/Telamon-EFES/wiki/Apparatus,-translations,-commentary-and-bibliography) section.  
         
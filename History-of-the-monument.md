## 1. Elements describing the history of the monument

In the Telamon template, the metadata contained in the `history` element are distributed into several subelements:

- `<origin>` describing
 
  the place of origin of the monument (coinciding or not with the findspot) under the `<origPlace>` subelement which 
  contains a _@ref_ attribute with a value referring to an ID of a place in the `listPlaces.xml` authority list (the 
  `listPlaces.xml` authority list should, on its part, contain a reference to a stable URI in a gazeteer such as 
 [Pleiades](https://pleiades.stoa.org/); see the [Authority lists](https://github.com/DHLabUniSofia/Telamon-EFES/wiki/Authority-lists) section for further details);

  the date of the origin of the monument, if suggested by an editor, under the `<origDate>` subelement for which see below;

  both these origin elements also contain a plane prose description in Bulgarian and English:
    `  <seg xml:lang="bg"></seg>`
    `<seg xml:lang="en"></seg>`

- `<provenance type="found">` describing the findspot of the monument (which may or may not coincide with the place of origin) and referring under the `<placeName>`element to an ID in `listPlaces.xml`; in the cases when the monuments originates from the same place where it is found, the two references coincide but they should be explicitly repeated in both elements

- `<provenance type="observed">` describing the

                             
                               
                           



## 2. Dates

### 2.1. Original dating calendar, digits, precision, certainty

The dating of the original monument assumes as default the Julian calendar which is not explicitly stated on each occasion. The element `origDate` is given with the attributes _@notBefore_ and _@notAfter_ with values four-digit numbers for the years, with a ` 0` added in front of the digits when needed. If the years are BCE, a `-` sign is added to the four-digit number.

Thus,

_14 CE_

becomes

`<origDate notBefore="0013" notAfter="0015"></origDate>`

_123 BCE_

becomes 

`<origDate notBefore="-0124" notAfter="-0122"></origDate>`

When the dating is not precise and we would like to add _circa/ca._ to it, we add the _@precision_ attribute with a _low_ value:

_ca. 123 BCE_

becomes 

`<origDate notBefore="-0124" notAfter="-0122" precision="low"></origDate>`

When the dating is uncertain (please take note that this is different from certain but no precise!), an attribute _@cert_ with a _low_ value is used:

_123 BCE?_

becomes 

`<origDate notBefore="-0124" notAfter="-0122" cert="low"></origDate>`

### 2.2. Period parts

Sometimes, an editor of an inscription gives a date such as "the first half of the I c. CE". This is encoded in the following way:

_the first half of the II c. CE_ : `<origDate notBefore="0100" notAfter="0149"></origDate>`

and, respectively,

_the second half of the II c. CE_ : `<origDate notBefore="0150" notAfter="0199"></origDate>` 

[The EAGLE controlled vocabulary](https://www.eagle-network.eu/voc/dates.html) for dates also provides options for more detailed descriptions. According to them, we can encode different more exact periods in the following way:

- the beginning of a century is taken to be more or less equivalent to its first decade, thus:

_the beginning of the II c. CE_ : `<origDate notBefore="0100" notAfter="0109"></origDate>`

- same for the end of a century:
_the end of the II c. CE_ : `<origDate notBefore="0190" notAfter="0199"></origDate>`

- we can also have a combined dating such as:

_the end of II and the beginning of III c. CE_ : `<origDate notBefore="0190" notAfter="0209"></origDate>`

- the quarters:

_the first quarter of the II c. CE_ : `<origDate notBefore="0100" notAfter="0124"></origDate>`

_the second quarter of the II c. CE_ : `<origDate notBefore="0125" notAfter="0149"></origDate>`

_the third quarter of the II c. CE_ : `<origDate notBefore="0150" notAfter="0174"></origDate>`

_the fourth quarter of the II c. CE_ : `<origDate notBefore="0175" notAfter="0199"></origDate>`

According to the EAGLE vocabulary, the approximate terms _early_ and _late_ ΙΙ c. are taken to be equivalent to _the first quarter_ and _the last quarter_ respectively, so the same attribute values should be used to encode editor dating expressed in this way.

The same vocabulary also introduces terms like _earlier_ and _later_ II c. which, as can be seen [here](https://www.eagle-network.eu/voc/dates/lod/204.html), are taken to be equivalent to the first or last 15 years of a century. 
Whenever an English-language publication uses this wording, it should be encoded as follows:

_earlier II c. CE_ : `<origDate notBefore="0100" notAfter="0114"></origDate>`

_later II c. CE_ : `<origDate notBefore="0185" notAfter="0199"></origDate>`

It is highly improbable, however, for a publication in Bulgarian or Latin to use equivalent wording in these two languages.
    



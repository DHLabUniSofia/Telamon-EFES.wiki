## 2. Dates

In tags such as `origDate` the dating (assuming as default the Julian calendar which is not explicitly stated n each occasion) is given with the attributes _@notBefore_ and _@notAfter_ and four-digit values for the years, with a ` 0` added in front of the digits when needed. If the years are BCE, a `-` sign is added to the four-digit number.

Thus,

_14 CE_

becomes

`<origDate notBefore="0013" notAfter="0015"></origDate>`

_123 BCE_

becomes 

`<origDate notBefore="-0124" notAfter="-0122"></origDate>`

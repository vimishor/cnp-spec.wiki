#### * How are codes for counties allocated?

CJ component is using the counties codes as specified in [SIRUTA](http://data.gov.ro/en/dataset/siruta/resource/a44d555c-cbb8-443b-b721-54584c087f94) nomenclature, issued and maintained by [National Institute of Statistics](http://www.insse.ro/cms/en).

#### * The specification mentions that _S component_ can have a value in the range of 1 - 8. 9 is missing!

No, its not missing. The number that starts with a 9 (nine) it is a [Tax Identification Number](https://ec.europa.eu/taxation_customs/business/tax-cooperation-control/administrative-cooperation/tax-identification-numbers-tin_en) (_en: TIN ; ro: NIF_), not a C.N.P.

The confusion comes from the fact that both C.N.P. and NIF have a length of 13 (thirteen) characters, but all [NIF's start with a 9 (nine)](https://ec.europa.eu/taxation_customs/tin/pdf/en/TIN_-_country_sheet_RO_en.pdf).

#### * How can I cite this specification ?

You can cite _[Personal Identification Number (C.N.P.) Specification](https://github.com/vimishor/cnp-spec)_ by using the DOI [10.5281/zenodo.1164409](https://doi.org/10.5281/zenodo.1164409) which will resolve to the latest version of this specification. You can also find a separate DOI representing each release in the [releases](https://github.com/vimishor/cnp-spec/releases) page.
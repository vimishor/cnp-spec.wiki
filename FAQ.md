### * How are codes for counties allocated?

JJ component is using the counties codes as specified in [SIRUTA](http://data.gov.ro/en/dataset/siruta/resource/a44d555c-cbb8-443b-b721-54584c087f94) nomenclature, issued and maintained by [National Institute of Statistics](http://www.insse.ro/cms/en).

***

### * The specification mentions that _S component_ can have a value in the range of 1 - 8. 9 is missing!

No, its not missing. The number that starts with a 9 (nine) it is a [Tax Identification Number](https://ec.europa.eu/taxation_customs/business/tax-cooperation-control/administrative-cooperation/tax-identification-numbers-tin_en) (_en: TIN ; ro: NIF_), not a C.N.P.

The confusion comes from the fact that both C.N.P. and NIF have a length of 13 (thirteen) characters, but all [NIF's start with a 9 (nine)](https://ec.europa.eu/taxation_customs/tin/pdf/en/TIN_-_country_sheet_RO_en.pdf).

***

### * Where are sequences like 80 and 81 from the _JJ component_ included in legislation ?

Following a request that I addressed to the [General Directorate for Personal Records](https://depabd.mai.gov.ro/), asking them to clarify the existence of C.N.P.s that have sequences such as 48, 49, 80, 81, 82 and 83 in the _JJ component_, I received the following information:

> Regarding the sequences mentioned in your request, we inform you of the following aspects:
>
> 1. Currently, Personal Identification Number (C.N.P.) are generated with a sequence between "01-47", respectively "51-52", but also the sequence "70" for C.N.P.s automatically generated through [S.I.I.E.A.S.C](https://www.adr.gov.ro/sistem-informatic-integrat-pentru-emiterea-actelor-de-stare-civila-siieasc/);
>
> 2. Currently, C.N.Ps with sequences 50, 54, 56, 60, 64, 78, 84, 87, 88, 90, 98, 99 can be found (_unfortunately, they did not specify what each sequence represents and/or if it represents anything_)
>
> 3. Regarding the _JJ component_ within the C.N.Ps allocated for registrations made at the level of diplomatic missions and career consular offices of Romania abroad, we specify that it can have the value 80, 81, 82 or 83.
>
> Regarding sequences such as 48, 49, 53, 55, other than those highlighted above, we inform you that no C.N.Ps have been and are not being generated that include these sequences.

***

### * How can I cite this specification ?

You can cite _[Personal Identification Number (C.N.P.) Specification](https://github.com/vimishor/cnp-spec)_ by using the DOI [10.5281/zenodo.1164409](https://doi.org/10.5281/zenodo.1164409) which will resolve to the latest version of this specification. You can also find a separate DOI representing each release in the [releases](https://github.com/vimishor/cnp-spec/releases) page.
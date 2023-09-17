For text wrapping, the following points should be considered:

1. [Letter display width (Narrow/Wide)](#width)
2. [Position of line break (Word break/Word delimitation)](#break)

<a name="width"></a>
## Letter display width (Narrow/Wide)

> Refs.
> - [Unicode® Standard Annex #11 / EAST ASIAN WIDTH](https://unicode.org/reports/tr11/)
> - Golang Support: [golang.org/x/text](https://pkg.go.dev/golang.org/x/text@v0.13.0/width)

<a name="break"></a>
## Position of line break (Word break/Word delimitation)

> Refs.
> - [Unicode Line Breaking Algorithm](https://www.unicode.org/reports/tr14/)
> - ~~[The Unicode® Standard Version 15.0 / 5.8 Newline Guidelines](https://www.unicode.org/versions/Unicode15.0.0/ch05.pdf)~~
> - [Line breaking at orthographic syllable boundaries](https://www.unicode.org/review/pri472/)
> - [mdn web docs / Wrapping and breaking text](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Text/Wrapping_Text)

- Line break is not needed to be strict. In the area which has 80 columns, it's not so problem that some lines breaks at 79 columns or 78 columns. However, it must be problem to exceed 80 columns.

----

## Reference implementation

- https://github.com/npillmayer/uax

----

## UAX #14

### Line Breaking Algorithm

> https://www.unicode.org/reports/tr14/#Algorithm

- General Category
    - [UAX #42 - 4.4.5 General Category](https://www.unicode.org/reports/tr42/#d1e2904)
- Line breaking class
    - [UAX #42 - 4.4.11](https://www.unicode.org/reports/tr42/#d1e3180)
    - [UCD LineBreak.txt](https://www.unicode.org/Public/UCD/latest/ucd/LineBreak.txt)

#### LB1

Resolves a specific combination of original class and general category into other class.

- AI + Any => AL
- SG + Any => AL
- XX + Any => AL
- SA + Mn/Mc => CM
- SA + not Mn/Mc => AL
- CJ + Any => NS
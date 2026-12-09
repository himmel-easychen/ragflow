# PR 1 verification excerpts

Final Go DeepDoc parser output for commit `ec1635c3`. PDF page numbers are physical, counted from 1. These are selected rows and fields from the emitted HTML and structured tables.

## English: USGS Open-File Report 99-331

[Public source PDF](https://pubs.usgs.gov/of/1999/0331/report.pdf#page=10)

- Parsed all 17 pages.
- Table 1 spans physical pages 10–11 and has one header row. The emitted grid has four columns and 68 rows, including the separate OCR fragments around sample 78.
- Table 2 and its caption are emitted separately on physical page 11.

| Sample No. | Map unit | Lithology | Location |
| --- | --- | --- | --- |
| 77 | Taf | andesite | NW1 /4 sec. 13, T. 24 S., R. 40 E. |
| 78 |  |  |  |
| \_\_\_ | Taf | andesite \_\_\_\_\_\_\_\_\_\_\_\_\_ | SEl/4sec 13. T. 24 S.. R. 40 E. |
|  |  |  | \_\_\_ |
| 81 | Tr | rhyolite | NE1/4 sec. 24, T. 24 S., R. 40 E. |
| 83(471) | Th | basaltic trachyandesite | NW1/4 sec. 24, T. 24 S., R. 40 E. |

## Chinese OCR fixture

- Final build verified physical pages 3–6 and 37–38. An earlier build of the same scoped branch also parsed the complete 141-page source.
- The lot list spans pages 3–6. The preliminary review table spans pages 37–38, while the detailed review table and its caption are separate on page 38.

| Physical pages | Output table | Grid rows |
| --- | --- | --- |
| 3–6 | Lot list | 38 |
| 37–38 | （1）初步评审标准 | 30 |
| 38 | （2）详细评审标准 | 6 |

The following amounts occur once in the lot-list output. Output row and column numbers are one-based.

| Parsed value | Output row | Output column |
| --- | ---: | ---: |
| 185.49 | 2 | 4 |
| 123.66 | 4 | 4 |
| 227.976 | 16 | 4 |
| 151.984 | 19 | 4 |

## Automated checks

Go tests passed for the PDF parser, table and layout packages. Focused cases cover page-edge matching, caption boundaries, grid-free V/H spans and conflicting column dividers. The fixture checks exercised the native pipeline from PDF input to HTML and structured table output.

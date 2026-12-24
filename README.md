# NEBIOT project and outcome templates

**NEBIOT Standard v0.8.2** · Project and accounting templates **1.2** · [Monitoring Report **1.3**](Monitoring/)

[English guide](Guides/NEBIOT_Template_Guide_EN_v1_2.md) · [Guía en español](Guides/NEBIOT_Template_Guide_ES_v1_2.md) · [Download the complete repository / Descargar el repositorio (ZIP)](https://github.com/hyrucanji77/NEBIOT_STANDARD_TEMPLATES/archive/refs/heads/main.zip)

## NEBIOT Standard v0.8.2 · NEB-DOC-000

| Public consultation | Consulta pública |
| --- | --- |
| [**Read the complete Standard in English**](Standard/NEBIOT_Standard_EN_v0_8_2_Consultation_2026-12-23.pdf) · 116 pages | [**Leer el Estándar completo en español**](Standard/NEBIOT_Standard_ES_v0_8_2_Consultation_2026-12-23.pdf) · 116 páginas |
| December 23, 2026 through **March 23, 2027, at 11:59 p.m.** Bogotá time (UTC−5) | Del 23 de diciembre de 2026 al **23 de marzo de 2027 a las 11:59 p. m.**, hora de Bogotá (UTC−5) |
| The review covers all nine component documents, their annexes, and the controlled forms. Send comments to [contactenos@nebiot.org](mailto:contactenos@nebiot.org). Please cite the document code and section or page when possible. | La consulta abarca los nueve documentos que integran el Estándar, sus anexos y los formularios controlados. Envíe sus observaciones a [contactenos@nebiot.org](mailto:contactenos@nebiot.org). Si es posible, indique el código del documento y la sección o página correspondiente. |

[Published English PDF](https://www-nebiot-org.filesusr.com/ugd/2ded3a_e15b41e9045a42b89e0b295fd52c687d.pdf) · [PDF publicado en español](https://www-nebiot-org.filesusr.com/ugd/2ded3a_847e58c58fb741908a447c0ce96476b4.pdf) · [SHA-256](Standard/SHA256SUMS.txt)

### Issuance fee · Tarifa de emisión

**English.** For each issuance, NEBIOT charges **3.5% of the NVEUs issued**. For example, issuing 10,000 NVEUs incurs a fee of 350 NVEUs. The fee is separate from risk reserves and independent verification fees. The workbooks report candidate quantities. Do not deduct the fee from the candidate count in `Results`.

**Español.** En cada emisión, la tarifa de NEBIOT equivale al **3,5 % de las NVEU emitidas**. Por ejemplo, si se emiten 10 000 NVEU, la tarifa equivale a 350 NVEU. La tarifa es independiente de las reservas por riesgo y de los honorarios de verificación. Los libros de cálculo presentan cantidades candidatas. No descuente la tarifa de la cantidad candidata que figura en `Results`.

**NEB-UNT-001** · Note after U-07 / Nota posterior a U-07 · December 23, 2026 / 23 de diciembre de 2026 · Printed page 62 / Página impresa 62 · PDF 71/116

## Choose a template

The seven bilingual document families cover project development (NIP, Prefeasibility, Feasibility, PD), estimates and outcomes (ExAnte, ExPost), and migration (Migration_Reconciliation). Use the [Monitoring Report](Monitoring/) for the reporting period and attach or incorporate the corresponding ExPost account.

| Folder | Contents | Contenido |
| --- | --- | --- |
| [Word](Word/) | Editable DOCX reports | Informes editables en DOCX |
| [Word_Templates](Word_Templates/) | Reusable DOTX masters | Plantillas reutilizables en DOTX |
| [Latex](Latex/) | XeLaTeX sources for Overleaf, NEBIOT logos, and optional stakeholder logos | Fuentes para XeLaTeX en Overleaf, logotipos de NEBIOT y campos opcionales para otras entidades |
| [PDF](PDF/) | Template previews | Vistas previas de las plantillas |
| [Calculation_Workbooks](Calculation_Workbooks/) | Environmental accounts with formulas, notation, and source mapping | Cuentas ambientales con fórmulas, notación y referencias a las fuentes |
| [Latex/Registers](Latex/Registers/) | Bilingual map of 81 calculation tables and a notation catalog | Mapa bilingüe de 81 tablas de cálculo y catálogo de notación |
| [Guides](Guides/) | Completion and calculation review | Diligenciamiento y revisión de cálculos |
| [Monitoring](Monitoring/) | Monitoring reports, guides, and registers | Informes de monitoreo, guías y registros |
| [Standard](Standard/) | Public review copies of the integrated Standard and their checksums | Ediciones integradas para consulta pública y sus sumas de verificación |

## Using the templates

For Overleaf, upload the contents of `Latex/`, select the appropriate `NEBIOT_<family>_<EN|ES>.tex` file, and compile with XeLaTeX. For monitoring, use `Monitoring/Latex/`.

Use the governing Standard and qualified source records for calculation methods and parameters. The reports show equations, table notation, and a CALC record for tracing each result. An expression in a template does not establish a method, entitlement, or project duration.

Consult `Symbol_Map` and `Math_Notation` for workbook symbols. Use `Source_Map` and `Reviewer_Match` to distinguish a reproduction of the source calculation from a justified change in method.

Read the workbook capacity guidance before entering a long time series. Keep missing values distinct from zero and document the evidence for each input. An arithmetic match alone cannot replace an OVV opinion or authorize NVEU issuance.

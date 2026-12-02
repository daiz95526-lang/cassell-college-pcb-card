# Cassell College PCB Card

A fictional Cassell College credential from the world of *Dragon Raja*, rendered as a double-sided black-and-gold PCB collectible.

[简体中文](README.zh-CN.md) · [Fabrication](#fabrication) · [Downloads](#downloads) · [PCB Art Studio](#pcb-art-studio)

![Cassell College credential, front and back in black and gold, composed from the public Gerbers](images/cover.jpg)

## Front and back

| Front · Cassell College credential | Back · Dragon and academy |
| :---: | :---: |
| [![World Tree emblem and fictional student details](images/front.png)](images/front.png) | [![Dragon, Latin motto, and Gothic architecture](images/back.png)](images/back.png) |

Select either face for its 1800 × 1160 preview. The back is shown as it reads when the card is turned over. All images are renders from the public Gerbers. They depict the intended palette without representing a physical finish sample.

## Design

The **World Tree** seals the front beside the fictional identity **RILEY MORGAN / CC-0001**. A dragon spans the back above the Gothic academy and its motto, **PER ASPERA AD ASTRA**. Matching copper and mask openings on both faces define the gold artwork against the black solder mask. The card is purely decorative and has no circuitry.

[![Close views of the World Tree, dragon linework, and exposed copper artwork](images/details.jpg)](images/details.jpg)

## Fabrication

| Property | Public design target |
| --- | --- |
| Outline | 85.6 × 54.0 mm, R3.18 mm corners |
| Stackup | 2-layer FR-4, 1.0 mm nominal, 1 oz outer copper |
| Finish | Black solder mask and ENIG on both faces |
| Contents | No components, nets, vias, slots, or drilled holes |

The editable SVG artwork was outlined and converted to millimetre-scale polygons. The sanitized EasyEDA Pro PCB stores these as copper fills and corresponding solder-mask openings. Its companion converter produces the four artwork layers and the rounded board profile.

## Manufacturing validation

The original private prototype, the sanitized public board, and this publication have separate manufacturing records. The included Gerber package comes from the sanitized board. EasyEDA Pro V4.1.78 passed strict native DRC. Its comparison export omitted one rear solder-mask opening, so the current download continues to use the existing converter-generated Gerbers. See the [current review and remaining fabrication checks](docs/Manufacturing_Notes.md).

## Downloads

| File | Use |
| --- | --- |
| [EasyEDA Pro source ZIP](eda/project/EasyEDA_Editable_Source.zip) | Extract into a clean directory, keeping the archived paths. Open the EPRJ3 beside its PCB folder. See [restore instructions](eda/README.md). |
| [Public Gerber ZIP](gerber/Cassell_College_PCB_Card_Gerber.zip) | Load the four artwork layers and select the GKO profile in CAM. |
| [SHA-256](SHA256SUMS) · [Release notes](CHANGELOG.md) | Verify the published files and review revision history. |

## Repository guide

| Location | Contents |
| --- | --- |
| [assets/](assets/) · [design/](design/) | Vector motifs, editable and outlined artwork, fictional card data |
| [eda/](eda/) · [scripts/](scripts/) | Native source archive, polygon inputs, conversion tools, and restore script |
| [gerber/](gerber/) · [reports/](reports/) | Fabrication layers, Gerber readback, and prior public validation evidence |
| [images/](images/) · [docs/](docs/) | Portfolio images, manufacturing notes, and sharing copy |

## PCB Art Studio

| Related project | |
| --- | --- |
| <a href="https://github.com/daiz95526-lang/rei-00-pcb-art"><img src="https://raw.githubusercontent.com/daiz95526-lang/rei-00-pcb-art/v1.1.0/assets/rei-00-social-preview.jpg" width="320" alt="REI-00 front portrait and reverse dossier, rendered from Gerbers"></a> | **[REI-00 · The First Child](https://github.com/daiz95526-lang/rei-00-pcb-art)**<br>Rei Ayanami and an EVA-00 dossier in fine double-sided copper linework, black solder mask, white silkscreen, and ENIG. |

## Rights

An unofficial, non-commercial *Dragon Raja* fan project. The original creators and rights holders retain their rights, and no endorsement or official authorization is claimed. See [privacy and rights](docs/Privacy_And_Rights.md) for the public identity and distribution scope.

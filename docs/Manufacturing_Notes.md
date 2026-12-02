# Manufacturing and validation

## Public design targets

| Item | Target |
| --- | --- |
| Outline | 85.6 × 54.0 mm, R3.18 mm corners |
| Stackup | 2 copper layers, FR-4, 1.0 mm and 1 oz outer copper |
| Surface | Black solder mask and ENIG on both faces |
| Features | No components, nets, vias, drill holes, slots, or artwork silkscreen |

Select the physical stackup and finish in the factory order. The five Gerber files describe the four artwork layers and the board profile.

## Which board was checked

| Revision | Evidence |
| --- | --- |
| Private original | The private source and historical fabrication records remain in the local project. |
| Initial sanitized public board | RILEY MORGAN / CC-0001. Editable board reconstructed from sanitized SVG/DFM geometry. The original public Gerber was produced by the repository converter. |
| v1.0.0 | The same public source and Gerber package, with fresh native verification and an independently measured comparison export. |

## Native verification and Gerber comparison

On 2026-12-02 the public ZIP was restored in isolation and opened in EasyEDA Pro **V4.1.78**. The official CLI/API reported two copper layers, the expected 85.6 × 54.0 mm outline, no nets or drilled objects, and **strict DRC passed with zero reported violations**. The native 4:5 millimetre Gerber export contained the four requested artwork layers plus the GKO profile, with no drill files. The matched closed outline has four R3.18 quarter arcs. Both exports use the same manufacturing orientation. The back is reflected once for outside-facing display.

| Check | Front | Back |
| --- | ---: | ---: |
| Minimum copper island spacing | 0.1516 mm | 0.1567 mm |
| Minimum copper or opening clearance to routed edge | 1.4700 mm | 1.4700 mm |
| Existing Gerber copper/mask symmetric difference | 0 mm² | 0 mm² |
| Existing Gerber exposed copper area | 433.5801 mm² | 465.6668 mm² |
| Native export exposed copper area | 433.5801 mm² | 464.7515 mm² |
| Native export copper without a matching opening | 0 mm² | 0.91538 mm² |

In the existing ZIP, the four artwork layers match the archived polygon source at 0.00001 mm precision. In the independent native export, both copper layers and the front mask each differ from the existing Gerbers by less than 0.000011 mm². The back mask has **209 regions in the native export versus 210 in the existing Gerber**. Its symmetric difference is approximately **0.91539 mm²**, predominantly a missing opening. The native DRC pass and the plot comparison therefore record different outcomes. v1.0.0 supplies the [existing converter-generated Gerber ZIP](../gerber/Cassell_College_PCB_Card_Gerber.zip). The native comparison export is held as validation evidence.

[Native verification data](../reports/Public_Native_Review_v1.0.0.json) · [Initial public Gerber readback](../gerber/Gerber_Validation.json) · [File checksums](../SHA256SUMS)

## Factory review

Before ordering, inspect both faces and the closed profile in the manufacturer's CAM preview. Confirm black mask, ENIG, 1.0 mm FR-4, 1 oz copper, and no holes. If the native export will become the production input, resolve or explicitly accept the rear-mask discrepancy first. Factory DFM review, coupon eligibility, and a physical sample of the sanitized public revision remain unverified.

## Build and restoration

See the [EasyEDA source entry](../eda/README.md), [conversion utilities](../eda/tools/README.md), and [Python dependencies](../requirements.txt). Editable SVG text uses Georgia, Cambria, and Calibri where available. Outlined variants preserve the shapes without installing the fonts.

## 中文复核摘要

公开归档已在嘉立创 EDA 专业版 V4.1.78 重开，原生严格 DRC 返回通过，详细违规列表为空。原生导出的板框、两面铜箔及正面阻焊与原公开包一致或仅有末位量化差异。原生背面阻焊少 1 个区域，约 0.91538 mm² 的铜箔未对应开窗。本次沿用原公开转换版 Gerber。公开版的板厂审核、优惠券资格与首件实物仍待验证。

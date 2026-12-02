# EasyEDA Pro source

Extract [EasyEDA_Editable_Source.zip](project/EasyEDA_Editable_Source.zip) into a clean directory. Open the extracted file at `eda/project/Cassell_College_PCB_Card_Public.eprj3` and keep `eda/project/pcb/PCB1.epcb2` beside it under the same project tree. The archive also includes `eda/artwork_geometry_dfm_v2.json`, the DFM polygon source used by the conversion utilities. The top-level EPRJ3 in this directory is a project descriptor and needs the archived PCB file beside it.

From a fresh clone on Windows, `scripts/restore_easyeda_source.ps1` is an alternative. It restores the same three paths into the repository root. Keep local edits elsewhere before running it because it overwrites the archived paths.

The project contains one decorative PCB document with no schematic, panel, or electrical circuit. EasyEDA Pro V4.1.78 reopened the extracted project and passed strict DRC. See the [native readback and rear-mask discrepancy](../docs/Manufacturing_Notes.md) before fabricating from a new export.

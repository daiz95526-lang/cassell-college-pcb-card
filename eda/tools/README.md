# Design and validation utilities

- `build_artwork_geometry.py` converts the editable SVG design into millimetre-based polygon geometry.
- `repair_artwork_geometry.py`, `repair_neck_geometry.py`, and `build_editable_dfm.py` apply the documented local DFM adjustments.
- `export_public_gerber.py` writes copper, solder-mask, and board-outline Gerber layers from the sanitized EasyEDA Pro native PCB geometry.
- `render_public_previews.py` creates the flat front/back gallery images from the generated Gerber regions.

The converter emits a Gerber package directly from the archived fill geometry. See the [manufacturing notes](../../docs/Manufacturing_Notes.md) for the separate EasyEDA Pro native DRC and export comparison.

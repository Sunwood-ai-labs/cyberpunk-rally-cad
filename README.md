<div align="center">

<img src="assets/readme/header.png" alt="Cyberpunk Rally CAD: Ten AI-designed rally cars, rebuilt part by part as SolidCraft CAD" width="100%">

# Cyberpunk Rally CAD

Ten fictional cyberpunk rally cars, rebuilt part by part as closed SolidCraft solids from AI-generated 3D drafts. Open the garage, drag the divider and compare each draft with its CAD from the same viewpoint.

[![CI status](https://github.com/Sunwood-ai-labs/cyberpunk-rally-cad/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Sunwood-ai-labs/cyberpunk-rally-cad/actions/workflows/ci.yml) [![Latest release](https://img.shields.io/github/v/release/Sunwood-ai-labs/cyberpunk-rally-cad)](https://github.com/Sunwood-ai-labs/cyberpunk-rally-cad/releases/latest) [![MIT license](https://img.shields.io/github/license/Sunwood-ai-labs/cyberpunk-rally-cad)](https://github.com/Sunwood-ai-labs/cyberpunk-rally-cad/blob/main/LICENSE)

[![English README](https://img.shields.io/badge/README-English-52d6c8)](README.md) [![日本語 README](https://img.shields.io/badge/README-日本語-52d6c8)](README.ja.md) [![Live 3D garage](https://img.shields.io/badge/Live-3D%20garage-ededed)](https://sunwood-ai-labs.github.io/cyberpunk-rally-cad/?lang=en)

</div>

## ✨ Overview

- 10 vehicles, 2,043 closed solids in total.
- Every vehicle ships as SolidCraft (`.sc`), STEP, STL, a coloured GLB and the parameter JSON that builds it.
- Each folder also holds the AI-generated draft GLB, the draft measurements the CAD was built from, and the recorded checks.
- The 3D garage compares draft and CAD with a draggable divider, side by side, as an overlay, or CAD only.

## 🎬 Live demo

Open the [3D garage](https://sunwood-ai-labs.github.io/cyberpunk-rally-cad/?lang=en) and pick a vehicle on the left. Drag the divider to compare the draft (left) with the CAD (right). Keys: ← → switch vehicles, 1–4 switch the view mode, V cycles the viewpoint.

<img src="assets/readme/demo-desktop.en.png" alt="3D garage on a desktop screen: draft and CAD of one vehicle split by a divider, with the vehicle list and specs" width="100%">


## 🚗 Vehicles

Dimensions are the STEP bounding box in millimetres. IoU is the silhouette intersection over union between the draft and the CAD (100% means identical).

|#|Vehicle|Concept|Solids|X × Y × Z (mm)|IoU % top / side / front|Files|
|---|---|---|---:|---|---|---|
|01|KAGERO-86|Neo-Tokyo Group B Wedge Hatchback|169|109.0 × 75.6 × 198.1|96.6 / 97.1 / 93.8|[SC](cars/01_kagero86/model.sc) · [JSON](cars/01_kagero86/model.json) · [STEP](cars/01_kagero86/model.step) · [STL](cars/01_kagero86/model.stl) · [GLB](cars/01_kagero86/model.glb) · [compare](cars/01_kagero86/compare_draft_vs_cad.png)|
|02|SAND-VIPER X|Nomad Exo-Frame Baja Buggy|242|109.5 × 105.7 × 198.0|92.6 / 90.5 / 93.8|[SC](cars/02_sand_viper/model.sc) · [JSON](cars/02_sand_viper/model.json) · [STEP](cars/02_sand_viper/model.step) · [STL](cars/02_sand_viper/model.stl) · [GLB](cars/02_sand_viper/model.glb) · [compare](cars/02_sand_viper/compare_draft_vs_cad.png)|
|03|MAME-GT9|Shibuya Micro Kei-Car Rally|253|115.3 × 111.4 × 198.5|95.8 / 96.5 / 94.1|[SC](cars/03_mame_gt9/model.sc) · [JSON](cars/03_mame_gt9/model.json) · [STEP](cars/03_mame_gt9/model.step) · [STL](cars/03_mame_gt9/model.stl) · [GLB](cars/03_mame_gt9/model.glb) · [compare](cars/03_mame_gt9/compare_draft_vs_cad.png)|
|04|FROST-HUSKY 6X6|Siberian Arctic 6-Wheel Rally Coupe|322|99.0 × 96.6 × 199.5|95.6 / 95.0 / 91.3|[SC](cars/04_frost_husky/model.sc) · [JSON](cars/04_frost_husky/model.json) · [STEP](cars/04_frost_husky/model.step) · [STL](cars/04_frost_husky/model.stl) · [GLB](cars/04_frost_husky/model.glb) · [compare](cars/04_frost_husky/compare_draft_vs_cad.png)|
|05|AKATSUKI-V12|Neo-Osaka Kaido Cyber Rally Coupe|168|101.8 × 71.6 × 197.5|96.2 / 94.2 / 92.2|[SC](cars/05_akatsuki/model.sc) · [JSON](cars/05_akatsuki/model.json) · [STEP](cars/05_akatsuki/model.step) · [STL](cars/05_akatsuki/model.stl) · [GLB](cars/05_akatsuki/model.glb) · [compare](cars/05_akatsuki/compare_draft_vs_cad.png)|
|06|PHANTOM-STRIDER|Stealth Faceted Active-Aero Rally|157|105.0 × 63.1 × 199.6|95.8 / 97.1 / 96.1|[SC](cars/06_phantom_strider/model.sc) · [JSON](cars/06_phantom_strider/model.json) · [STEP](cars/06_phantom_strider/model.step) · [STL](cars/06_phantom_strider/model.stl) · [GLB](cars/06_phantom_strider/model.glb) · [compare](cars/06_phantom_strider/compare_draft_vs_cad.png)|
|07|IRON-RONIN 77|Cyber-Muscle Fastback Off-Road Rally|158|98.5 × 85.7 × 198.5|95.9 / 94.6 / 93.7|[SC](cars/07_iron_ronin/model.sc) · [JSON](cars/07_iron_ronin/model.json) · [STEP](cars/07_iron_ronin/model.step) · [STL](cars/07_iron_ronin/model.stl) · [GLB](cars/07_iron_ronin/model.glb) · [compare](cars/07_iron_ronin/compare_draft_vs_cad.png)|
|08|CHITIN-R|Biopunk Neo-Organic Aero Rally Prototype|241|122.1 × 84.8 × 199.3|95.2 / 96.7 / 94.5|[SC](cars/08_chitin_r/model.sc) · [JSON](cars/08_chitin_r/model.json) · [STEP](cars/08_chitin_r/model.step) · [STL](cars/08_chitin_r/model.stl) · [GLB](cars/08_chitin_r/model.glb) · [compare](cars/08_chitin_r/compare_draft_vs_cad.png)|
|09|NOMAD-BOX 4X4|Cyberpunk Dakar Raid Rally Van|190|103.0 × 112.5 × 198.9|95.6 / 93.0 / 93.1|[SC](cars/09_nomad_box/model.sc) · [JSON](cars/09_nomad_box/model.json) · [STEP](cars/09_nomad_box/model.step) · [STL](cars/09_nomad_box/model.stl) · [GLB](cars/09_nomad_box/model.glb) · [compare](cars/09_nomad_box/compare_draft_vs_cad.png)|
|10|SOLARIS-ZERO|Retro-Futuristic Wedge Stratos Cyber Rally|143|108.7 × 66.3 × 198.4|96.6 / 96.2 / 92.1|[SC](cars/10_solaris_zero/model.sc) · [JSON](cars/10_solaris_zero/model.json) · [STEP](cars/10_solaris_zero/model.step) · [STL](cars/10_solaris_zero/model.stl) · [GLB](cars/10_solaris_zero/model.glb) · [compare](cars/10_solaris_zero/compare_draft_vs_cad.png)|

[Manifest with SHA-256 of every file](cars/manifest.json)

## 🖼️ Gallery

Each vehicle: the AI concept image, the 3D draft beside its CAD, and the six-view comparison sheet.

### 01 KAGERO-86

<img src="img/01.jpg" alt="KAGERO-86 concept image" width="480">

<img src="assets/gallery/01.en.jpg" alt="KAGERO-86 3D draft (left) and CAD (right)" width="100%">

<img src="cars/01_kagero86/compare_draft_vs_cad.png" alt="KAGERO-86 draft vs CAD" width="100%">

### 02 SAND-VIPER X

<img src="img/02.jpg" alt="SAND-VIPER X concept image" width="480">

<img src="assets/gallery/02.en.jpg" alt="SAND-VIPER X 3D draft (left) and CAD (right)" width="100%">

<img src="cars/02_sand_viper/compare_draft_vs_cad.png" alt="SAND-VIPER X draft vs CAD" width="100%">

### 03 MAME-GT9

<img src="img/03.jpg" alt="MAME-GT9 concept image" width="480">

<img src="assets/gallery/03.en.jpg" alt="MAME-GT9 3D draft (left) and CAD (right)" width="100%">

<img src="cars/03_mame_gt9/compare_draft_vs_cad.png" alt="MAME-GT9 draft vs CAD" width="100%">

### 04 FROST-HUSKY 6X6

<img src="img/04.jpg" alt="FROST-HUSKY 6X6 concept image" width="480">

<img src="assets/gallery/04.en.jpg" alt="FROST-HUSKY 6X6 3D draft (left) and CAD (right)" width="100%">

<img src="cars/04_frost_husky/compare_draft_vs_cad.png" alt="FROST-HUSKY 6X6 draft vs CAD" width="100%">

### 05 AKATSUKI-V12

<img src="img/05.jpg" alt="AKATSUKI-V12 concept image" width="480">

<img src="assets/gallery/05.en.jpg" alt="AKATSUKI-V12 3D draft (left) and CAD (right)" width="100%">

<img src="cars/05_akatsuki/compare_draft_vs_cad.png" alt="AKATSUKI-V12 draft vs CAD" width="100%">

### 06 PHANTOM-STRIDER

<img src="img/06.jpg" alt="PHANTOM-STRIDER concept image" width="480">

<img src="assets/gallery/06.en.jpg" alt="PHANTOM-STRIDER 3D draft (left) and CAD (right)" width="100%">

<img src="cars/06_phantom_strider/compare_draft_vs_cad.png" alt="PHANTOM-STRIDER draft vs CAD" width="100%">

### 07 IRON-RONIN 77

<img src="img/07.jpg" alt="IRON-RONIN 77 concept image" width="480">

<img src="assets/gallery/07.en.jpg" alt="IRON-RONIN 77 3D draft (left) and CAD (right)" width="100%">

<img src="cars/07_iron_ronin/compare_draft_vs_cad.png" alt="IRON-RONIN 77 draft vs CAD" width="100%">

### 08 CHITIN-R

<img src="img/08.jpg" alt="CHITIN-R concept image" width="480">

<img src="assets/gallery/08.en.jpg" alt="CHITIN-R 3D draft (left) and CAD (right)" width="100%">

<img src="cars/08_chitin_r/compare_draft_vs_cad.png" alt="CHITIN-R draft vs CAD" width="100%">

### 09 NOMAD-BOX 4X4

<img src="img/09.jpg" alt="NOMAD-BOX 4X4 concept image" width="480">

<img src="assets/gallery/09.en.jpg" alt="NOMAD-BOX 4X4 3D draft (left) and CAD (right)" width="100%">

<img src="cars/09_nomad_box/compare_draft_vs_cad.png" alt="NOMAD-BOX 4X4 draft vs CAD" width="100%">

### 10 SOLARIS-ZERO

<img src="img/10.jpg" alt="SOLARIS-ZERO concept image" width="480">

<img src="assets/gallery/10.en.jpg" alt="SOLARIS-ZERO 3D draft (left) and CAD (right)" width="100%">

<img src="cars/10_solaris_zero/compare_draft_vs_cad.png" alt="SOLARIS-ZERO draft vs CAD" width="100%">

## 🧰 File formats

|File|Use|
|---|---|
|`model.sc`|Editable SolidCraft design|
|`model.json`|Parameters and commands that rebuild the design|
|`model.step`|CAD interchange|
|`model.stl`|Mesh for printing and viewers|
|`model.glb`|Coloured parts for the browser|
|`draft.glb`|AI-generated 3D draft the CAD was built from|
|`measurements.json`|Draft bounds, silhouettes and section data used to build the CAD|
|`checks.json`|Recorded solid, watertightness and IoU checks|
|`parts.json`|Part list|

## 🚀 Quick start

Run the garage locally from the repository root:

~~~sh
python -m http.server 8000 --bind 127.0.0.1
~~~

Then open <http://127.0.0.1:8000/index.html>. Use `?car=NN&mode=wipe|side|overlay|cad&view=0-5` to link to a vehicle, a mode and a viewpoint.

## ✅ Verification

Every file is covered by a SHA-256 in the manifest. The check below also reads each `checks.json` and fails on invalid solids, a mismatch in solid counts, a non-watertight STL or an IoU under 85%.

~~~sh
uv run scripts/validate.py
uv run scripts/lint_readme_polish.py --repo .
~~~

The same checks run in CI on every push.

## ⚠️ Known limitations

- Part-to-part interference is not verified. Some neighbouring parts overlap slightly on purpose.
- Bumpers, fenders, pillars and tyre tread are simpler and more angular than the drafts.
- IoU compares silhouettes only. It says nothing about internal geometry or manufacturability.
- The concept images and 3D drafts are AI generated and are unrelated to real cars or brands.
- The `model.glb` files of 01, 03, 05 and 09 are exported at about ten times the scale of the other six. The garage rescales them to the draft length, so check the scale when you load a GLB yourself.

## 🔁 Rebuild

Put SolidCraft CLI 0.56 on PATH and run it inside a vehicle folder. This example rebuilds one vehicle under separate output names so the shipped files stay intact.

~~~sh
cd cars/05_akatsuki
solidcraft-cli run model.json --save rebuilt.sc --out rebuilt.step --out rebuilt.stl
~~~

## 🗂️ Repository layout

~~~text
index.html        3D garage
vendor/           three.js and addons (MIT)
img/              concept thumbnails
cars/NN_name/     one folder per vehicle
cars/manifest.json
scripts/          validate.py, lint_readme_polish.py
assets/readme/    header and demo captures
~~~

## 🤝 Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## 📄 License

Models and the garage are released under the [MIT License](LICENSE). three.js and its addons keep their [upstream MIT notice](vendor/LICENSE).

[日本語版 README](README.ja.md)

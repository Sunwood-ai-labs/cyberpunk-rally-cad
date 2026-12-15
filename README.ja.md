<div align="center">

<img src="assets/readme/header.ja.png" alt="Cyberpunk Rally CAD: AIが描いたラリーカー10台を、部品ごとのSolidCraft CADに組み直しました" width="100%">

# Cyberpunk Rally CAD

サイバーパンク風のラリーカー10台を、AIが作った3D下書きから、閉じたソリッドの部品へ組み直しました。ガレージで境界線をドラッグすると、同じ視点で下書きとCADを見比べられます。

[![CI status](https://github.com/Sunwood-ai-labs/cyberpunk-rally-cad/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Sunwood-ai-labs/cyberpunk-rally-cad/actions/workflows/ci.yml) [![Latest release](https://img.shields.io/github/v/release/Sunwood-ai-labs/cyberpunk-rally-cad)](https://github.com/Sunwood-ai-labs/cyberpunk-rally-cad/releases/latest) [![MIT license](https://img.shields.io/github/license/Sunwood-ai-labs/cyberpunk-rally-cad)](https://github.com/Sunwood-ai-labs/cyberpunk-rally-cad/blob/main/LICENSE)

[![English README](https://img.shields.io/badge/README-English-52d6c8)](README.md) [![日本語 README](https://img.shields.io/badge/README-日本語-52d6c8)](README.ja.md) [![Live 3D garage](https://img.shields.io/badge/Live-3D%20garage-ededed)](https://sunwood-ai-labs.github.io/cyberpunk-rally-cad/)

</div>

## ✨ 概要

- 車両10台、閉じたソリッドは合計2,043個です。
- 各車両を SolidCraft(`.sc`)、STEP、STL、部品色つきGLB、再構築用のパラメーターJSONで配布します。
- 各フォルダに、AIが作った下書きGLB、CADの元にした下書きの実測値、検証結果も入れています。
- 3Dガレージでは、境界線のドラッグ、並べて表示、重ね合わせ、CADのみの4通りで下書きとCADを比べられます。

## 🎬 デモ

[3Dガレージ](https://sunwood-ai-labs.github.io/cyberpunk-rally-cad/)を開き、左の一覧から車両を選びます。境界線をドラッグすると、下書き(左)とCAD(右)を見比べられます。キーボードは ← → で車両、1〜4 で表示、V で視点を切り替えます。

<img src="assets/readme/demo-desktop.png" alt="デスクトップ幅の3Dガレージ。境界線で分けた下書きとCAD、車両一覧と諸元" width="100%">


## 🚗 車両一覧

寸法はSTEPの外接箱(mm)です。IoU は下書きとCADの投影輪郭の重なりで、100%で完全一致です。

|#|車両|コンセプト|ソリッド|X × Y × Z (mm)|IoU % 上 / 側 / 前|ファイル|
|---|---|---|---:|---|---|---|
|01|KAGERO-86|Neo-Tokyo Group B Wedge Hatchback|169|109.0 × 75.6 × 198.1|96.6 / 97.1 / 93.8|[SC](cars/01_kagero86/model.sc) · [JSON](cars/01_kagero86/model.json) · [STEP](cars/01_kagero86/model.step) · [STL](cars/01_kagero86/model.stl) · [GLB](cars/01_kagero86/model.glb) · [比較](cars/01_kagero86/compare_draft_vs_cad.png)|
|02|SAND-VIPER X|Nomad Exo-Frame Baja Buggy|242|109.5 × 105.7 × 198.0|92.6 / 90.5 / 93.8|[SC](cars/02_sand_viper/model.sc) · [JSON](cars/02_sand_viper/model.json) · [STEP](cars/02_sand_viper/model.step) · [STL](cars/02_sand_viper/model.stl) · [GLB](cars/02_sand_viper/model.glb) · [比較](cars/02_sand_viper/compare_draft_vs_cad.png)|
|03|MAME-GT9|Shibuya Micro Kei-Car Rally|253|115.3 × 111.4 × 198.5|95.8 / 96.5 / 94.1|[SC](cars/03_mame_gt9/model.sc) · [JSON](cars/03_mame_gt9/model.json) · [STEP](cars/03_mame_gt9/model.step) · [STL](cars/03_mame_gt9/model.stl) · [GLB](cars/03_mame_gt9/model.glb) · [比較](cars/03_mame_gt9/compare_draft_vs_cad.png)|
|04|FROST-HUSKY 6X6|Siberian Arctic 6-Wheel Rally Coupe|322|99.0 × 96.6 × 199.5|95.6 / 95.0 / 91.3|[SC](cars/04_frost_husky/model.sc) · [JSON](cars/04_frost_husky/model.json) · [STEP](cars/04_frost_husky/model.step) · [STL](cars/04_frost_husky/model.stl) · [GLB](cars/04_frost_husky/model.glb) · [比較](cars/04_frost_husky/compare_draft_vs_cad.png)|
|05|AKATSUKI-V12|Neo-Osaka Kaido Cyber Rally Coupe|168|101.8 × 71.6 × 197.5|96.2 / 94.2 / 92.2|[SC](cars/05_akatsuki/model.sc) · [JSON](cars/05_akatsuki/model.json) · [STEP](cars/05_akatsuki/model.step) · [STL](cars/05_akatsuki/model.stl) · [GLB](cars/05_akatsuki/model.glb) · [比較](cars/05_akatsuki/compare_draft_vs_cad.png)|
|06|PHANTOM-STRIDER|Stealth Faceted Active-Aero Rally|157|105.0 × 63.1 × 199.6|95.8 / 97.1 / 96.1|[SC](cars/06_phantom_strider/model.sc) · [JSON](cars/06_phantom_strider/model.json) · [STEP](cars/06_phantom_strider/model.step) · [STL](cars/06_phantom_strider/model.stl) · [GLB](cars/06_phantom_strider/model.glb) · [比較](cars/06_phantom_strider/compare_draft_vs_cad.png)|
|07|IRON-RONIN 77|Cyber-Muscle Fastback Off-Road Rally|158|98.5 × 85.7 × 198.5|95.9 / 94.6 / 93.7|[SC](cars/07_iron_ronin/model.sc) · [JSON](cars/07_iron_ronin/model.json) · [STEP](cars/07_iron_ronin/model.step) · [STL](cars/07_iron_ronin/model.stl) · [GLB](cars/07_iron_ronin/model.glb) · [比較](cars/07_iron_ronin/compare_draft_vs_cad.png)|
|08|CHITIN-R|Biopunk Neo-Organic Aero Rally Prototype|241|122.1 × 84.8 × 199.3|95.2 / 96.7 / 94.5|[SC](cars/08_chitin_r/model.sc) · [JSON](cars/08_chitin_r/model.json) · [STEP](cars/08_chitin_r/model.step) · [STL](cars/08_chitin_r/model.stl) · [GLB](cars/08_chitin_r/model.glb) · [比較](cars/08_chitin_r/compare_draft_vs_cad.png)|
|09|NOMAD-BOX 4X4|Cyberpunk Dakar Raid Rally Van|190|103.0 × 112.5 × 198.9|95.6 / 93.0 / 93.1|[SC](cars/09_nomad_box/model.sc) · [JSON](cars/09_nomad_box/model.json) · [STEP](cars/09_nomad_box/model.step) · [STL](cars/09_nomad_box/model.stl) · [GLB](cars/09_nomad_box/model.glb) · [比較](cars/09_nomad_box/compare_draft_vs_cad.png)|
|10|SOLARIS-ZERO|Retro-Futuristic Wedge Stratos Cyber Rally|143|108.7 × 66.3 × 198.4|96.6 / 96.2 / 92.1|[SC](cars/10_solaris_zero/model.sc) · [JSON](cars/10_solaris_zero/model.json) · [STEP](cars/10_solaris_zero/model.step) · [STL](cars/10_solaris_zero/model.stl) · [GLB](cars/10_solaris_zero/model.glb) · [比較](cars/10_solaris_zero/compare_draft_vs_cad.png)|

[全ファイルのSHA-256つきマニフェスト](cars/manifest.json)

## 🖼️ ギャラリー

各車両のAIコンセプト画像、3D下書きとCADの並置、6面の比較シートです。

### 01 KAGERO-86

<img src="img/01.jpg" alt="KAGERO-86 コンセプト画像" width="480">

<img src="assets/gallery/01.jpg" alt="KAGERO-86 3D下書き(左)とCAD(右)" width="100%">

<img src="cars/01_kagero86/compare_draft_vs_cad.png" alt="KAGERO-86 下書きとCADの比較" width="100%">

### 02 SAND-VIPER X

<img src="img/02.jpg" alt="SAND-VIPER X コンセプト画像" width="480">

<img src="assets/gallery/02.jpg" alt="SAND-VIPER X 3D下書き(左)とCAD(右)" width="100%">

<img src="cars/02_sand_viper/compare_draft_vs_cad.png" alt="SAND-VIPER X 下書きとCADの比較" width="100%">

### 03 MAME-GT9

<img src="img/03.jpg" alt="MAME-GT9 コンセプト画像" width="480">

<img src="assets/gallery/03.jpg" alt="MAME-GT9 3D下書き(左)とCAD(右)" width="100%">

<img src="cars/03_mame_gt9/compare_draft_vs_cad.png" alt="MAME-GT9 下書きとCADの比較" width="100%">

### 04 FROST-HUSKY 6X6

<img src="img/04.jpg" alt="FROST-HUSKY 6X6 コンセプト画像" width="480">

<img src="assets/gallery/04.jpg" alt="FROST-HUSKY 6X6 3D下書き(左)とCAD(右)" width="100%">

<img src="cars/04_frost_husky/compare_draft_vs_cad.png" alt="FROST-HUSKY 6X6 下書きとCADの比較" width="100%">

### 05 AKATSUKI-V12

<img src="img/05.jpg" alt="AKATSUKI-V12 コンセプト画像" width="480">

<img src="assets/gallery/05.jpg" alt="AKATSUKI-V12 3D下書き(左)とCAD(右)" width="100%">

<img src="cars/05_akatsuki/compare_draft_vs_cad.png" alt="AKATSUKI-V12 下書きとCADの比較" width="100%">

### 06 PHANTOM-STRIDER

<img src="img/06.jpg" alt="PHANTOM-STRIDER コンセプト画像" width="480">

<img src="assets/gallery/06.jpg" alt="PHANTOM-STRIDER 3D下書き(左)とCAD(右)" width="100%">

<img src="cars/06_phantom_strider/compare_draft_vs_cad.png" alt="PHANTOM-STRIDER 下書きとCADの比較" width="100%">

### 07 IRON-RONIN 77

<img src="img/07.jpg" alt="IRON-RONIN 77 コンセプト画像" width="480">

<img src="assets/gallery/07.jpg" alt="IRON-RONIN 77 3D下書き(左)とCAD(右)" width="100%">

<img src="cars/07_iron_ronin/compare_draft_vs_cad.png" alt="IRON-RONIN 77 下書きとCADの比較" width="100%">

### 08 CHITIN-R

<img src="img/08.jpg" alt="CHITIN-R コンセプト画像" width="480">

<img src="assets/gallery/08.jpg" alt="CHITIN-R 3D下書き(左)とCAD(右)" width="100%">

<img src="cars/08_chitin_r/compare_draft_vs_cad.png" alt="CHITIN-R 下書きとCADの比較" width="100%">

### 09 NOMAD-BOX 4X4

<img src="img/09.jpg" alt="NOMAD-BOX 4X4 コンセプト画像" width="480">

<img src="assets/gallery/09.jpg" alt="NOMAD-BOX 4X4 3D下書き(左)とCAD(右)" width="100%">

<img src="cars/09_nomad_box/compare_draft_vs_cad.png" alt="NOMAD-BOX 4X4 下書きとCADの比較" width="100%">

### 10 SOLARIS-ZERO

<img src="img/10.jpg" alt="SOLARIS-ZERO コンセプト画像" width="480">

<img src="assets/gallery/10.jpg" alt="SOLARIS-ZERO 3D下書き(左)とCAD(右)" width="100%">

<img src="cars/10_solaris_zero/compare_draft_vs_cad.png" alt="SOLARIS-ZERO 下書きとCADの比較" width="100%">

## 🧰 ファイル形式

|ファイル|用途|
|---|---|
|`model.sc`|SolidCraft で編集できる設計データ|
|`model.json`|設計を再構築するパラメーターとコマンド|
|`model.step`|ほかのCADへ渡す形式|
|`model.stl`|印刷やビューアー向けのメッシュ|
|`model.glb`|ブラウザ向けの部品色つきモデル|
|`draft.glb`|CADの元にしたAI生成の3D下書き|
|`measurements.json`|CADの元にした下書きの外接箱・輪郭・断面データ|
|`checks.json`|閉じたソリッド、STLの水密性、IoU の検証結果|
|`parts.json`|部品一覧|

## 🚀 使い方

リポジトリ直下でガレージをローカルで起動します。

~~~sh
python -m http.server 8000 --bind 127.0.0.1
~~~

ブラウザで <http://127.0.0.1:8000/index.html> を開きます。`?car=NN&mode=wipe|side|overlay|cad&view=0-5` で、車両・表示・視点を指定したリンクにできます。

## ✅ 検証

全ファイルをマニフェストの SHA-256 で照合します。次の確認は各 `checks.json` も読み、無効ソリッド、ソリッド数の不一致、水密でないSTL、IoU 85% 未満のどれかがあると失敗します。

~~~sh
uv run scripts/validate.py
uv run scripts/lint_readme_polish.py --repo .
~~~

同じ確認をCIで push のたびに実行します。

## ⚠️ 既知の制限

- 部品どうしの干渉は検証していません。隣り合う部品に、わずかな重なりを持たせたものがあります。
- バンパー、フェンダー、ピラー、タイヤの溝は、下書きより角張って簡略化しています。
- IoU は投影した輪郭の重なりだけを比べます。内部構造や製造適性は評価していません。
- コンセプト画像と3D下書きはAIで生成したもので、実在の車やブランドとは関係ありません。
- 01・03・05・09 の `model.glb` は、ほかの6台の約10倍の大きさで書き出されています。ガレージは全長を下書きに合わせて表示しますが、GLBを直接読み込む場合は縮尺を確認してください。

## 🔁 再構築

SolidCraft CLI 0.56 系を PATH に追加し、車両のフォルダ内で実行します。配布ファイルを残すため、出力は別名にします。次の例は1台を再構築します。

~~~sh
cd cars/05_akatsuki
solidcraft-cli run model.json --save rebuilt.sc --out rebuilt.step --out rebuilt.stl
~~~

## 🗂️ リポジトリ構成

~~~text
index.html        3Dガレージ
vendor/           three.js と追加モジュール(MIT)
img/              コンセプトのサムネイル
cars/NN_name/     車両ごとのフォルダ
cars/manifest.json
scripts/          validate.py, lint_readme_polish.py
assets/readme/    ヘッダーとデモの画像
~~~

## 🤝 コントリビュート

Issue と Pull Request を歓迎します。[CONTRIBUTING.md](CONTRIBUTING.md) を参照してください。

## 📄 ライセンス

モデルとガレージは [MIT ライセンス](LICENSE) で配布します。three.js と追加モジュールは [上流のMIT表記](vendor/LICENSE) を維持しています。

[English README](README.md)

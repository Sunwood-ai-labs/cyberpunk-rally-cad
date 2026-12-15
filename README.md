# Cyberpunk Rally CAD

AIで作った3D下書きをもとに、サイバーパンク風ラリーカー10台をSolidCraftで部品別のソリッドに組み直しました。全2,043ソリッド。形状を編集するには SC、ほかのCADに渡すには STEP、メッシュには STL、ブラウザで見るには GLB を選んでください。

Ten fictional cyberpunk rally cars rebuilt part by part as SolidCraft solids from AI-generated 3D drafts. The collection contains 2,043 solids. Choose SC for editing, STEP for CAD interchange, STL for meshes or GLB for viewing.

![3D garage / 3Dガレージ](docs/garage.png)

## 3Dガレージ / Garage

リポジトリ直下で次のコマンドを実行し、ブラウザで <http://127.0.0.1:8000/index.html> を開きます。「下書きとCAD」の境界線をドラッグすると、同じ視点で下書きとCADを見比べられます。「並べて」「重ねる」「CADのみ」、6方向の視点、ワイヤー、部品色、断面にも切り替えられます。キーボードは ← → で車、1〜4 で表示、V で視点を切り替えます。

Run this from the repository root and open the link above. Drag the divider to compare the draft and the CAD from the same viewpoint. Side by side, overlay, CAD only, six viewpoints, wireframe, per-part colours and an X section are available. Keys: left/right for cars, 1 to 4 for modes, V for viewpoints.

~~~sh
python -m http.server 8000 --bind 127.0.0.1
~~~

## 車両一覧 / Models

寸法はSTEPの外接箱の幅・高さ・奥行きです(mm)。IoUは下書きとCADの投影輪郭の重なりを、上面・側面・正面の順に示します(100%で完全一致)。内部構造や製造適性の評価は含みません。

Dimensions are STEP bounding-box extents in millimetres. IoU is silhouette intersection over union in top, side and front views. It does not assess internal geometry or manufacturability.

|車両 / Vehicle|コンセプト / Concept|ソリッド / Solids|X × Y × Z (mm)|IoU 上・側・前 / Top, side, front|ファイル / Files|
|---|---|---:|---|---|---|
|01 KAGERO-86|Neo-Tokyo Group B Wedge Hatchback|169|109.0 × 75.6 × 198.1|96.6% / 97.1% / 93.8%|[sc](cars/01_kagero86/model.sc) · [json](cars/01_kagero86/model.json) · [step](cars/01_kagero86/model.step) · [stl](cars/01_kagero86/model.stl) · [glb](cars/01_kagero86/model.glb) · [PNG](cars/01_kagero86/compare_draft_vs_cad.png)|
|02 SAND-VIPER X|Nomad Exo-Frame Baja Buggy|242|109.5 × 105.7 × 198.0|92.6% / 90.5% / 93.8%|[sc](cars/02_sand_viper/model.sc) · [json](cars/02_sand_viper/model.json) · [step](cars/02_sand_viper/model.step) · [stl](cars/02_sand_viper/model.stl) · [glb](cars/02_sand_viper/model.glb) · [PNG](cars/02_sand_viper/compare_draft_vs_cad.png)|
|03 MAME-GT9|Shibuya Micro Kei-Car Rally|253|115.3 × 111.4 × 198.5|95.8% / 96.5% / 94.1%|[sc](cars/03_mame_gt9/model.sc) · [json](cars/03_mame_gt9/model.json) · [step](cars/03_mame_gt9/model.step) · [stl](cars/03_mame_gt9/model.stl) · [glb](cars/03_mame_gt9/model.glb) · [PNG](cars/03_mame_gt9/compare_draft_vs_cad.png)|
|04 FROST-HUSKY 6X6|Siberian Arctic 6-Wheel Rally Coupe|322|99.0 × 96.6 × 199.5|95.6% / 95.0% / 91.3%|[sc](cars/04_frost_husky/model.sc) · [json](cars/04_frost_husky/model.json) · [step](cars/04_frost_husky/model.step) · [stl](cars/04_frost_husky/model.stl) · [glb](cars/04_frost_husky/model.glb) · [PNG](cars/04_frost_husky/compare_draft_vs_cad.png)|
|05 AKATSUKI-V12|Neo-Osaka Kaido Cyber Rally Coupe|168|101.8 × 71.6 × 197.5|96.2% / 94.2% / 92.2%|[sc](cars/05_akatsuki/model.sc) · [json](cars/05_akatsuki/model.json) · [step](cars/05_akatsuki/model.step) · [stl](cars/05_akatsuki/model.stl) · [glb](cars/05_akatsuki/model.glb) · [PNG](cars/05_akatsuki/compare_draft_vs_cad.png)|
|06 PHANTOM-STRIDER|Stealth Faceted Active-Aero Rally|157|105.0 × 63.1 × 199.6|95.8% / 97.1% / 96.1%|[sc](cars/06_phantom_strider/model.sc) · [json](cars/06_phantom_strider/model.json) · [step](cars/06_phantom_strider/model.step) · [stl](cars/06_phantom_strider/model.stl) · [glb](cars/06_phantom_strider/model.glb) · [PNG](cars/06_phantom_strider/compare_draft_vs_cad.png)|
|07 IRON-RONIN 77|Cyber-Muscle Fastback Off-Road Rally|158|98.5 × 85.7 × 198.5|95.9% / 94.6% / 93.7%|[sc](cars/07_iron_ronin/model.sc) · [json](cars/07_iron_ronin/model.json) · [step](cars/07_iron_ronin/model.step) · [stl](cars/07_iron_ronin/model.stl) · [glb](cars/07_iron_ronin/model.glb) · [PNG](cars/07_iron_ronin/compare_draft_vs_cad.png)|
|08 CHITIN-R|Biopunk Neo-Organic Aero Rally Prototype|241|122.1 × 84.8 × 199.3|95.2% / 96.7% / 94.5%|[sc](cars/08_chitin_r/model.sc) · [json](cars/08_chitin_r/model.json) · [step](cars/08_chitin_r/model.step) · [stl](cars/08_chitin_r/model.stl) · [glb](cars/08_chitin_r/model.glb) · [PNG](cars/08_chitin_r/compare_draft_vs_cad.png)|
|09 NOMAD-BOX 4X4|Cyberpunk Dakar Raid Rally Van|190|103.0 × 112.5 × 198.9|95.6% / 93.0% / 93.1%|[sc](cars/09_nomad_box/model.sc) · [json](cars/09_nomad_box/model.json) · [step](cars/09_nomad_box/model.step) · [stl](cars/09_nomad_box/model.stl) · [glb](cars/09_nomad_box/model.glb) · [PNG](cars/09_nomad_box/compare_draft_vs_cad.png)|
|10 SOLARIS-ZERO|Retro-Futuristic Wedge Stratos Cyber Rally|143|108.7 × 66.3 × 198.4|96.6% / 96.2% / 92.1%|[sc](cars/10_solaris_zero/model.sc) · [json](cars/10_solaris_zero/model.json) · [step](cars/10_solaris_zero/model.step) · [stl](cars/10_solaris_zero/model.stl) · [glb](cars/10_solaris_zero/model.glb) · [PNG](cars/10_solaris_zero/compare_draft_vs_cad.png)|

[全ファイルのSHA-256 / Manifest](cars/manifest.json)。各車のフォルダに checks.json(検証結果)、measurements.json(下書きの実測値)、parts.json(部品情報)、compare_draft_vs_cad.png(下書きとの比較)、cad_parts_and_overlay.png(部品と重ね合わせ)を入れています。

## 既知の制限 / Known limitations

- 部品間の干渉は検証していません。隣り合う部品には、わずかな重なりを持たせたものがあります。 Part-to-part interference is not verified, and some neighbouring parts overlap slightly on purpose.
- バンパー、フェンダー、ピラー、タイヤの溝は、下書きより角張って簡略化しています。 Bumpers, fenders, pillars and tyre tread are simpler and more angular than the drafts.
- 01・03・05・09 の model.glb は、ほかの6台の約10倍の大きさ(単位)で書き出されています。ガレージは全長を下書きに合わせて表示しますが、GLBを直接読み込む場合は縮尺を確認してください。 The model.glb files of 01, 03, 05 and 09 are exported at about ten times the scale of the other six. The garage rescales them to the draft length, so check the scale when you load a GLB yourself.
- コンセプト画像と3D下書きはAIで生成したもので、実在の車やブランドとは関係ありません。 The concept images and 3D drafts are AI generated and are not related to real cars or brands.

## 再構築 / Rebuild

SolidCraft CLI 0.56 系を PATH に追加し、対象車のディレクトリで実行します。配布ファイルを残すため、再出力には別名を使います。下は 05 の例です。

Put SolidCraft CLI 0.56 on PATH and run it inside a car directory. This example rebuilds 05 under separate output names.

~~~sh
cd cars/05_akatsuki
solidcraft-cli run model.json --save rebuilt.sc --out rebuilt.step --out rebuilt.stl
~~~

## ライセンス / License

モデルとビューアは [MIT](LICENSE) で配布します。Models and viewer are MIT licensed. Three.js and its addons retain their [upstream MIT notice](vendor/LICENSE).

# SketchUp Imparator

[![English](https://img.shields.io/badge/English-2563eb)](#english) [![Türkçe](https://img.shields.io/badge/T%C3%BCrk%C3%A7e-dc2626)](#turkce)

<a id="english"></a>
<details open>
<summary><strong>English</strong></summary>

Native SketchUp (`.skp`) importer for Blender. No proprietary SketchUp SDK, no
compiled bindings — parsing is done by the bundled [OpenSKP](https://github.com/iamahsanmehmood/openskp)
reader, so the add-on installs like any other Blender extension.

## Features

- **Real instancing.** Every component definition is imported once; every
  placement becomes an object that references that mesh. Origins, rotation and
  scale stay exactly as in SketchUp, and editing one definition updates all of
  its copies.
- **Clean geometry.** Faces are triangulated with `mapbox_earcut`, then
  coplanar triangles are merged into ngons (faces with holes keep their
  holes); flat shading is applied. Loose edges go to an `Edges` collection (you can hide/show it manually).
- **Small package.** The whole extension zip is ~1.3 MB: wheels
  (`defusedxml`, plus `mapbox_earcut` per platform/Python ABI - Blender
  installs only the matching one) and pure-Python parsing. `shapely`
  is optional upstream and is not bundled — install it yourself only if you
  need the overlapping-hole union path.
- **Baked UVs.** Texture coordinates arrive per-vertex from SketchUp, so one
  image repetition equals one SketchUp tile without any Mapping-node scaling.
- **Materials.** SketchUp materials, colours, transparency and colourized
  textures are rebuilt as Principled BSDF node trees. Images are packed into the
  .blend, nothing is left behind on disk.
- **Tags.** Every SketchUp tag becomes a collection under `SKP: <file>`, with
  the tag's hidden state carried over to viewport and render visibility.
- **Scenes.** SketchUp scenes import as Blender cameras (perspective and
  orthographic), including per-scene hidden tags.
- **Loose edges.** Standalone edges are imported as curve objects, including
  edge sets that belong to a definition that also has faces.
- **Reload.** Re-import a file in place while keeping object transforms,
  material assignments, supported modifiers and Smooth-by-Angle. With
  **Reload When Saved in SketchUp** on, the add-on polls the file every two
  seconds and re-imports it a moment after you save it there.
- **Proxy, purge and delete.** One-click bounding-box mode for heavy scenes,
  Deep Purge for leftover empties/collections, and a material purge that
  respects Fake User.

## Installation

### Blender extensions platform
1. Download the latest `sketchup_imparator-<version>.zip` from the releases page.
2. **Edit > Preferences > Get Extensions**, open the menu in the top right and
   choose **Install from Disk…**.
3. Pick the zip and enable **SketchUp Imparator**.
4. The `mapbox_earcut` wheels bundled in the zip are installed
   into the extension's local site-packages on first enable.

### Manual
Unzip into your extensions folder (`.../Blender/<version>/extensions/user_default/`)
or drop the zip into **Install from Disk**. Do not unzip the wheels by hand —
Blender resolves them for the running Python version.

## Usage

1. **File > Import > SketchUp (.skp)**.
2. Pick the file and press **Import Sketchup Scene**.
   - *Import Scene* — import SketchUp scenes as cameras.
   - *Use Existing Materials* — keep your edits when re-importing.
   - *Enable Smart PBR Materials* — glass/metal/water presets by material name.
   - *Import Standalone Edges* — import loose edges as curves.
   - *Import A Scene* — restrict camera import to one SketchUp scene.
3. The 3D View sidebar tab **Sketchup** holds reload, proxy, purge, delete and
   the global settings.

## Compatibility

- Blender **4.2+** (verified on 4.2, 5.2 and 5.3).
- Windows x64, macOS Apple Silicon and Linux x64. One extension zip serves
  all three: Blender installs only the `mapbox_earcut` wheel matching the
  running platform and Python ABI (cp311 = Blender 4.2-5.0, cp313 = 5.1+).
- SketchUp files up to and including 2025.x (whatever OpenSKP reads).

## How it works

```
.skp ── OpenSKP (_vendor/openskp) ──► InstancedScene
                                        ├── gltf_materials + textures
                                        ├── mesh_resources  (definition-local)
                                        ├── curve_resources (loose edges)
                                        └── node tree       (per-placement matrices)
                                             │
                                   skp_scene.py (Blender)
                                             │
                        meshes · curves · materials · collections · cameras
```

- OpenSKP converts the file to glTF conventions (Y-up, metres). The importer
  converts once with `(x, y, z) → (x, −z, y)` and maps node matrices with
  `B · M · B⁻¹`, so Blender stays Z-up and dimensions are real metres.
- One mesh datablock per definition variant; one object per placement.
- Empties are created only for nodes that have children and no geometry.

## Development

```bash
# build the extension zip (reads the version from blender_manifest.toml)
python3 build_addons.py            # -> dist/sketchup_imparator-<version>.zip

# validate the package
blender -b --command extension validate dist/sketchup_imparator-<version>.zip

# import smoke test (headless)
blender -b --factory-startup --python tests/import_smoke.py -- "/path/to/file.skp"
```

Layout:

| Path | Purpose |
| --- | --- |
| `sketchup_imparator/__init__.py` | add-on entry, operators, panels, reload |
| `sketchup_imparator/skp_scene.py` | SketchUp → Blender conversion |
| `sketchup_imparator/_vendor/openskp/` | vendored parser (MIT), unmodified upstream |
| `sketchup_imparator/shapely_fallback.py` | skips openskp's optional hole union |
| `sketchup_imparator/wheels/` | defusedxml + mapbox_earcut wheels |
| `blender_manifest.toml` | extension manifest, version source of truth |

## Licence

GPL-3.0-or-later. Bundled third-party components and their licences are listed
in [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).

## Credits

- **gurkanerol** — 2026 rewrite: OpenSKP backend, instancing, extension packaging.
- **Martijn Berger** — original `pyslapi` / importer.
- **Sanjay Mehta, Arindam Mondal, Peter Kirkham** — hierarchy, transform and
  C API contributions.
- **Ahsan Mehmood** — OpenSKP.

</details>

<a id="turkce"></a>
<details>
<summary><strong>Türkçe</strong></summary>

Blender için yerel SketchUp (`.skp`) içe aktarıcı. Tescilli SketchUp SDK'sı
yok, derlenmiş bağlamalar yok — ayrıştırma, paketteki
[OpenSKP](https://github.com/iamahsanmehmood/openskp) okuyucusuyla yapılır;
böylece eklenti diğer Blender uzantıları gibi kurulur.

## Özellikler

- **Gerçek instancing.** Her bileşen tanımı bir kez içe aktarılır; her
  yerleştirme o mesh'e başvuran bir nesne olur. Kökenler, dönüş ve ölçek
  SketchUp'taki ile birebir aynı kalır ve bir tanımı düzenlemek tüm
  kopyalarını günceller.
- **Temiz geometri.** Yüzler `mapbox_earcut` ile üçgenleştirilir, ardından
  eşdüzlemli üçgenler ngon'larda birleştirilir (delikli yüzler deliklerini
  korur); düz gölgelendirme uygulanır. Serbest kenarlar bir `Edges`
  koleksiyonuna gider (elle gizleyip gösterebilirsiniz).
- **Küçük paket.** Uzantı zip'inin tamamı ~1,3 MB: wheels
  (`defusedxml`, plus platforma/Python ABI'sine göre `mapbox_earcut` -
  Blender yalnızca eşleşeni kurar) ve salt Python ayrıştırma. `shapely`
  yukarı akışta isteğe bağlıdır ve pakete dahil değildir — çakışan delik
  birleştirme yoluna ihtiyacınız varsa kendiniz kurun.
- **Pişirilmiş UV'ler.** Doku koordinatları SketchUp'tan köşe başına gelir;
  böylece bir görüntü tekrarı, Mapping düğümü ölçeği olmadan bir SketchUp
  karosuna eşittir.
- **Malzemeler.** SketchUp malzemeleri, renkleri, saydamlığı ve
  renklendirilmiş dokular Principled BSDF düğüm ağaçları olarak yeniden
  kurulur. Görüntüler .blend'e paketlenir, diskte hiçbir şey kalmaz.
- **Etiketler.** Her SketchUp etiketi `SKP: <file>` altında bir koleksiyon
  olur; etiketin gizli durumu görünüm ve render görünürlüğüne taşınır.
- **Sahneler.** SketchUp sahneleri Blender kameraları (perspektif ve
  ortografik) olarak içe aktarılır; sahne başına gizli etiketler dahil.
- **Serbest kenarlar.** Bağımsız kenarlar eğri nesneleri olarak içe
  aktarılır; yüzleri de olan bir tanıma ait kenar kümeleri dahil.
- **Yeniden yükleme.** Bir dosyayı yerinde yeniden içe aktarın; nesne
  dönüşümlerini, malzeme atamalarını, desteklenen değiştiricileri ve
  Smooth-by-Angle ayarını koruyun. **SketchUp'ta Kaydedilince Yeniden
  Yükle** açıkken eklenti dosyayı iki saniyede bir yoklar ve orada
  kaydettiğiniz anda yeniden içe aktarır.
- **Proxy, temizleme ve silme.** Ağır sahneler için tek tıklamayla
  sınırlayıcı kutu modu, artık boşlara/koleksiyonlara Deep Purge ve
  Fake User'a saygılı malzeme temizliği.

## Kurulum

### Blender extensions platformu
1. Releases sayfasından en son `sketchup_imparator-<sürüm>.zip` dosyasını indirin.
2. **Edit > Preferences > Get Extensions**'a gidin, sağ üstteki menüyü açın ve
   **Install from Disk…**'i seçin.
3. Zip'i seçin ve **SketchUp Imparator**'u etkinleştirin.
4. Zip'teki `mapbox_earcut` wheels ilk etkinleştirmede uzantının yerel
   site-packages'ına kurulur.

### El ile
Zip'i uzantı klasörünüze (`.../Blender/<sürüm>/extensions/user_default/`)
açın veya zip'i **Install from Disk**'e bırakın. Wheels'leri elle açmayın —
Blender bunları çalışan Python sürümüne göre çözer.

## Kullanım

1. **File > Import > SketchUp (.skp)**.
2. Dosyayı seçin ve **Import Sketchup Scene**'e basın.
   - *Import Scene* — SketchUp sahnelerini kamera olarak içe aktarır.
   - *Use Existing Materials* — yeniden içe aktarırken düzenlemelerinizi korur.
   - *Enable Smart PBR Materials* — malzeme adına göre cam/metal/su hazır ayarları.
   - *Import Standalone Edges* — serbest kenarları eğri olarak içe aktarır.
   - *Import A Scene* — kamera içe aktarımını tek bir SketchUp sahnesiyle sınırlar.
3. 3D View yan çubuğundaki **Sketchup** sekmesinde yeniden yükleme, proxy,
   temizleme, silme ve genel ayarlar bulunur.

## Uyumluluk

- Blender **4.2+** (4.2, 5.2 ve 5.3'te doğrulandı).
- Windows x64, macOS Apple Silicon ve Linux x64. Tek uzantı zip'i üçünün de
  işini görür: Blender yalnızca çalışan platforma ve Python ABI'sine
  (cp311 = Blender 4.2-5.0, cp313 = 5.1+) eşleşen `mapbox_earcut`
  wheel'ini kurar.
- 2025.x'e kadar (OpenSKP'nin okuduğu her şey) SketchUp dosyaları.

## Nasıl çalışır

```
.skp ── OpenSKP (_vendor/openskp) ──► InstancedScene
                                        ├── gltf_materials + textures
                                        ├── mesh_resources  (definition-local)
                                        ├── curve_resources (loose edges)
                                        └── node tree       (per-placement matrices)
                                             │
                                    skp_scene.py (Blender)
                                             │
                        meshes · curves · materials · collections · cameras
```

- OpenSKP dosyayı glTF kurallarına (Y-up, metre) dönüştürür. İçe aktarıcı
  tek dönüşümü `(x, y, z) → (x, −z, y)` ile yapar ve düğüm matrislerini
  `B · M · B⁻¹` ile eşler; böylece Blender Z-up kalır ve boyutlar gerçek
  metredir.
- Tanım varyantı başına bir mesh veri bloğu; yerleştirme başına bir nesne.
- Boşlar yalnızca çocukları olup geometrisi olmayan düğümler için oluşturulur.

## Geliştirme

```bash
# uzantı zip'ini oluştur (sürümü blender_manifest.toml'dan okur)
python3 build_addons.py            # -> dist/sketchup_imparator-<sürüm>.zip

# paketi doğrula
blender -b --command extension validate dist/sketchup_imparator-<sürüm>.zip

# içe aktarım duman testi (başsız)
blender -b --factory-startup --python tests/import_smoke.py -- "/path/to/file.skp"
```

Yerleşim:

| Yol | Amaç |
| --- | --- |
| `sketchup_imparator/__init__.py` | eklenti girişi, operatörler, paneller, yeniden yükleme |
| `sketchup_imparator/skp_scene.py` | SketchUp → Blender dönüşümü |
| `sketchup_imparator/_vendor/openskp/` | gömülü ayrıştırıcı (MIT), değiştirilmemiş yukarı akış |
| `sketchup_imparator/shapely_fallback.py` | openskp'nin isteğe bağlı delik birleştirmesini atlar |
| `sketchup_imparator/wheels/` | defusedxml + mapbox_earcut wheels |
| `blender_manifest.toml` | uzantı manifestosu, sürümün tek doğruluk kaynağı |

## Lisans

GPL-3.0-or-later. Paketteki üçüncü taraf bileşenler ve lisansları
[THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) içinde listelenmiştir.

## Kaynak

- **gurkanerol** — 2026 yeniden yazımı: OpenSKP backend'i, instancing,
  uzantı paketleme.
- **Martijn Berger** — özgün `pyslapi` / içe aktarıcı.
- **Sanjay Mehta, Arindam Mondal, Peter Kirkham** — hiyerarşi, dönüşüm ve
  C API katkıları.
- **Ahsan Mehmood** — OpenSKP.

</details>

# Assets

Everything was downloaded from Poly Haven (https://polyhaven.com) through its public API (`https://api.polyhaven.com`), without an account. The original downloads are kept unchanged in `assets_src/orig/` (not served); the page loads only the derived sets `assets/high/` and `assets/phone/`, which `assets_src/build.mjs` makes from them (see "Derived files").
All Poly Haven assets are released under **CC0 1.0** (public domain dedication, https://polyhaven.com/license): free to use, modify and redistribute, also commercially, no attribution required. Authors are listed anyway.

Original downloads: **33.4 MB** in 74 files (17 assets: 10 models, 5 materials, 2 panoramas). The only other downloads at run time are three.js r170 and its decoders from the jsDelivr CDN (MIT licence; the Basis Universal transcoder and the meshopt decoder that ship with three.js are Apache-2.0 and MIT).

## Models (glTF, 1k textures)

| Asset | Source page | Author(s) | Licence | Size | Files |
|---|---|---|---|---|---|
| Arm Chair 01 | https://polyhaven.com/a/ArmChair_01 | Kirill Sannikov | CC0 1.0 | 0.77 MB | 5 |
| Book Encyclopedia Set 01 | https://polyhaven.com/a/book_encyclopedia_set_01 | John Malcolm | CC0 1.0 | 3.26 MB | 8 |
| Ceramic Vase 01 | https://polyhaven.com/a/ceramic_vase_01 | James Ray Cock | CC0 1.0 | 0.42 MB | 5 |
| Fancy Picture Frame 01 | https://polyhaven.com/a/fancy_picture_frame_01 | Rob Tuytel, Rico Cilliers | CC0 1.0 | 0.74 MB | 8 |
| Pachira Aquatica 01 | https://polyhaven.com/a/pachira_aquatica_01 | Rob Tuytel, Rico Cilliers | CC0 1.0 | 5.14 MB | 8 |
| Potted Plant 04 | https://polyhaven.com/a/potted_plant_04 | James Ray Cock | CC0 1.0 | 2.12 MB | 5 |
| Side Table 01 | https://polyhaven.com/a/side_table_01 | James Ray Cock | CC0 1.0 | 0.51 MB | 5 |
| Tea Set 01 | https://polyhaven.com/a/tea_set_01 | James Ray Cock, Rico Cilliers, Jurita Burger | CC0 1.0 | 2.28 MB | 5 |
| Throw Pillows 01 | https://polyhaven.com/a/throw_pillows_01 | Serhii Khromov | CC0 1.0 | 1.19 MB | 5 |
| Vintage Wooden Drawer 01 | https://polyhaven.com/a/vintage_wooden_drawer_01 | James Ray Cock | CC0 1.0 | 2.09 MB | 5 |

## Materials (PBR texture sets)

| Asset | Source page | Author(s) | Licence | Size | Files |
|---|---|---|---|---|---|
| Beige Wall 001 — only the normal and roughness maps are used | https://polyhaven.com/a/beige_wall_001 | Dimitrios Savva, Rico Cilliers | CC0 1.0 | 0.30 MB | 2 |
| Cotton Jersey — only the normal and roughness maps are used | https://polyhaven.com/a/cotton_jersey | colormass, Rico Cilliers | CC0 1.0 | 1.54 MB | 2 |
| Curly Teddy Natural | https://polyhaven.com/a/curly_teddy_natural | colormass, Rico Cilliers | CC0 1.0 | 2.06 MB | 3 |
| Plywood | https://polyhaven.com/a/plywood | Rob Tuytel | CC0 1.0 | 2.26 MB | 3 |
| Wood Floor | https://polyhaven.com/a/wood_floor | Dimitrios Savva | CC0 1.0 | 3.93 MB | 3 |

## Panoramas

| Asset | Source page | Author(s) | Licence | Size | Files |
|---|---|---|---|---|---|
| Lythwood Room | https://polyhaven.com/a/lythwood_room | Greg Zaal | CC0 1.0 | 1.49 MB | 1 |
| Suburban Garden — tonemapped 8k JPG from the asset page, downscaled locally to 4096x2048 | https://polyhaven.com/a/suburban_garden | Dimitrios Savva, Jarod Guest | CC0 1.0 | 3.33 MB | 1 |

## Every original file

| File (under `assets_src/orig/`) | Asset | Size |
|---|---|---|
| `hdri/lythwood_room_1k.hdr` | lythwood_room | 1453 KB |
| `hdri/suburban_garden_4k.jpg` | suburban_garden | 3253 KB |
| `models/ArmChair_01/ArmChair_01.bin` | ArmChair_01 | 150 KB |
| `models/ArmChair_01/ArmChair_01_1k.gltf` | ArmChair_01 | 3 KB |
| `models/ArmChair_01/textures/Armchair_01_arm_1k.jpg` | ArmChair_01 | 135 KB |
| `models/ArmChair_01/textures/Armchair_01_diff_1k.jpg` | ArmChair_01 | 180 KB |
| `models/ArmChair_01/textures/Armchair_01_nor_gl_1k.jpg` | ArmChair_01 | 283 KB |
| `models/book_encyclopedia_set_01/book_encyclopedia_set_01.bin` | book_encyclopedia_set_01 | 2488 KB |
| `models/book_encyclopedia_set_01/book_encyclopedia_set_01_1k.gltf` | book_encyclopedia_set_01 | 54 KB |
| `models/book_encyclopedia_set_01/textures/book_encyclopedia_set_01_cover_arm_1k.jpg` | book_encyclopedia_set_01 | 186 KB |
| `models/book_encyclopedia_set_01/textures/book_encyclopedia_set_01_cover_diff_1k.jpg` | book_encyclopedia_set_01 | 124 KB |
| `models/book_encyclopedia_set_01/textures/book_encyclopedia_set_01_cover_nor_gl_1k.jpg` | book_encyclopedia_set_01 | 19 KB |
| `models/book_encyclopedia_set_01/textures/book_encyclopedia_set_01_paper_diff_1k.jpg` | book_encyclopedia_set_01 | 113 KB |
| `models/book_encyclopedia_set_01/textures/book_encyclopedia_set_01_paper_nor_gl_1k.jpg` | book_encyclopedia_set_01 | 189 KB |
| `models/book_encyclopedia_set_01/textures/book_encyclopedia_set_01_paper_roughness_1k.jpg` | book_encyclopedia_set_01 | 12 KB |
| `models/ceramic_vase_01/ceramic_vase_01.bin` | ceramic_vase_01 | 266 KB |
| `models/ceramic_vase_01/ceramic_vase_01_1k.gltf` | ceramic_vase_01 | 3 KB |
| `models/ceramic_vase_01/textures/ceramic_vase_01_arm_1k.jpg` | ceramic_vase_01 | 72 KB |
| `models/ceramic_vase_01/textures/ceramic_vase_01_diff_1k.jpg` | ceramic_vase_01 | 32 KB |
| `models/ceramic_vase_01/textures/ceramic_vase_01_nor_gl_1k.jpg` | ceramic_vase_01 | 36 KB |
| `models/fancy_picture_frame_01/fancy_picture_frame_01.bin` | fancy_picture_frame_01 | 25 KB |
| `models/fancy_picture_frame_01/fancy_picture_frame_01_1k.gltf` | fancy_picture_frame_01 | 5 KB |
| `models/fancy_picture_frame_01/textures/fancy_picture_frame_01_canvas_diff_1k.jpg` | fancy_picture_frame_01 | 98 KB |
| `models/fancy_picture_frame_01/textures/fancy_picture_frame_01_canvas_nor_gl_1k.jpg` | fancy_picture_frame_01 | 51 KB |
| `models/fancy_picture_frame_01/textures/fancy_picture_frame_01_canvas_rough_1k.jpg` | fancy_picture_frame_01 | 70 KB |
| `models/fancy_picture_frame_01/textures/fancy_picture_frame_01_diff_1k.jpg` | fancy_picture_frame_01 | 147 KB |
| `models/fancy_picture_frame_01/textures/fancy_picture_frame_01_nor_gl_1k.jpg` | fancy_picture_frame_01 | 211 KB |
| `models/fancy_picture_frame_01/textures/fancy_picture_frame_01_rough_1k.jpg` | fancy_picture_frame_01 | 117 KB |
| `models/pachira_aquatica_01/pachira_aquatica_01.bin` | pachira_aquatica_01 | 1989 KB |
| `models/pachira_aquatica_01/pachira_aquatica_01_1k.gltf` | pachira_aquatica_01 | 13 KB |
| `models/pachira_aquatica_01/textures/pachira_aquatica_01_bark_arm_1k.jpg` | pachira_aquatica_01 | 575 KB |
| `models/pachira_aquatica_01/textures/pachira_aquatica_01_bark_diff_1k.jpg` | pachira_aquatica_01 | 579 KB |
| `models/pachira_aquatica_01/textures/pachira_aquatica_01_bark_nor_gl_1k.jpg` | pachira_aquatica_01 | 707 KB |
| `models/pachira_aquatica_01/textures/pachira_aquatica_01_leaves_arm_1k.jpg` | pachira_aquatica_01 | 364 KB |
| `models/pachira_aquatica_01/textures/pachira_aquatica_01_leaves_diff_1k.jpg` | pachira_aquatica_01 | 313 KB |
| `models/pachira_aquatica_01/textures/pachira_aquatica_01_leaves_nor_gl_1k.jpg` | pachira_aquatica_01 | 479 KB |
| `models/potted_plant_04/potted_plant_04.bin` | potted_plant_04 | 236 KB |
| `models/potted_plant_04/potted_plant_04_1k.gltf` | potted_plant_04 | 7 KB |
| `models/potted_plant_04/textures/potted_plant_04_arm_1k.jpg` | potted_plant_04 | 467 KB |
| `models/potted_plant_04/textures/potted_plant_04_diff_1k.jpg` | potted_plant_04 | 564 KB |
| `models/potted_plant_04/textures/potted_plant_04_nor_gl_1k.jpg` | potted_plant_04 | 799 KB |
| `models/side_table_01/side_table_01.bin` | side_table_01 | 115 KB |
| `models/side_table_01/side_table_01_1k.gltf` | side_table_01 | 3 KB |
| `models/side_table_01/textures/side_table_01_arm_1k.jpg` | side_table_01 | 127 KB |
| `models/side_table_01/textures/side_table_01_diff_1k.jpg` | side_table_01 | 179 KB |
| `models/side_table_01/textures/side_table_01_nor_gl_1k.jpg` | side_table_01 | 70 KB |
| `models/tea_set_01/tea_set_01.bin` | tea_set_01 | 920 KB |
| `models/tea_set_01/tea_set_01_1k.gltf` | tea_set_01 | 15 KB |
| `models/tea_set_01/textures/tea_set_01_arm_1k.jpg` | tea_set_01 | 547 KB |
| `models/tea_set_01/textures/tea_set_01_diff_1k.jpg` | tea_set_01 | 498 KB |
| `models/tea_set_01/textures/tea_set_01_nor_gl_1k.jpg` | tea_set_01 | 250 KB |
| `models/throw_pillows_01/textures/throw_pillows_01_diff_1k.jpg` | throw_pillows_01 | 293 KB |
| `models/throw_pillows_01/textures/throw_pillows_01_nor_gl_1k.jpg` | throw_pillows_01 | 395 KB |
| `models/throw_pillows_01/textures/throw_pillows_01_rough_1k.jpg` | throw_pillows_01 | 331 KB |
| `models/throw_pillows_01/throw_pillows_01.bin` | throw_pillows_01 | 143 KB |
| `models/throw_pillows_01/throw_pillows_01_1k.gltf` | throw_pillows_01 | 4 KB |
| `models/vintage_wooden_drawer_01/textures/vintage_wooden_drawer_01_arm_1k.jpg` | vintage_wooden_drawer_01 | 670 KB |
| `models/vintage_wooden_drawer_01/textures/vintage_wooden_drawer_01_diff_1k.jpg` | vintage_wooden_drawer_01 | 643 KB |
| `models/vintage_wooden_drawer_01/textures/vintage_wooden_drawer_01_nor_gl_1k.jpg` | vintage_wooden_drawer_01 | 531 KB |
| `models/vintage_wooden_drawer_01/vintage_wooden_drawer_01.bin` | vintage_wooden_drawer_01 | 183 KB |
| `models/vintage_wooden_drawer_01/vintage_wooden_drawer_01_1k.gltf` | vintage_wooden_drawer_01 | 12 KB |
| `tex/beige_wall_001/nor.jpg` | beige_wall_001 | 150 KB |
| `tex/beige_wall_001/rough.jpg` | beige_wall_001 | 148 KB |
| `tex/cotton_jersey/nor.jpg` | cotton_jersey | 663 KB |
| `tex/cotton_jersey/rough.jpg` | cotton_jersey | 845 KB |
| `tex/curly_teddy_natural/diff.jpg` | curly_teddy_natural | 658 KB |
| `tex/curly_teddy_natural/nor.jpg` | curly_teddy_natural | 563 KB |
| `tex/curly_teddy_natural/rough.jpg` | curly_teddy_natural | 793 KB |
| `tex/plywood/diff.jpg` | plywood | 861 KB |
| `tex/plywood/nor.jpg` | plywood | 633 KB |
| `tex/plywood/rough.jpg` | plywood | 713 KB |
| `tex/wood_floor/diff.jpg` | wood_floor | 2914 KB |
| `tex/wood_floor/nor.jpg` | wood_floor | 413 KB |
| `tex/wood_floor/rough.jpg` | wood_floor | 515 KB |

## Derived files

All files in `assets/high/` and `assets/phone/` are derived from the Poly Haven originals above (CC0 1.0, unchanged licence; no other source material). They are rebuilt with:

```
cd assets_src && npm install && node build.mjs
```

`build.mjs` deletes and rewrites `assets/high/` and `assets/phone/` only, and writes `build_log.txt` and `build_report.json` (the tables below are taken from that report). Encoded textures are cached in `assets_src/.cache/` (first build about 40 s on an M1 Pro, later builds a few seconds). `node inspect.mjs` prints nodes, triangles and textures of the original models. `assets_src/test/` holds a stand-alone load check (`ktx2.html`, `run_test.cjs`).

Tools (local npm packages in `assets_src/node_modules`, nothing system-wide): `@gltf-transform/core`, `/extensions`, `/functions` 4.5.1 (MIT), `meshoptimizer` 0.22.0 (MIT), `sharp` 0.33.5 (Apache-2.0), `ktx2-encoder` 0.6.0 (MIT; the Basis Universal encoder compiled to WebAssembly, Apache-2.0).

What the build does:

- **Models**: one binary `.glb` per model. Nodes the page never shows are removed (16 of 20 books, 6 of 10 tea-set pieces, 3 of 4 pachira trees). Models used whole are flattened and joined into one mesh per material; models whose parts the page picks by name keep one named empty node per part with the mesh as its child. Vertices are welded; positions, normals and texture coordinates are quantized (`KHR_mesh_quantization`) and the buffers packed with `EXT_meshopt_compression`. **`high` keeps every triangle the page shows** (simplifying visibly flattened the pachira leaves and gave the cup a light rim). `phone` simplifies with meshoptimizer (allowed error as a fraction of the mesh radius: 0.0015 for things on the dresser, 0.004 for far furniture), except the hard-edged models (dresser, books, armchair, side table, picture frame), where simplification bevelled the edges and made them shine.
- **Textures** (inside the `.glb` as `KHR_texture_basisu`, and the standalone sets as `.ktx2`): resized with Lanczos to the size listed, encoded to KTX2 with a full mipmap chain. Colour: ETC1S, quality 215, sRGB. Roughness / AO-roughness-metal maps: ETC1S, quality 200, linear. Normal maps: UASTC level 2 with RDO 3.0 and Zstandard, linear. The colour map of the dresser in `high` is UASTC too (ETC1S blurred the wood grain of the largest object in the frame). Sizes: things on the dresser keep 1024 for colour and normals and 512 for the AO-roughness-metal map; far furniture keeps 1024 colour and 512 for the rest; `phone` halves every size except the colour map of the dresser, which stays 1024 (on a narrow screen the dresser fills the whole width, and at 512 its wood grain smeared). The standalone sets are flipped vertically at build time (GPU-compressed textures cannot be flipped in the browser). One book roughness map that is a single flat colour is replaced by a material factor.
- **Lighting panorama**: `high` is the original file; `phone` is a 512x256 downsample (decoded, 2x2 box average, written back as run-length Radiance `.hdr`).
- **Garden behind the window**: the page no longer loads the whole 4096x2048 panorama as a background. Only the part that can be seen through the window from any allowed camera position (plus about 3 degrees) is kept: a 1888x1744 crop at (532, 100) of `assets_src/orig/hdri/suburban_garden_4k.jpg`, saved as WebP (quality 86) for `high` and at half size, 944x872 (quality 82), for `phone`. The same crop numbers are in `index.html` (`SKY_CROP`), which maps the crop back to its place on the sphere.

| Set | Files | Bytes | Models | Standalone textures | Panoramas (lighting + garden) | Compressed textures | Texture megapixels | Texture memory on the GPU (8 bits per pixel, with mipmaps) | Triangles in models |
|---|---|---|---|---|---|---|---|---|---|
| `high` | 25 | 14210451 (14.21 MB) | 8.52 MB | 3.36 MB | 2.33 MB | 51 | 34.6 | about 46 MB | 100860 |
| `phone` | 25 | 4219534 (4.22 MB) | 2.83 MB | 0.85 MB | 0.54 MB | 51 | 9.4 | about 13 MB | 49998 |
| originals, as the page used them | 74 | 33445879 (33.45 MB) | 18.5 MB | 10.1 MB | 4.8 MB | 0 (54 JPG textures) | 57.7 (+ 8.4 garden panorama + 0.5 lighting panorama) | about 340 MB uncompressed (estimate: 4 bytes per pixel with mipmaps, including the cube map made from the garden panorama) | 100860 used of 224607 downloaded |

MB here and above means 1,000,000 bytes; KB means 1024 bytes. The page loads exactly one set: `assets/high/` with `?q=high`, `assets/phone/` with `?q=phone`. Besides these files it loads three.js r170 and, new in this build, its KTX2 loader, Basis Universal transcoder (`basis_transcoder.js` + `.wasm`) and meshopt decoder from the same CDN: about 0.51 MB in transfer in total (0.27 MB before).

### `assets/high/`

| File (under `assets/`) | Made from (under `assets_src/orig/`) | How | Size |
|---|---|---|---|
| `high/models/vintage_wooden_drawer_01.glb` | `models/vintage_wooden_drawer_01/` (.gltf + .bin + textures) | 5184 of 5184 triangles are shown by the page; all kept; textures: normal 1024, colour (UASTC) 1024, data 512 | 1662 KB |
| `high/models/potted_plant_04.glb` | `models/potted_plant_04/` (.gltf + .bin + textures) | 8929 of 8929 triangles are shown by the page; all kept; textures: normal 1024, colour 1024, data 512 | 1253 KB |
| `high/models/book_encyclopedia_set_01.glb` | `models/book_encyclopedia_set_01/` (.gltf + .bin + textures) | 13484 of 67306 triangles are shown by the page; all kept; textures: normal 1024, colour 1024, data 512, normal 1024, colour 1024 | 936 KB |
| `high/models/tea_set_01.glb` | `models/tea_set_01/` (.gltf + .bin + textures) | 19180 of 40296 triangles are shown by the page; all kept; textures: normal 1024, colour 1024, data 512 | 905 KB |
| `high/models/ArmChair_01.glb` | `models/ArmChair_01/` (.gltf + .bin + textures) | 5626 of 5626 triangles are shown by the page; all kept; textures: normal 512, colour 1024, data 512 | 584 KB |
| `high/models/throw_pillows_01.glb` | `models/throw_pillows_01/` (.gltf + .bin + textures) | 6362 of 6362 triangles are shown by the page; all kept; textures: normal 512, colour 1024, data 512 | 646 KB |
| `high/models/side_table_01.glb` | `models/side_table_01/` (.gltf + .bin + textures) | 2756 of 2756 triangles are shown by the page; all kept; textures: normal 512, colour 1024, data 512 | 401 KB |
| `high/models/ceramic_vase_01.glb` | `models/ceramic_vase_01/` (.gltf + .bin + textures) | 10296 of 10296 triangles are shown by the page; all kept; textures: normal 512, colour 512, data 512 | 247 KB |
| `high/models/fancy_picture_frame_01.glb` | `models/fancy_picture_frame_01/` (.gltf + .bin + textures) | 938 of 938 triangles are shown by the page; all kept; textures: normal 512, colour 1024, data 512, normal 512, colour 1024, data 512 | 665 KB |
| `high/models/pachira_aquatica_01.glb` | `models/pachira_aquatica_01/` (.gltf + .bin + textures) | 28105 of 76914 triangles are shown by the page; all kept; textures: normal 512, colour 512, data 512, normal 512, colour 1024, data 512 | 1026 KB |
| `high/tex/wood_floor/diff.ktx2` | `tex/wood_floor/diff.jpg` (2048x2048) | colour, ETC1S, resized to 2048x2048, flipped vertically, KTX2 with mipmaps | 760 KB |
| `high/tex/wood_floor/nor.ktx2` | `tex/wood_floor/nor.jpg` (1024x1024) | normal, UASTC, resized to 1024x1024, flipped vertically, KTX2 with mipmaps | 330 KB |
| `high/tex/wood_floor/rough.ktx2` | `tex/wood_floor/rough.jpg` (1024x1024) | data, ETC1S, resized to 1024x1024, flipped vertically, KTX2 with mipmaps | 171 KB |
| `high/tex/curly_teddy_natural/diff.ktx2` | `tex/curly_teddy_natural/diff.jpg` (1024x1009) | colour, ETC1S, resized to 512x512, flipped vertically, KTX2 with mipmaps | 73 KB |
| `high/tex/curly_teddy_natural/nor.ktx2` | `tex/curly_teddy_natural/nor.jpg` (1024x1009) | normal, UASTC, resized to 512x512, flipped vertically, KTX2 with mipmaps | 187 KB |
| `high/tex/curly_teddy_natural/rough.ktx2` | `tex/curly_teddy_natural/rough.jpg` (1024x1009) | data, ETC1S, resized to 512x512, flipped vertically, KTX2 with mipmaps | 71 KB |
| `high/tex/plywood/diff.ktx2` | `tex/plywood/diff.jpg` (1024x1024) | colour, ETC1S, resized to 1024x1024, flipped vertically, KTX2 with mipmaps | 220 KB |
| `high/tex/plywood/nor.ktx2` | `tex/plywood/nor.jpg` (1024x1024) | normal, UASTC, resized to 1024x1024, flipped vertically, KTX2 with mipmaps | 558 KB |
| `high/tex/plywood/rough.ktx2` | `tex/plywood/rough.jpg` (1024x1024) | data, ETC1S, resized to 1024x1024, flipped vertically, KTX2 with mipmaps | 190 KB |
| `high/tex/beige_wall_001/nor.ktx2` | `tex/beige_wall_001/nor.jpg` (1024x1024) | normal, UASTC, resized to 1024x1024, flipped vertically, KTX2 with mipmaps | 520 KB |
| `high/tex/beige_wall_001/rough.ktx2` | `tex/beige_wall_001/rough.jpg` (1024x1024) | data, ETC1S, resized to 512x512, flipped vertically, KTX2 with mipmaps | 56 KB |
| `high/tex/cotton_jersey/nor.ktx2` | `tex/cotton_jersey/nor.jpg` (1024x1025) | normal, UASTC, resized to 512x512, flipped vertically, KTX2 with mipmaps | 82 KB |
| `high/tex/cotton_jersey/rough.ktx2` | `tex/cotton_jersey/rough.jpg` (1024x1025) | data, ETC1S, resized to 512x512, flipped vertically, KTX2 with mipmaps | 63 KB |
| `high/hdri/lythwood_room.hdr` | `hdri/lythwood_room_1k.hdr` (1024x512) | copied unchanged | 1453 KB |
| `high/hdri/suburban_garden.webp` | `hdri/suburban_garden_4k.jpg` (4096x2048) | crop 1888x1744 at (532, 100), WebP quality 86 | 821 KB |

### `assets/phone/`

| File (under `assets/`) | Made from (under `assets_src/orig/`) | How | Size |
|---|---|---|---|
| `phone/models/vintage_wooden_drawer_01.glb` | `models/vintage_wooden_drawer_01/` (.gltf + .bin + textures) | 5184 of 5184 triangles are shown by the page; all kept; textures: normal 512, colour 1024, data 256 | 499 KB |
| `phone/models/potted_plant_04.glb` | `models/potted_plant_04/` (.gltf + .bin + textures) | 8929 of 8929 triangles are shown by the page; 6852 after simplification; textures: normal 512, colour 512, data 256 | 413 KB |
| `phone/models/book_encyclopedia_set_01.glb` | `models/book_encyclopedia_set_01/` (.gltf + .bin + textures) | 13484 of 67306 triangles are shown by the page; all kept; textures: normal 512, colour 512, data 256, normal 512, colour 512 | 399 KB |
| `phone/models/tea_set_01.glb` | `models/tea_set_01/` (.gltf + .bin + textures) | 19180 of 40296 triangles are shown by the page; 8578 after simplification; textures: normal 512, colour 512, data 256 | 316 KB |
| `phone/models/ArmChair_01.glb` | `models/ArmChair_01/` (.gltf + .bin + textures) | 5626 of 5626 triangles are shown by the page; all kept; textures: normal 256, colour 512, data 256 | 225 KB |
| `phone/models/throw_pillows_01.glb` | `models/throw_pillows_01/` (.gltf + .bin + textures) | 6362 of 6362 triangles are shown by the page; 1682 after simplification; textures: normal 256, colour 512, data 256 | 184 KB |
| `phone/models/side_table_01.glb` | `models/side_table_01/` (.gltf + .bin + textures) | 2756 of 2756 triangles are shown by the page; all kept; textures: normal 256, colour 512, data 256 | 157 KB |
| `phone/models/ceramic_vase_01.glb` | `models/ceramic_vase_01/` (.gltf + .bin + textures) | 10296 of 10296 triangles are shown by the page; 1909 after simplification; textures: normal 256, colour 256, data 256 | 76 KB |
| `phone/models/fancy_picture_frame_01.glb` | `models/fancy_picture_frame_01/` (.gltf + .bin + textures) | 938 of 938 triangles are shown by the page; all kept; textures: normal 256, colour 512, data 256, normal 256, colour 512, data 256 | 219 KB |
| `phone/models/pachira_aquatica_01.glb` | `models/pachira_aquatica_01/` (.gltf + .bin + textures) | 28105 of 76914 triangles are shown by the page; 2989 after simplification; textures: normal 256, colour 256, data 256, normal 256, colour 512, data 256 | 278 KB |
| `phone/tex/wood_floor/diff.ktx2` | `tex/wood_floor/diff.jpg` (2048x2048) | colour, ETC1S, resized to 1024x1024, flipped vertically, KTX2 with mipmaps | 201 KB |
| `phone/tex/wood_floor/nor.ktx2` | `tex/wood_floor/nor.jpg` (1024x1024) | normal, UASTC, resized to 512x512, flipped vertically, KTX2 with mipmaps | 72 KB |
| `phone/tex/wood_floor/rough.ktx2` | `tex/wood_floor/rough.jpg` (1024x1024) | data, ETC1S, resized to 512x512, flipped vertically, KTX2 with mipmaps | 54 KB |
| `phone/tex/curly_teddy_natural/diff.ktx2` | `tex/curly_teddy_natural/diff.jpg` (1024x1009) | colour, ETC1S, resized to 256x256, flipped vertically, KTX2 with mipmaps | 21 KB |
| `phone/tex/curly_teddy_natural/nor.ktx2` | `tex/curly_teddy_natural/nor.jpg` (1024x1009) | normal, UASTC, resized to 256x256, flipped vertically, KTX2 with mipmaps | 60 KB |
| `phone/tex/curly_teddy_natural/rough.ktx2` | `tex/curly_teddy_natural/rough.jpg` (1024x1009) | data, ETC1S, resized to 256x256, flipped vertically, KTX2 with mipmaps | 20 KB |
| `phone/tex/plywood/diff.ktx2` | `tex/plywood/diff.jpg` (1024x1024) | colour, ETC1S, resized to 512x512, flipped vertically, KTX2 with mipmaps | 71 KB |
| `phone/tex/plywood/nor.ktx2` | `tex/plywood/nor.jpg` (1024x1024) | normal, UASTC, resized to 512x512, flipped vertically, KTX2 with mipmaps | 120 KB |
| `phone/tex/plywood/rough.ktx2` | `tex/plywood/rough.jpg` (1024x1024) | data, ETC1S, resized to 512x512, flipped vertically, KTX2 with mipmaps | 61 KB |
| `phone/tex/beige_wall_001/nor.ktx2` | `tex/beige_wall_001/nor.jpg` (1024x1024) | normal, UASTC, resized to 512x512, flipped vertically, KTX2 with mipmaps | 111 KB |
| `phone/tex/beige_wall_001/rough.ktx2` | `tex/beige_wall_001/rough.jpg` (1024x1024) | data, ETC1S, resized to 256x256, flipped vertically, KTX2 with mipmaps | 14 KB |
| `phone/tex/cotton_jersey/nor.ktx2` | `tex/cotton_jersey/nor.jpg` (1024x1025) | normal, UASTC, resized to 256x256, flipped vertically, KTX2 with mipmaps | 12 KB |
| `phone/tex/cotton_jersey/rough.ktx2` | `tex/cotton_jersey/rough.jpg` (1024x1025) | data, ETC1S, resized to 256x256, flipped vertically, KTX2 with mipmaps | 15 KB |
| `phone/hdri/lythwood_room.hdr` | `hdri/lythwood_room_1k.hdr` (1024x512) | decoded, 2x2 box average to 512x256, written back as run-length Radiance .hdr | 371 KB |
| `phone/hdri/suburban_garden.webp` | `hdri/suburban_garden_4k.jpg` (4096x2048) | crop 1888x1744 at (532, 100), resized to 944x872, WebP quality 82 | 153 KB |

### Texture sizes inside the models

| Model | Texture | Kind | Original | `high` | `phone` |
|---|---|---|---|---|---|
| vintage_wooden_drawer_01 | `vintage_wooden_drawer_01_nor_gl_1k.jpg` | normal | 1024x1024, 531 KB | 1024 (UASTC), 678 KB | 512 (UASTC), 188 KB |
| vintage_wooden_drawer_01 | `vintage_wooden_drawer_01_diff_1k.jpg` | colour | 1024x1024, 643 KB | 1024 (UASTC), 843 KB | 1024 (ETC1S), 222 KB |
| vintage_wooden_drawer_01 | `vintage_wooden_drawer_01_arm_1k.jpg` | data | 1024x1024, 670 KB | 512 (ETC1S), 74 KB | 256 (ETC1S), 23 KB |
| potted_plant_04 | `potted_plant_04_nor_gl_1k.jpg` | normal | 1024x1024, 799 KB | 1024 (UASTC), 905 KB | 512 (UASTC), 245 KB |
| potted_plant_04 | `potted_plant_04_diff_1k.jpg` | colour | 1024x1024, 564 KB | 1024 (ETC1S), 196 KB | 512 (ETC1S), 75 KB |
| potted_plant_04 | `potted_plant_04_arm_1k.jpg` | data | 1024x1024, 467 KB | 512 (ETC1S), 62 KB | 256 (ETC1S), 19 KB |
| book_encyclopedia_set_01 | `book_encyclopedia_set_01_cover_nor_gl_1k.jpg` | normal | 1024x1024, 19 KB | 1024 (UASTC), 26 KB | 512 (UASTC), 11 KB |
| book_encyclopedia_set_01 | `book_encyclopedia_set_01_cover_diff_1k.jpg` | colour | 1024x1024, 124 KB | 1024 (ETC1S), 165 KB | 512 (ETC1S), 63 KB |
| book_encyclopedia_set_01 | `book_encyclopedia_set_01_cover_arm_1k.jpg` | data | 1024x1024, 186 KB | 512 (ETC1S), 65 KB | 256 (ETC1S), 19 KB |
| book_encyclopedia_set_01 | `book_encyclopedia_set_01_paper_nor_gl_1k.jpg` | normal | 1024x1024, 189 KB | 1024 (UASTC), 437 KB | 512 (UASTC), 129 KB |
| book_encyclopedia_set_01 | `book_encyclopedia_set_01_paper_diff_1k.jpg` | colour | 1024x1024, 113 KB | 1024 (ETC1S), 100 KB | 512 (ETC1S), 36 KB |
| tea_set_01 | `tea_set_01_nor_gl_1k.jpg` | normal | 1024x1024, 250 KB | 1024 (UASTC), 493 KB | 512 (UASTC), 147 KB |
| tea_set_01 | `tea_set_01_diff_1k.jpg` | colour | 1024x1024, 498 KB | 1024 (ETC1S), 186 KB | 512 (ETC1S), 64 KB |
| tea_set_01 | `tea_set_01_arm_1k.jpg` | data | 1024x1024, 547 KB | 512 (ETC1S), 62 KB | 256 (ETC1S), 20 KB |
| ArmChair_01 | `Armchair_01_nor_gl_1k.jpg` | normal | 1024x1024, 283 KB | 512 (UASTC), 244 KB | 256 (UASTC), 64 KB |
| ArmChair_01 | `Armchair_01_diff_1k.jpg` | colour | 1024x1024, 180 KB | 1024 (ETC1S), 205 KB | 512 (ETC1S), 71 KB |
| ArmChair_01 | `Armchair_01_arm_1k.jpg` | data | 1024x1024, 135 KB | 512 (ETC1S), 66 KB | 256 (ETC1S), 20 KB |
| throw_pillows_01 | `throw_pillows_01_nor_gl_1k.jpg` | normal | 1024x1024, 395 KB | 512 (UASTC), 268 KB | 256 (UASTC), 69 KB |
| throw_pillows_01 | `throw_pillows_01_diff_1k.jpg` | colour | 1024x1024, 293 KB | 1024 (ETC1S), 253 KB | 512 (ETC1S), 76 KB |
| throw_pillows_01 | `throw_pillows_01_rough_1k.jpg` | data | 1024x1024, 331 KB | 512 (ETC1S), 69 KB | 256 (ETC1S), 19 KB |
| side_table_01 | `side_table_01_nor_gl_1k.jpg` | normal | 1024x1024, 70 KB | 512 (UASTC), 98 KB | 256 (UASTC), 32 KB |
| side_table_01 | `side_table_01_diff_1k.jpg` | colour | 1024x1024, 179 KB | 1024 (ETC1S), 209 KB | 512 (ETC1S), 72 KB |
| side_table_01 | `side_table_01_arm_1k.jpg` | data | 1024x1024, 127 KB | 512 (ETC1S), 58 KB | 256 (ETC1S), 17 KB |
| ceramic_vase_01 | `ceramic_vase_01_nor_gl_1k.jpg` | normal | 1024x1024, 36 KB | 512 (UASTC), 111 KB | 256 (UASTC), 34 KB |
| ceramic_vase_01 | `ceramic_vase_01_diff_1k.jpg` | colour | 1024x1024, 32 KB | 512 (ETC1S), 10 KB | 256 (ETC1S), 3 KB |
| ceramic_vase_01 | `ceramic_vase_01_arm_1k.jpg` | data | 1024x1024, 72 KB | 512 (ETC1S), 34 KB | 256 (ETC1S), 12 KB |
| fancy_picture_frame_01 | `fancy_picture_frame_01_nor_gl_1k.jpg` | normal | 1024x1024, 211 KB | 512 (UASTC), 204 KB | 256 (UASTC), 54 KB |
| fancy_picture_frame_01 | `fancy_picture_frame_01_diff_1k.jpg` | colour | 1024x1024, 147 KB | 1024 (ETC1S), 146 KB | 512 (ETC1S), 55 KB |
| fancy_picture_frame_01 | `fancy_picture_frame_01_rough_1k.jpg` | data | 1024x1024, 117 KB | 512 (ETC1S), 45 KB | 256 (ETC1S), 13 KB |
| fancy_picture_frame_01 | `fancy_picture_frame_01_canvas_nor_gl_1k.jpg` | normal | 1024x1024, 51 KB | 512 (UASTC), 93 KB | 256 (UASTC), 26 KB |
| fancy_picture_frame_01 | `fancy_picture_frame_01_canvas_diff_1k.jpg` | colour | 1024x1024, 98 KB | 1024 (ETC1S), 145 KB | 512 (ETC1S), 54 KB |
| fancy_picture_frame_01 | `fancy_picture_frame_01_canvas_rough_1k.jpg` | data | 1024x1024, 70 KB | 512 (ETC1S), 18 KB | 256 (ETC1S), 4 KB |
| pachira_aquatica_01 | `pachira_aquatica_01_bark_nor_gl_1k.jpg` | normal | 1024x1024, 707 KB | 512 (UASTC), 229 KB | 256 (UASTC), 62 KB |
| pachira_aquatica_01 | `pachira_aquatica_01_bark_diff_1k.jpg` | colour | 1024x1024, 579 KB | 512 (ETC1S), 77 KB | 256 (ETC1S), 23 KB |
| pachira_aquatica_01 | `pachira_aquatica_01_bark_arm_1k.jpg` | data | 1024x1024, 575 KB | 512 (ETC1S), 66 KB | 256 (ETC1S), 20 KB |
| pachira_aquatica_01 | `pachira_aquatica_01_leaves_nor_gl_1k.jpg` | normal | 1024x1024, 479 KB | 512 (UASTC), 197 KB | 256 (UASTC), 57 KB |
| pachira_aquatica_01 | `pachira_aquatica_01_leaves_diff_1k.jpg` | colour | 1024x1024, 313 KB | 1024 (ETC1S), 135 KB | 512 (ETC1S), 52 KB |
| pachira_aquatica_01 | `pachira_aquatica_01_leaves_arm_1k.jpg` | data | 1024x1024, 364 KB | 512 (ETC1S), 41 KB | 256 (ETC1S), 13 KB |

## Decoder library kept next to the assets (`assets/lib/`)

The game unpacks the compressed textures (`.ktx2`, also inside the `.glb` models) with the Basis Universal transcoder. It is kept next to the assets instead of being fetched from the CDN at run time, so the textures do not depend on a second host. The two files are byte-for-byte the ones three.js r170 ships; they are data for the loader (`KTX2Loader` runs them in a worker) and were not modified.

| File (under `assets/`) | Source | Author | Licence | Size | SHA-256 |
|---|---|---|---|---|---|
| `lib/basis_transcoder.js` | https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/libs/basis/basis_transcoder.js | Binomial LLC (Basis Universal), packaged by three.js | Apache-2.0 (https://github.com/BinomialLLC/basis_universal/blob/master/LICENSE) | 57529 bytes (56 KB) | `8478b5b6d6b74e7d3082b89f6417321d8d1dc0307f2b30d4484bb11b441696a1` |
| `lib/basis_transcoder.wasm` | https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/libs/basis/basis_transcoder.wasm | Binomial LLC (Basis Universal), packaged by three.js | Apache-2.0 (same) | 527333 bytes (515 KB) | `6cf17dc889352c42e9acf8897107978d127005fe3386c36a0e3845e27967630a` |

Downloaded once with a generic client name (`asset-browser/1.0`). To update: take both files from the same folder of the three.js version the game imports, and raise the asset version constant in `index.html` (`ASSET_V`), which is appended to every asset address.

The other loaders still come from the CDN together with three.js r170 (MIT): `GLTFLoader`, `KTX2Loader`, `RGBELoader` and the meshopt decoder (`meshopt_decoder.module.js`, MIT).

In the game (not the test scene) the set is chosen once per session: `phone` for a coarse pointer or a screen narrower than 600 px, otherwise `high`; `?assets=high` or `?assets=phone` picks one by hand and `?assets=0` turns the loader off. The table `ASSETS` in `index.html` lists every file's id, kind, tier and size in both sets and must be kept in step with this folder.

## Not from a download

The cage, bedding, bowl and seeds, wheel, house, water bottle, window, curtains, large flower pot and both hamsters are built by code in `index.html`.
A ready hamster model was looked for first. The only ones downloadable without an account under a clear licence were low-poly cartoon models (CC-BY 3.0, poly.pizza), not usable for a realistic look, so none was downloaded.


---

# Furniture and props added for the game room (stage 2 set)

# Furniture and props for the game room: assets

Everything here was downloaded from Poly Haven (https://polyhaven.com) through its public API (`https://api.polyhaven.com`), without an account, by `assets_src/fetch.py`. All Poly Haven assets are released under **CC0 1.0** (https://polyhaven.com/license); the fetch script also looked for "CC0" on each asset page and recorded the result in `assets_src/orig/models/<id>/source.json`. Authors are listed although no attribution is required.

Original downloads (unchanged, not served): `assets_src/orig/models/`. Derived files (served): `assets/high/models/` and `assets/phone/models/`, made by `assets_src/build.mjs` from the rules in `assets_src/room.mjs`; `assets_src/check.mjs` verifies them and writes `fit.json` and `check.txt`. Each `.glb` is meshopt-compressed with KTX2 textures inside, is already in game units (about 7 per metre) and has its origin at the game anchor listed below, so the game only adds it to that anchor group.

## Sources

| Asset | Source page | Author(s) | Licence | Download (1k glTF) | Files |
|---|---|---|---|---|---|
| Sofa 01 | https://polyhaven.com/a/Sofa_01 | Kirill Sannikov | CC0 1.0 | 0.52 MB | 5 |
| Wooden Table 02 | https://polyhaven.com/a/wooden_table_02 | Serhii Khromov | CC0 1.0 | 0.49 MB | 5 |
| Painted Wooden Chair 01 | https://polyhaven.com/a/painted_wooden_chair_01 | Kuutti Siitonen | CC0 1.0 | 0.49 MB | 5 |
| Wooden Display Shelves 01 | https://polyhaven.com/a/wooden_display_shelves_01 | James Ray Cock | CC0 1.0 | 0.47 MB | 5 |
| Wicker Basket 02 | https://polyhaven.com/a/wicker_basket_02 | Kuutti Siitonen | CC0 1.0 | 3.06 MB | 5 |
| Wooden Table 03 | https://polyhaven.com/a/WoodenTable_03 | Gabriel Radić | CC0 1.0 | 0.64 MB | 5 |
| Modern Ceiling Lamp 01 | https://polyhaven.com/a/modern_ceiling_lamp_01 | James Ray Cock | CC0 1.0 | 0.44 MB | 5 |
| Desk Lamp Arm 01 | https://polyhaven.com/a/desk_lamp_arm_01 | Yann Kervran, Kuutti Siitonen | CC0 1.0 | 2.88 MB | 5 |
| Alarm Clock 01 | https://polyhaven.com/a/alarm_clock_01 | Yann Kervran, James Ray Cock | CC0 1.0 | 1.66 MB | 5 |
| Standing Picture Frame 02 | https://polyhaven.com/a/standing_picture_frame_02 | James Ray Cock | CC0 1.0 | 0.57 MB | 7 |
| Carved Wooden Elephant | https://polyhaven.com/a/carved_wooden_elephant | Greg Zaal | CC0 1.0 | 1.86 MB | 5 |
| Rubber Duck Toy | https://polyhaven.com/a/rubber_duck_toy | Plat251 | CC0 1.0 | 0.74 MB | 5 |
| Ukulele 01 | https://polyhaven.com/a/Ukulele_01 | Joseph Burgan | CC0 1.0 | 0.81 MB | 5 |
| Vintage Day Bed | https://polyhaven.com/a/vintage_day_bed | Aron Łyczek | CC0 1.0 | 2.43 MB | 5 |

Total original downloads: 17.04 MB in 14 assets.

## Derived files

| Model | Used as | high bytes | phone bytes | Triangles high / phone | Texture sizes high, px (in file order; the 1024 of a mid-size model is its colour map) | Megapixels high / phone | Draw calls |
|---|---|---|---|---|---|---|---|
| `Sofa_01.glb` | Диван | 1031632 (1007 KB) | 335388 (328 KB) | 3741 / 3741 | 1024, 1024, 512 | 2.36 / 0.59 | 1 |
| `wooden_table_02.glb` | Письменный стол | 868868 (849 KB) | 260756 (255 KB) | 196 / 196 | 1024, 1024, 512 | 2.36 / 0.59 | 1 |
| `painted_wooden_chair_01.glb` | Стул у стола | 439576 (429 KB) | 154308 (151 KB) | 724 / 724 | 512, 1024, 512 | 1.57 / 0.39 | 1 |
| `wooden_display_shelves_01.glb` | Стеллаж | 575692 (562 KB) | 224924 (220 KB) | 3174 / 3174 | 1024, 1024, 512 | 2.36 / 0.59 | 1 |
| `wicker_basket_02.glb` | Корзина у стеллажа | 779672 (761 KB) | 214784 (210 KB) | 17850 / 2219 | 512, 1024, 512 | 1.57 / 0.39 | 1 |
| `WoodenTable_03.glb` | Комод у передней стены | 874072 (854 KB) | 300052 (293 KB) | 2298 / 2298 | 1024, 1024, 512 | 2.36 / 0.59 | 1 |
| `modern_ceiling_lamp_01.glb` | Люстра | 312884 (306 KB) | 134964 (132 KB) | 5602 / 5602 | 512, 1024, 512 | 1.57 / 0.39 | 3 |
| `desk_lamp_arm_01.glb` | Настольная лампа | 730276 (713 KB) | 234712 (229 KB) | 24102 / 5174 | 512, 1024, 512 | 1.57 / 0.39 | 2 |
| `alarm_clock_01.glb` | Будильник на столе | 356548 (348 KB) | 152448 (149 KB) | 8985 / 4157 | 512, 512, 256 | 0.59 / 0.20 | 5 |
| `standing_picture_frame_02.glb` | Фото в рамке | 267660 (261 KB) | 114740 (112 KB) | 2986 / 2986 | 512, 512, 512, 256 | 0.85 / 0.26 | 3 |
| `carved_wooden_elephant.glb` | Слоник на полке | 331212 (323 KB) | 131212 (128 KB) | 2752 / 2752 | 512, 512, 256 | 0.59 / 0.20 | 1 |
| `rubber_duck_toy.glb` | Утёнок на стеллаже | 151144 (148 KB) | 89424 (87 KB) | 4288 / 4288 | 512, 512, 256 | 0.59 / 0.20 | 1 |
| `Ukulele_01.glb` | Укулеле на стене | 601260 (587 KB) | 204684 (200 KB) | 8912 / 2734 | 512, 1024, 512 | 1.57 / 0.39 | 1 |
| `vintage_day_bed.glb` | Диван, запасной вариант (в комнате не стоит) | 1389548 (1357 KB) | 393148 (384 KB) | 2715 / 2715 | 1024, 1024, 512 | 2.36 / 0.59 | 1 |
| **Total** | | **8710044** (8.71 MB) | **2945544** (2.95 MB) | 88325 / 42760 | | 22.3 / 5.8 | |

Without the spare sofa (`vintage_day_bed`, not placed in the room): high 7.32 MB, phone 2.55 MB.

## Fit (game units; from `check.txt`)

| Item | Model | Anchor (world) | Scale, units per model metre | Yaw | Box in the room: x, y, z | Collision rows it must fit | Result |
|---|---|---|---|---|---|---|---|
| Диван | `Sofa_01` | [-16,0,1.2] | 5.63 | 90° | -17.99..-14.34, 0.00..5.58, -3.22..5.62 | CIRCLES legs [-17.4,-3,0.25] [-14.6,-3,0.25] [-17.4,5.4,0.25] [-14.6,5.4,0.25] | passes: место [x -18..-14.2, z -3.25..5.65]: запас 0.01; ножки: 4 шт., смещение от центров кругов до 0.15, за край круга выступают на 0.02; шар (радиус 0.8) задевает модель не глубже 0.073, точка [-17.28,0.82,-2.70]; просвет под мебелью вне ножек 1.74 (нужно 1.7), самая низкая точка [-17.62,1.74,-0.73] |
| Письменный стол | `wooden_table_02` | [15.4,0,-2.2] | 7.82 / 7.3 / 7.3 | 90° | 12.82..17.98, 0.00..5.84, -6.64..2.24 | CIRCLES legs [13.4,-6,0.25] [17.4,-6,0.25] [13.4,1.6,0.25] [17.4,1.6,0.25] | passes: место [x 12.7..18, z -6.7..2.3]: запас 0.02; ножки: 4 шт., смещение от центров кругов до 0.02, за край круга выступают на 0.06; шар (радиус 0.8) задевает модель не глубже 0.099, точка [17.17,0.86,1.34]; просвет под мебелью вне ножек 5.29 (нужно 1.7), самая низкая точка [16.93,5.29,1.08] |
| Стул у стола | `painted_wooden_chair_01` | [11.8,0,-1.8] | 4.36 | 90° | 10.50..12.85, 0.00..4.17, -2.73..-0.85 | CIRCLES [11.8,-1.8,1.2] | passes: круг [11.8,-1.8,1.2]: у пола радиус 1.25, наибольший 1.51; шар задевает модель не глубже 0.09 |
| Стеллаж | `wooden_display_shelves_01` | [12.5,0,-9.2] | 4.05 | 90° | 9.62..13.98, 0.00..6.30, -9.92..-8.42 | RECTS [12.75,-9.2,3.25,0.8] | passes: прямоугольник [12.75,-9.2,3.25,0.8]: запас 0.02 |
| Корзина у стеллажа | `wicker_basket_02` | [15.05,0,-9.2] | 5.4 | 0° | 14.11..15.99, 0.00..1.08, -9.89..-8.51 | RECTS [12.75,-9.2,3.25,0.8] | passes: прямоугольник [12.75,-9.2,3.25,0.8]: запас 0.01 |
| Комод у передней стены | `WoodenTable_03` | [13,0,12.95] | 3.5 | 180° | 10.68..15.32, 0.00..2.90, 11.91..13.92 | RECTS [13,12.95,2.5,1.05] | passes: прямоугольник [13,12.95,2.5,1.05]: запас 0.01 |
| Люстра | `modern_ceiling_lamp_01` | [0,16,1] | 5.5 | 0° | -1.19..1.19, 10.77..16.00, -0.19..2.19 | none (stands on furniture or hangs) | passes:  |
| Настольная лампа | `desk_lamp_arm_01` | [15.4,0,-2.2] | 4.4 | 0° | 16.16..17.04, 5.45..9.38, 0.80..3.50 | none (stands on furniture or hangs) | passes:  |
| Будильник на столе | `alarm_clock_01` | [16.3,0,-5.2] | 6 | -60° | 15.95..16.65, 5.84..6.88, -5.63..-4.78 | none (stands on furniture or hangs) | passes:  |
| Фото в рамке | `standing_picture_frame_02` | [11.4,0,12.9] | 6 | 107° | 10.73..12.07, 2.90..4.50, 12.48..13.32 | none (stands on furniture or hangs) | passes:  |
| Слоник на полке | `carved_wooden_elephant` | [11.8,0,-9.15] | 9 | -70° | 11.45..12.15, 3.20..4.07, -9.58..-8.72 | none (stands on furniture or hangs) | passes:  |
| Утёнок на стеллаже | `rubber_duck_toy` | [13.2,0,-9.15] | 3.6 | 20° | 12.80..13.60, 6.30..7.33, -9.67..-8.63 | none (stands on furniture or hangs) | passes:  |
| Укулеле на стене | `Ukulele_01` | [15.2,8.2,-9.95] | 6 | 0° | 14.67..15.73, 8.20..11.36, -9.93..-9.63 | none (stands on furniture or hangs) | passes:  |
| Диван, запасной вариант (в комнате не стоит) | `vintage_day_bed` | [-16,0,1.2] | 4.44 | 90° | -17.93..-14.13, 0.00..5.80, -3.18..5.58 | CIRCLES legs [-17.4,-3,0.25] [-14.6,-3,0.25] [-17.4,5.4,0.25] [-14.6,5.4,0.25] | passes: место [x -18..-14.1, z -3.25..5.65]: запас 0.04; ножки: 4 шт., смещение от центров кругов до 0.18, за край круга выступают на 0.01; шар (радиус 0.8) задевает модель не глубже 0.028, точка [-14.33,0.82,-3.07]; просвет под мебелью вне ножек 1.90 (нужно 1.7), самая низкая точка [-14.24,1.90,4.75] |
| Комод (подготовленный): только для таблицы | `vintage_wooden_drawer_01` (prepared earlier) | placed by rule | 2 | 180° | 11.29..14.71, 0.00..2.18, 11.91..13.92 | RECTS [13,12.95,2.5,1.05] | passes: прямоугольник [13,12.95,2.5,1.05]: запас 0.01 |
| Дерево в горшке | `pachira_aquatica_01` (prepared earlier) | placed by rule | 3 | 40° | -16.06..-13.30, 0.00..5.71, -8.61..-5.86 | CIRCLES [-14.5,-7,1.1] | passes: круг [-14.5,-7,1.1]: у пола радиус 0.17, наибольший 1.80; шар задевает модель не глубже 0.00 |
| Ваза на комоде | `ceramic_vase_01` (prepared earlier) | placed by rule | 4.2 | 0° | 13.97..14.83, 2.90..4.59, 12.52..13.38 | none (stands on furniture or hangs) | passes:  |
| Картина | `fancy_picture_frame_01` (prepared earlier) | placed by rule | 5.6 | 0° | -10.09..-6.71, 7.60..10.20, -9.93..-9.82 | none (stands on furniture or hangs) | passes:  |
| Подушки на диване | `throw_pillows_01` (prepared earlier) | placed by rule | 4.2 | 90° | -17.05..-15.15, 3.25..5.14, -2.97..0.97 | none (stands on furniture or hangs) | passes:  |
| Цветок на подоконнике | `potted_plant_04` (prepared earlier) | placed by rule | 5 | 0° | 4.48..5.32, 8.25..9.59, -9.96..-9.04 | none (stands on furniture or hangs) | passes:  |
| Чашка на столе | `tea_set_01` (prepared earlier) | placed by rule | 6 | 0° | 13.95..14.85, 5.84..6.26, -1.06..-0.14 | none (stands on furniture or hangs) | passes:  |

Geometry edits made by the build: `Sofa_01`: cut boxes [[-0.085,-0.01,0.2,0.095,0.183,0.32],[-0.085,-0.01,-0.34,0.095,0.183,-0.22]] (model metres) legs below 0.105 m stretched 2.85 times; `vintage_day_bed`:  legs below 0.2 m stretched 1.9 times.

The viewer also uses, read-only through the link `assets_prev`, the sets prepared earlier for the test scene (`agents/v11/look/assets`, listed in `agents/v11/look/ASSETS.md`): the lighting panorama, the floor texture set and the models marked "prepared earlier" above.

## «Гонка на Луну» (game `surf`): photographs of the Earth and the Moon

Not from Poly Haven: three images made by NASA's Scientific Visualization Studio (SVS). Licence checked on the source pages on 2026-12-25: the SVS FAQ (https://science.nasa.gov/svs/svs-faq, linked from every SVS page) says "All of our content is in the public domain (unless otherwise noted), meaning that it is free to download, use, and redistribute for whatever purposes you see fit"; neither page carries a copyright note. NASA's media guidelines (https://www.nasa.gov/nasa-brand-center/images-and-media/) ask that NASA be acknowledged as the source and that no endorsement be implied; the NASA insignia is not used anywhere.

| Asset | Source page | Author(s) | Licence | Original file | Size |
|---|---|---|---|---|---|
| Earth with clouds, equirectangular ("Equirectangular Projected Earth for LARGEST", SVS 3615) | https://svs.gsfc.nasa.gov/3615 | NASA/Goddard Space Flight Center Scientific Visualization Studio (Greg Shirah); Blue Marble data courtesy of Reto Stöckli (NASA/GSFC) | public domain (NASA) | `flat_earth_Largest_still-0330.jpg` 8192x4096 (6.00 MB), `flat_earth03.jpg` 2048x1024 (0.52 MB) | 6.52 MB |
| Moon colour map ("CGI Moon Kit", SVS 4720; LROC WAC colour mosaic) | https://svs.gsfc.nasa.gov/4720 | NASA's Scientific Visualization Studio (Ernie Wright); data: Lunar Reconnaissance Orbiter camera team | public domain (NASA) | `lroc_color_poles_2k.tif` 2048x1024 | 3.34 MB |
| Moon elevation map (same kit; LOLA laser altimeter) | https://svs.gsfc.nasa.gov/4720 | NASA's Scientific Visualization Studio (Ernie Wright); data: LRO laser altimeter team | public domain (NASA) | `ldem_3_8bit.jpg` 1024x512 | 0.11 MB |

Derived files (made with `cwebp`, nothing else changed; rows `surf_earth`, `surf_moon`, `surf_moonh` of the table `ASSETS`, queue 3, game `surf`):

| File | Made from | How | Size |
|---|---|---|---|
| `high/surf/earth.webp` | `flat_earth_Largest_still-0330.jpg` | resized to 4096x2048, WebP quality 80 | 878336 (858 KB) |
| `high/surf/moon.webp` | `lroc_color_poles_2k.tif` | 2048x1024, WebP quality 82 | 282518 (276 KB) |
| `high/surf/moon_h.webp` | `ldem_3_8bit.jpg` | 1024x512, WebP quality 80 | 51994 (51 KB) |
| `phone/surf/earth.webp` | `flat_earth03.jpg` | 2048x1024, WebP quality 82 | 217106 (212 KB) |
| `phone/surf/moon.webp` | `lroc_color_poles_2k.tif` | resized to 1024x512, WebP quality 80 | 57148 (56 KB) |
| `phone/surf/moon_h.webp` | `ldem_3_8bit.jpg` | resized to 512x256, WebP quality 78 | 15448 (15 KB) |

Added by the game: high 1212848 bytes (1.16 MB), phone 289702 bytes (0.28 MB). Without these files (or from `file://`) the game draws its own Earth and Moon in code.
## Race skies (game files of the ball race, rows `race_sky_*`)

Five sky panoramas from Poly Haven, used as the sky dome of the race worlds and as the source of their reflections. Licence: **CC0 1.0** for every Poly Haven asset (https://polyhaven.com/license, read on the day of download; each asset page below shows the same licence). Downloaded without an account as the site's tonemapped 8k JPG: `https://dl.polyhaven.org/file/ph-assets/HDRIs/extra/Tonemapped%20JPG/<id>.jpg`; authors taken from `https://api.polyhaven.com/info/<id>`.
The originals are kept unchanged outside the served folder, in `assets_src/orig/hdri/` of the race-look sandbox (`agents/v12/s3/rlook/assets_src/`), next to the script that makes the game files (`bake_sky.sh`: the top 94 of 180 degrees, colour grade, the last degrees above the horizon faded into the haze colour of the world, WebP).

| Game file (`hdri/`) | World | Asset | Source page | Author(s) | Licence | Original | high (2048 x 536) | phone (1024 x 268) |
|---|---|---|---|---|---|---|---|---|
| `race_sky_day.webp` | toys | Kloofendal 48d Partly Cloudy (Pure Sky) | https://polyhaven.com/a/kloofendal_48d_partly_cloudy_puresky | Greg Zaal, Jarod Guest | CC0 1.0 | 22.16 MB | 133 KB | 37 KB |
| `race_sky_dusk.webp` | candy | Qwantani Dusk 2 (Pure Sky) | https://polyhaven.com/a/qwantani_dusk_2_puresky | Greg Zaal, Jarod Guest | CC0 1.0 | 23.27 MB | 66 KB | 8 KB |
| `race_sky_noon.webp` | beach | Sunflowers (Pure Sky) | https://polyhaven.com/a/sunflowers_puresky | Sergej Majboroda, Jarod Guest | CC0 1.0 | 19.59 MB | 137 KB | 38 KB |
| `race_sky_clear.webp` | snow | Drakensberg Solitary Mountain (Pure Sky) | https://polyhaven.com/a/drakensberg_solitary_mountain_puresky | Dimitrios Savva, Jarod Guest | CC0 1.0 | 18.87 MB | 35 KB | 6 KB |
| `race_sky_eve.webp` | garden | Evening Road 01 (Pure Sky) | https://polyhaven.com/a/evening_road_01_puresky | Sergej Majboroda, Jarod Guest | CC0 1.0 | 19.63 MB | 130 KB | 39 KB |

Totals are in the last line of this section and are rewritten by `tools/lk_assets.py` together with the byte sizes in the game's table of files.

Race skies total: 5 files per set; **high 501 KB, phone 128 KB** (budget per game: 5 MB and 1.5 MB).

## Drift worlds (game files of the drift game, rows `dr_*`)

Models, table surfaces and blurred room panoramas for the four home tracks. All are from Poly Haven, licence **CC0 1.0** (https://polyhaven.com/license), downloaded without an account as the 1k originals (panoramas: tonemapped JPG). Models were simplified and packed with meshopt, their textures and the surfaces converted to KTX2 (ETC1S); panoramas were blurred, colour graded and saved as WebP. Without these files the game draws its own things and backdrops in code.

| Game files | World | Asset | Source page | Author(s) |
|---|---|---|---|---|
| `models/dr_croissant.glb` | kitchen | Croissant | https://polyhaven.com/a/croissant | Greg Zaal, Dario Barresi |
| `models/dr_strawberry_chocolate_cake.glb` | kitchen | Strawberry Chocolate Cake | https://polyhaven.com/a/strawberry_chocolate_cake | Kuutti Siitonen |
| `models/dr_lemon.glb` | kitchen | Lemon | https://polyhaven.com/a/lemon | Kuutti Siitonen |
| `models/dr_jug.glb` | kitchen | Jug 01 | https://polyhaven.com/a/jug_01 | Kuutti Siitonen |
| `models/dr_wooden_spoon.glb` | kitchen | Wooden Spoon | https://polyhaven.com/a/wooden_spoon | Ronnie Barter |
| `models/dr_food_apple.glb` | kitchen | Food Apple 01 | https://polyhaven.com/a/food_apple_01 | Oliver Harries |
| `models/dr_stationery_supplies.glb` | desk | Stationery Supplies | https://polyhaven.com/a/stationery_supplies | Mateusz Sadek |
| `models/dr_vintage_stapler.glb` | desk | Vintage Stapler | https://polyhaven.com/a/vintage_stapler | Mateusz Sadek |
| `models/dr_measuring_tape.glb` | workbench | Measuring Tape 01 | https://polyhaven.com/a/measuring_tape_01 | Kuutti Siitonen |
| `models/dr_pliers.glb` | workbench | Pliers | https://polyhaven.com/a/pliers | PierreB3D |
| `models/dr_combination_wrench.glb` | workbench | Combination Wrench | https://polyhaven.com/a/combination_wrench | BKS |
| `models/dr_screwdriver.glb` | workbench | Screwdriver | https://polyhaven.com/a/screwdriver | PierreB3D |
| `models/dr_drill.glb` | workbench | Drill 01 | https://polyhaven.com/a/Drill_01 | Fernando Quinn |
| `models/dr_small_oil_can.glb` | workbench | Small Oil Can 01 | https://polyhaven.com/a/small_oil_can_01 | Raven van de Werken |
| `models/dr_spray_paint_bottles.glb` | workbench | Spray Paint Bottles 02 | https://polyhaven.com/a/spray_paint_bottles_02 | Riley Queen |
| `models/dr_wooden_hammer.glb` | workbench | Wooden Hammer 01 | https://polyhaven.com/a/wooden_hammer_01 | James Ray Cock |
| `models/dr_gamepad.glb` | living room | Gamepad | https://polyhaven.com/a/gamepad | Josh Dean |
| `tex/dr_oak/*` | kitchen | Oak Veneer 01 | https://polyhaven.com/a/oak_veneer_01 | Jenelle van Heerden |
| `tex/dr_maple/*` | desk | White Maple Veneer | https://polyhaven.com/a/white_maple_veneer | Jenelle van Heerden |
| `tex/dr_osb/*` | workbench | Oriented Strand Board | https://polyhaven.com/a/oriented_strand_board | Dimitrios Savva |
| `drift/room_kitchen.webp` | kitchen | Kiara Interior | https://polyhaven.com/a/kiara_interior | Greg Zaal |
| `drift/room_desk.webp` | desk | Relax Inn Seaview Suite | https://polyhaven.com/a/relax_inn_seaview_suite | Dario Barresi, Jenelle van Heerden |
| `drift/room_garage.webp` | workbench | Carpentry Shop 02 | https://polyhaven.com/a/carpentry_shop_02 | Greg Zaal |
| `drift/room_night.webp` | living room | Christmas Photo Studio 03 | https://polyhaven.com/a/christmas_photo_studio_03 | Sergej Majboroda |

Drift total: **high 4590033 bytes (4.38 MB), phone 1463908 bytes (1.40 MB)**; byte sizes of each file are in the game's table of files (rows `dr_*`).

## Sounds (`assets/snd/pack.mp3`)

One file, 500 967 bytes, 62.6 s, mono, 44.1 kHz, 72 kbit/s MP3 without metadata. It is fetched after the picture, only over HTTP; from disk, with `?assets=0` or when the file is missing the game synthesises the same sounds. Everything else the player hears (all other effects, every instrument and all the music) is synthesised by the code in the `SOUND` region and is original; no melody is taken from anywhere.

Licence of every recording: **CC0 1.0 / public domain dedication**, read in the licence field of the item itself on the day of download (archive.org: `licenseurl` = `http://creativecommons.org/publicdomain/zero/1.0/`; Wikimedia Commons: licence `CC0`). No account was used. Sites whose rules refuse automated agents (Freesound, BigSoundBank, OpenGameArt, Kenney) were not used.

| Slices in the pack | Original file | Source page | Author | Heard as |
|---|---|---|---|---|
| `bird` (4) | `merla.mp3`, a blackbird | https://archive.org/details/merla | Albert Murillo | birds outside the window by day |
| `serin` (2) | `gafarro.mp3`, a serin | https://archive.org/details/gafarro | Albert Murillo | birds outside the window by day |
| `L:cricket` | `grillos.flac` | https://archive.org/details/grillos-capilla-sant-jordi | Albert Murillo | evening and night |
| `cheer`, `L:crowd` | `aplausos.flac`, applause from balconies | https://archive.org/details/aplausosparalasanidad | Albert Murillo | `cheer`, loop `crowd` |
| `tick` (2) | `tictacrelojes.flac`, a watch | https://archive.org/details/tictacrelojes | Albert Murillo | wall clock at night |
| `L:rain` | `GotasParaguas.flac`, drops on an umbrella | https://archive.org/details/GotasParaguas | Albert Murillo | loop `rain` |
| `rustle` (6), `step` (6) | `pages01.wav`, paper | https://archive.org/details/Djt003-Graphite412FoleyAndProductionTools2 | graphite412 | digging, steps on bedding |
| `nibble` (4) | `crunch01.wav`, `scrape01.wav` | same page | graphite412 | eating |
| `wood` (5), `knock` | `taps01.wav`, `taps02.wav`, `knock01.wav` | same page | graphite412 | `click`, `pin`, `toyfall`, `door` |
| `bite` (3) | `snow.wav`, steps on snow | https://archive.org/details/Djt002-Graphite412FoleyAndProductionTools | graphite412 | `crunch` |
| `L:water` | `trickle.wav` | https://commons.wikimedia.org/wiki/File:363120_fractalstudios_water-trickle.wav | FractalStudios | loop `water` in games |
| `drip` (4) | `bubbling.opus` | https://commons.wikimedia.org/wiki/File:Toberbreedia_water_bubbling.opus | A.-K. D. | drinking |

Changes: cut, high- and low-pass filtered, faded, levelled; loud single drops in the four loops are softened. Exact times and filters are the table `CUTS` in `tools/snd_pack.js`, which builds the file: `node tools/snd_pack.js snd_src hamsters/assets/snd/pack.mp3`. It prints the table `SND_PACK` for `index.html`: after any change of the cuts paste it there. The 20 ms 2 kHz tone at 0.1 s is a mark: the game finds it to cancel the delay that each browser's MP3 decoder adds. The originals (144 MB) are not served; they are in `snd_src/` of the sound sandbox (`agents/v14/sound/`).

## Drift: bathroom, snowy yard, garden picnic

All from Poly Haven, licence **CC0 1.0** (https://polyhaven.com/license). Same processing as the other drift files: smaller textures, simplified geometry, compressed.

| File (in `high/` and `phone/`) | World | Original | Source page | Author |
|---|---|---|---|---|
| `models/dr_lambis_shell.glb` | bath | Lambis Shell | https://polyhaven.com/a/lambis_shell | Kuutti Siitonen |
| `models/dr_wooden_lantern.glb` | snow | Wooden Lantern 01 | https://polyhaven.com/a/wooden_lantern_01 | James Ray Cock |
| `models/dr_tree_stump.glb` | snow | Tree Stump 01 | https://polyhaven.com/a/tree_stump_01 | Rob Tuytel |
| `models/dr_modified_thermos.glb` | snow | Modified Thermos | https://polyhaven.com/a/modified_thermos | Alex Weber |
| `models/dr_garden_gnome.glb` | garden | Garden Gnome | https://polyhaven.com/a/garden_gnome | Bhargav Kubal |
| `models/dr_watering_can_metal.glb` | garden | Watering Can Metal 01 | https://polyhaven.com/a/watering_can_metal_01 | Charles Nderitu |
| `models/dr_planter_pot_clay.glb` | garden | Planter Pot Clay | https://polyhaven.com/a/planter_pot_clay | Amal Kumar |
| `tex/dr_terry/*` | bath | Terry Cloth | https://polyhaven.com/a/terry_cloth | colormass, Rico Cilliers |
| `tex/dr_snow/*` | snow | Snow 02 | https://polyhaven.com/a/snow_02 | Rob Tuytel |
| `tex/dr_grass/*` | garden | Leafy Grass (recoloured) | https://polyhaven.com/a/leafy_grass | Charlotte Baglioni |
| `drift/room_bath.webp` | bath | Bathroom (dark towels recoloured) | https://polyhaven.com/a/bathroom | Greg Zaal |
| `drift/room_snow.webp` | snow | Snowy Forest Path 01 | https://polyhaven.com/a/snowy_forest_path_01 | Oliksiy Yakovlyev |
| `drift/room_garden.webp` | garden | Symmetrical Garden 02 | https://polyhaven.com/a/symmetrical_garden_02 | Dimitrios Savva, Jarod Guest |

Total: **high 1975779 bytes (1.88 MB), phone 649812 bytes (0.62 MB)**. Everything else in these worlds (ducks, snowman, mittens, birds, mushrooms, grass, ladybirds, tiles, towels) is drawn by the code and original.

## Картинки миров дрифта — `phone/drift/t_<id трассы>.webp`
Свои: кадры этой же игры, снятые сверху программой `tools/drift_pics.js` (720×540, WebP). Чужого сверх того, что уже перечислено выше, в них нет. Новая трасса или мир поменялся — запустить программу ещё раз, список в игре (`ME_PICS`) она впишет сама.

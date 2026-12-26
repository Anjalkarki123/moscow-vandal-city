# Assets, sources and licences

Everything here is free. Nothing was purchased and no paid service is used. "Accuracy" says how far each item can be trusted as geography.

## Map data

| Item | Source | Licence | Accuracy |
|---|---|---|---|
| Building footprints, roads, paths, crossings, signals, stop signs, trees, business locations | [OpenStreetMap](https://www.openstreetmap.org/copyright), (c) OpenStreetMap contributors | ODbL 1.0 | Real. Positions, street centre lines and widths corrected with the laser scan and 2022 photo below |
| Terrain, building heights, roof shapes, tree heights | [USGS 3DEP](https://www.usgs.gov/3d-elevation-program) airborne laser scan, project ID_LatahLewisGaps_D25, published 2026 | Public domain | Real. Game roofs are a median 0.13 m from the scan, 96% within 1 m (1,198 buildings, `tools/campus/compare.py`); open ground 0.03 m |
| Map image, roof colours, street edges, parked cars in lots | Aerial Imagery of Moscow, Idaho 2022, [INSIDE Idaho service](https://insideidaho.org/arcgis/rest/services/imagery/moscow_2022/ImageServer). Credit: City of Moscow; Access Geographic, LLC | "Public data" in the service metadata, which warns that things may have changed since. Resampled here | Real, 2022. Later changes are not shown |
| Ground tint and tree detection, `aerial.jpg` | USGS / NAIP aerial imagery | Public domain | Real |
| Main Street parking layout and lane line | Read by hand from the city orthophoto | As above | Matches the photo by block; individual stalls are regular spacing |

## Models and animation

| Item | Source | Licence |
|---|---|---|
| AJ: base mesh, rig, mouth shapes and clothes | [MakeHuman](https://static.makehumancommunity.org/) base mesh and CC0 asset packs, used for the body, clothes and hands | CC0 |
| AJ: head, face, hair and expressions | [Microsoft Rocketbox avatar library](https://github.com/microsoft/Microsoft-Rocketbox), avatar Male_Adult_08, fitted to the body here (`tools/character/newhead.py`) | MIT |
| Eight townspeople | [Microsoft Rocketbox avatar library](https://github.com/microsoft/Microsoft-Rocketbox), converted and reduced here. Generic avatars, not real people of Moscow | MIT |
| Skin micro-detail | [Lee Perry-Smith head scan](https://github.com/mrdoob/three.js/tree/dev/examples/models/gltf/LeePerrySmith), Infinite-Realities | CC BY 3.0 |
| Punch, block, roll, hit, knockdown, drive, sit, talk and similar clips | [Quaternius Universal Animation Library](https://quaternius.com/packs/universalanimationlibrary.html), retargeted; guard, block, kick and get-up edited here | CC0 |
| Idle, walk, run | Xbot sample in the [three.js examples](https://github.com/mrdoob/three.js/tree/dev/examples/models/gltf), originally Mixamo | Adobe Mixamo terms: royalty-free inside a game, not for resale as separate animation files |
| Sports car body and all wheels, `car.glb`, `car_lite.glb` | [Car Concept, glTF Sample Assets](https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/CarConcept), Eric Chadwick, Darmstadt Graphics Group GmbH, 2024. Simplified and repainted; Khronos logos removed | CC BY 4.0 |
| Sedan, SUV and pickup bodies | Modelled for this game in `src/game/carbody.ts`. No real make | Original |
| Fire hydrant, litter bin, utility box, manhole cover | Poly Haven: [fire_hydrant](https://polyhaven.com/a/fire_hydrant), [metal_trash_can](https://polyhaven.com/a/metal_trash_can), [utility_box_01](https://polyhaven.com/a/utility_box_01), [water_manhole_cover](https://polyhaven.com/a/water_manhole_cover) | CC0 |
| Trees and leaves | [ez-tree](https://github.com/dgreenheck/ez-tree) 1.1.0 | MIT |
| Buildings, street signals, boxing ring, signs | Modelled for this game on the mapped footprints | Original |

## Textures and sky (Poly Haven, CC0)

[red_brick](https://polyhaven.com/a/red_brick), [red_brick_03](https://polyhaven.com/a/red_brick_03), [concrete_wall_008](https://polyhaven.com/a/concrete_wall_008), [asphalt_04](https://polyhaven.com/a/asphalt_04), [concrete_floor_worn_001](https://polyhaven.com/a/concrete_floor_worn_001), [leafy_grass](https://polyhaven.com/a/leafy_grass), [forest_leaves_02](https://polyhaven.com/a/forest_leaves_02), [clay_roof_tiles_02](https://polyhaven.com/a/clay_roof_tiles_02), [grey_roof_01](https://polyhaven.com/a/grey_roof_01), [red_brick_pavers](https://polyhaven.com/a/red_brick_pavers), [snow_02](https://polyhaven.com/a/snow_02), sky [kloppenheim_06_puresky](https://polyhaven.com/a/kloppenheim_06_puresky).

All sound is synthesised in code.

## Software

| Package | Licence | Use |
|---|---|---|
| [three.js](https://github.com/mrdoob/three.js) 0.187 | MIT | Rendering |
| [Rapier](https://github.com/dimforge/rapier) 0.21 | Apache-2.0 | Physics and vehicle controller |
| [postprocessing](https://github.com/pmndrs/postprocessing) 6.39 | Zlib | Image effects |
| [N8AO](https://github.com/N8python/n8ao) 2.1 | CC0 | Ambient occlusion |
| [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 2.0 | MIT | "Play on iPhone" code |
| [Vite](https://github.com/vitejs/vite), [TypeScript](https://github.com/microsoft/TypeScript) | MIT, Apache-2.0 | Build |
| [Electron](https://github.com/electron/electron), [electron-builder](https://github.com/electron-userland/electron-builder) | MIT | Windows executable |

## Projects evaluated and not shipped

| Project | Finding |
|---|---|
| [blosm](https://github.com/vvoovv/blosm) | Blender add-on; Blender is not installed. The game reads the same OpenStreetMap data directly |
| [mpfb2](https://github.com/makehumancommunity/mpfb2) | GPL Blender add-on; only its CC0 asset packs are used, not its code |
| [Meshroom](https://github.com/alicevision/Meshroom) | Useful for a face scan, but needs 40 or more overlapping photos of one session |
| [Sketchbook](https://github.com/swift502/Sketchbook) | MIT, archived, built on a different physics engine. Controller ideas studied; its car is a toy model |
| [recast-navigation-js](https://github.com/isaac-mason/recast-navigation-js) | MIT. Not needed yet: pedestrians follow the mapped sidewalks |
| [san_verde](https://github.com/ryanfitzpatrickio/san_verde) | No licence, so nothing was copied |
| DECA, EMOCA, MICA, Hair20K | Non-commercial or restricted licences, so not used |
| [Godot](https://github.com/godotengine/godot) | MIT. Would mean rewriting the game code |

## Reference only, not shipped

Wikimedia Commons photos of campus and [downtown Moscow](https://commons.wikimedia.org/wiki/Category:Downtown_Moscow,_Idaho), and the [Moscow Downtown Historic District nomination](https://npgallery.nps.gov/GetAsset/14475d32-190f-40a9-a973-ae205e5ead9c), were studied for proportions, as were published stadium articles for the Kibbie Dome end walls. No photo from them is in the game. AJ's own photos stayed on this computer and are not in the project or the executable as files.

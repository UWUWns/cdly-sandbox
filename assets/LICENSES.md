# Asset licenses — The City Don't Love You

Every third-party asset shipped in the game. Only CC0 1.0 assets are used. Runtime files live in assets/tex and are
built by tools/gfx_assets.py from the 1K source sets (resized, colour-graded, normal+roughness packed, leaf/grass cards
composited from the photo atlases). Map images in assets/map are generated from OpenStreetMap data by tools/make_map.py.

| Runtime file(s) | Source asset | Source URL | License | Added |
|---|---|---|---|---|
| asphalt.jpg, asphalt_nr.jpg | Poly Haven "Asphalt 02" (diffuse, normal GL, roughness) | https://polyhaven.com/a/asphalt_02 | CC0 1.0 | v0.5.2 |
| crete.jpg, crete_nr.jpg | Poly Haven "Cracked Concrete 02" (diffuse, normal GL, roughness) | https://polyhaven.com/a/cracked_concrete_02 | CC0 1.0 | v0.5.2 |
| walk.jpg | Poly Haven "Dirty Concrete" (diffuse) | https://polyhaven.com/a/dirty_concrete | CC0 1.0 | v0.5.2 |
| lawn2.jpg | Poly Haven "Leafy Grass" (diffuse) | https://polyhaven.com/a/leafy_grass | CC0 1.0 | v0.5.2 |
| grass.jpg | ambientCG Grass 004 (colour) | https://ambientcg.com/view?id=Grass004 | CC0 1.0 | v0.5.2 (re-graded) |
| dirt.jpg | ambientCG Ground 037 (colour) | https://ambientcg.com/view?id=Ground037 | CC0 1.0 | v0.5.2 |
| brick.jpg, brick_n.jpg | ambientCG Bricks 097 (colour, normal GL) | https://ambientcg.com/view?id=Bricks097 | CC0 1.0 | v0.5.2 |
| siding.jpg | ambientCG Wood Siding 009 (colour) | https://ambientcg.com/view?id=WoodSiding009 | CC0 1.0 | v0.5.2 |
| shingles.jpg | ambientCG Roofing Tiles 003 (colour) | https://ambientcg.com/view?id=RoofingTiles003 | CC0 1.0 | v0.5.2 |
| facade_brick.jpg | ambientCG Facade 018A (colour) | https://ambientcg.com/view?id=Facade018A | CC0 1.0 | v0.5.2 |
| facade_glass.jpg | ambientCG Facade 024A (colour) | https://ambientcg.com/view?id=Facade024A | CC0 1.0 | v0.5.2 |
| bark.jpg (left half) | ambientCG Bark 004 (colour) | https://ambientcg.com/view?id=Bark004 | CC0 1.0 | v0.5.2 |
| bark.jpg (right half) | ambientCG Bark 001 (colour) | https://ambientcg.com/view?id=Bark001 | CC0 1.0 | v0.5.2 |
| leaves.jpg / leaves_a.jpg (maple cell) | ambientCG Leaf Set 010 (colour, opacity) | https://ambientcg.com/view?id=LeafSet010 | CC0 1.0 | v0.5.2 |
| leaves.jpg / leaves_a.jpg (oak cell) | ambientCG Leaf Set 016 (colour, opacity) | https://ambientcg.com/view?id=LeafSet016 | CC0 1.0 | v0.5.2 |
| leaves.jpg / leaves_a.jpg (elm cell) | ambientCG Leaf Set 014 (colour, opacity) | https://ambientcg.com/view?id=LeafSet014 | CC0 1.0 | v0.5.2 |
| leaves.jpg / leaves_a.jpg (honey locust cell) | Poly Haven "Jacaranda Tree" leaf atlas (diffuse, alpha) | https://polyhaven.com/a/jacaranda_tree | CC0 1.0 | v0.5.2 |
| grasscards.jpg / grasscards_a.jpg | Poly Haven "Grass Medium 01" tuft atlas (diffuse, alpha, 2K) | https://polyhaven.com/a/grass_medium_01 | CC0 1.0 | v0.5.2 |

Retired in v0.5.2 (no longer shipped): Asphalt031, Concrete034 (ambientCG, CC0) and the unverified siding/shingles/facade
textures from before v0.5 — all replaced by the documented sets above.

Tree meshes, tree impostors, grass placement, sky, clouds, stars, fog, street-light pools, car paint and post-processing are
generated in code (no image assets). Map data (c) OpenStreetMap contributors, ODbL. Neighborhood boundaries: City of Detroit Open Data.

v0.5.8 vehicles: every car body, wheel, bumper, grille, mirror, light lens, plate and nameplate is original procedural geometry
generated in engine/src/cars.h at load time; no third-party car models are used, so no CC0 model attribution is needed.
Makes and models (Kessler, Arden, Marlow, Hollis, Rook, Bellmore, Dorsey) are fictional; nameplates are drawn with raylib's
built-in default font (zlib licence, part of raylib). Car-brand words in OSM dealership names are replaced with the fictional makes.
v0.5.7 world: data6 tiles are derived from OpenStreetMap (ODbL) and City of Detroit Open Data, re-packed as CDT5.

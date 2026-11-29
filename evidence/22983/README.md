# Issue #22983 — the picture of a metallic part, before and after

The design is the one in the issue: a 40 x 30 x 6 mm plate (a rectangle sketch on XY, extruded
6 mm) with two `appearance.assign` commands, one for the body (`#9ea4ac`) and one for the top
face (`#cc7a50`), both carrying a `pbr` block (metallic 1, roughness 0.4 and 0.1,
`dielectric_ior` 1.5).

The picture is the one the command draws:

    solidcraft-cli snapshot plate.json --out <file>.png --width 960 --height 600 --no-grid --no-axes

Both pictures are 960 x 600.

## Before (the pull request)

`snapshot` ignored the `pbr` block: the picture of the metallic plate was byte for byte the
picture of the same plate without the finish (both `13c3b001…`).

- sha256 `13c3b00153925e64c53572dbf4e495606e00558f89e04ef720ae9f7b89ae7cc1`
- top face (480, 270) `#be714a` · left side (370, 380) `#676b71` · right side (630, 385) `#62666b`

## After (the pull request)

The picture shows the finish: the copper face reads as the metal it is, lit by the studio. The
picture of a design without a finish is unchanged (`13c3b001…`, the same bytes as before).

- sha256 `252566b3026a284e01410c97beaf6091c6f14f5b445aef30619261e22ab704c7`
- top face (480, 270) `#955127` · left side (370, 380) `#696e74` · right side (630, 385) `#464a50`

The scripts that drew these pictures are the ones in the issue, released by their author under
CC0 1.0.

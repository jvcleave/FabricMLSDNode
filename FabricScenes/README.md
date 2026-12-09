# Fabric sample scenes

[`MLSDExample.fabric`](MLSDExample.fabric) is the user-authored direct-overlay
sample. It uses [`DubaiTestImage.jpg`](DubaiTestImage.jpg) as its Image Provider
source; [`MLSDExample.jpg`](MLSDExample.jpg) shows the scene and its output in
Fabric Editor.

[`MLSDGeoExample.fabric`](MLSDGeoExample.fabric) is the user-authored geometry
sample. It connects analysis `Lines` and `Size` to `M-LSD Positions`, sends
the endpoint pairs through **Stream from Array** (`Vector 3`) and **Points
Compose**, then draws them with **Geometry Compose** (`Primitive = Line`) and a
Mesh with a Color Material. [`MLSDGeoExample.jpg`](MLSDGeoExample.jpg) shows
the line output in the earlier Editor; the saved graph uses the current nodes.

Both scenes reference the included JPEG by a relative path. Keep the JPEG
beside the scenes when moving them. The geometry scene also contains an
disconnected Movie Provider from its authoring session with an empty file path.

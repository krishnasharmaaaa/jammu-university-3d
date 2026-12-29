# University of Jammu · Interactive campus

Explore the main campus in 3D and preview walks between departments. This independent project uses an approximate campus layout. Confirm entrances, closures and access with local signs.

![3D campus overview](campus-poster.webp)

## Explore the campus

Open the published GitHub Pages site in a browser with WebGL 2. Drag to rotate the campus, scroll or pinch to zoom, and select a building for a closer view. Choose **Department routes** to search for a start and destination. Select **Find walking route** to view the path in 3D when both locations are mapped. Use **Preview walk** to follow the route.

The route finder uses the shortest connection on the selected network. Some destinations share a building. The Google Maps options require an internet connection.

## Project files

- [Viewer](index.html), [route finder](routes.html) and [3D model](university-of-jammu-campus.glb)
- [Map sources and limitations](MAP-SOURCES.txt)
- Map geometry © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0
- [Three.js license](THREE-LICENSE.txt) and [Meshoptimizer license](MESHOPT-LICENSE.txt)

The site is static. Serve this directory over HTTP for local use. For GitHub Pages, publish the repository root from the main branch.

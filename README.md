# Sonar Volume Studio

Scientific 3D visualisation and interpretation of sediment sonar and geophysical data volumes.

[Launch Sonar Volume Studio](https://immotri.github.io/Sonar_Volume_Studio/) · [Online user guide](https://immotri.github.io/Sonar_Volume_Studio/readme.html)

## Version 2.0 — Scientific Edition

A standalone browser application. Download `index.html` and open it in a WebGL 2 capable browser (Chrome or Edge recommended, hardware acceleration enabled). Data processing is local.

## Features

- TIFF, JPEG and PNG image stacks; numerical NumPy (.npy) and raw binary volumes.
- GPU volume ray casting, orthographic and perspective cameras, trackball rotation and double-click rotation-centre picking.
- Independent X/Y/Z scaling, physical voxel spacing, cropping and opacity controls.
- Editable opacity transfer function and intensity histogram.
- Linked XY, XZ and YZ sections.
- GeoTIFF spatial metadata and native CRS coordinates; 3D point and polyline digitisation with CSV/WKT export.
- Isosurface extraction using marching tetrahedra and OBJ export.
- Self-contained SVS projects and resident GPU volume bricking.

## Limitations

WebGL 2 rendering requires verification on real GPU hardware. Resident GPU bricking is limited to eight bricks and a 512 MiB packed volume budget; true out-of-core streaming is not implemented. No CRS reprojection or direct MATLAB MAT import. Isosurface preview is wireframe. Original numerical NaNs are retained but GPU rendering maps them to minimum intensity. Colour-image intensity may not represent physical acoustic amplitude.

Use consistently scaled, spatially registered lossless depth slices or numerical amplitude volumes for scientific interpretation. Verify spatial metadata and results against source data.

No research datasets are included. No software license has been selected yet.

The hull model includes a JSON package with metadata and the corresponding 3D model. The [metadata](https://github.com/icarofonseca/dt_cv/blob/master/data/Hull.json) contains the identification tags, coordinate positions and links to the 3D files. The 3D models can be stored in two different formats: STL and glTF (Graphics Library Transmission Format). While STL supports only the geometry in tessellated form, glTF supports entire scenes with assemblies, colors, materials and lights. Both formats can be stored as binary or text. The glTF format uses two extensions: .gltf for text, which follows a JSON schema, and .glb for binary. We provide three sample files for the hull 3D model:
* [STL](https://github.com/icarofonseca/dt_cv/blob/master/data/hull.stl).
* [glTF as JSON](https://github.com/icarofonseca/dt_cv/blob/master/data/hull.gltf).
* [glTF as binary](https://github.com/icarofonseca/dt_cv/blob/master/data/hull.glb).

We must note that the glTF format takes the upwards direction of the 3D model as aligned with the y axis, i.e., y up. This is inconsistent with the dominant convention in naval architecture, z up, but can be adjusted by applying a rotation to the 3D model once it is imported to the visualization.

Previous: [[Ship Specification]] - Next: [[ISO 19848]]
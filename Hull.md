The digital boat representation consists in the JSON objects and the corresponding 3D model. The JSON header contains metadata and links to the 3D model files:
```
{
  "Package": {
    "Remarks": "High level description of the hull.",
    ...
  }
} 
```
The tags stored in the package data allows linking to the data schema. We expect that in the future these tags will enable automatic hierarchical organization of the data according to the suitable hierarchy, in this case VIS.

This application supports two file formats for 3D models, the STL and the glTF (Graphics Library Transmission Format). While the STL supports only the geometry in tessellated form, glTF supports entire scenes with assemblies, colors, materials and lights. Both formats can be stored as binary or text. The glTF format uses two extensions: .gltf for text, which follows a JSON schema, and .glb for binary. We provide three sample files for the hull 3D model:
* [STL](https://github.com/icarofonseca/dt_cv/blob/master/data/hull.stl).
* [glTF as JSON](https://github.com/icarofonseca/dt_cv/blob/master/data/hull.gltf).
* [glTF as binary](https://github.com/icarofonseca/dt_cv/blob/master/data/hull.glb).

We must note that the glTF format takes the upwards direction of the 3D model as aligned with the y axis, i.e., y up. This is inconsistent with the dominant convention in naval architecture, z up. This can be adjusted by applying a rotation to the 3D model once it is imported to the visualization, such as in the monitoring dashboard app.

[Previous](https://github.com/icarofonseca/dt_cv/wiki/Vessel-Information-System)/[Next](https://github.com/icarofonseca/dt_cv/wiki/ISO-19848)

This is a simple digital twin of a toy boat. The digital twin tracks the boat motion with a web camera to discover its position in 3 degrees of freedom: heave, surge and pitch. The digital twin is based on open standards which aim to support systematic development of digital twins of complex maritime systems while ensuring compatibility with a wide range of devices.

## App schema

### Data Content
In general, the content in a digital twin can be organized in four groups: digital representation of the asset, measured states from the asset, measured states from its operating environment and the simulations or analyses making use of such data. This example stores the digital representation of the asset and its measured states as JSON packages, with links to external files when necessary. The monitoring dashboard is provided as a web-application, which is also listed inside the digital twin data as a package with remarks and identification. No environment (i.e., water) data was necessary for the development. The [data schema](../blob/master/data/Schema.json) groups the packages according to their domain and following a flat hierarchy. This modular approach based on packages aims to enable gradual development of digital twins with flexibility for choice of different taxonomies.

### Vessel Information System
The data packages include tag that allow them to be mapped to different taxonomies. In this example we use the Vessel Information System (VIS) by DNV-GL to map asset data, i.e., representation and states. VIS follows an operational view and organizes the data primarily according to a functional hierarchy. The data packages in this example contain tags that allow them to be mapped to the exact functional leaf inside VIS. The final VIS hierarchy linking all the data packages is stored in a [JSON file](../blob/master/data/VIS.json). While VIS covers some monitoring systems for support of vessel operation, it doesn't model the various domains for the simulations that can be contained in a digital twin. Thus, we identify the web application for motion tracking with a [label](../blob/master/data/MotionTrackingApp.json), in this case `Motion response`. We expect to introduce new labels in future examples that will allow categorization of digital twin services, akin to a modern application store.

## Boat model

### Ship specification
The boat representation in this example includes two packages: a specification with general vessel dimensions and a 3D model of the toy boat hull. In this example the [specification](../blob/master/data/VesselSpecification.json) is used only to extract the model's draft and overall length, but it puts forward an early draft of how general ship data can be handled according to the standards used here.

### Hull
The hull model includes a JSON package with metadata and the corresponding 3D model. The [metadata](../blob/master/data/Hull.json) contains the identification tags, coordinate positions and links to the 3D files. The 3D models can be stored in two different formats: STL and glTF (Graphics Library Transmission Format). While STL supports only the geometry in tessellated form, glTF supports entire scenes with assemblies, colors, materials and lights. Both formats can be stored as binary or text. The glTF format uses two extensions: .gltf for text, which follows a JSON schema, and .glb for binary. We provide two sample files for the hull 3D model:
* [STL](../blob/master/data/3D/hull.stl)
* [GLB](../blob/master/data/3D/hull.glb)

We must note that the glTF format takes the upwards direction of the 3D model as aligned with the y axis, i.e., y up. This is inconsistent with the dominant convention in naval architecture, z up, but can be adjusted by applying a rotation to the 3D model once it is imported to the visualization.

## Boat motion states
The ISO 19848 (Ships and marine technology — Standard data for shipboard machinery and equipment) was used to model the boat positions in 3 DOF: surge, heave and pitch. The standard defines two types of packages: data channel list and time series data. The data channel list contains the metadata about the sensor setup. It describes the meaning and physical units of the variables being measured, the expected range of the values and their identification tags, among others. A time series data package stores a collection of readings extracted from the sensor setup. We provide one sample file of each package type:
* [MotionTrackingChannel](../blob/master/data/MotionTrackingChannel.json): the data channel description for the three measured positions.
* [DemoLog](../blob/master/data/DemoLog.json): the positions captured from a [video](../blob/master/data/demo.mp4) of the boat, stored in tabular form containing the time label and corresponding positions for that instant.

The ISO 19848 text specifies that regular measuring intervals are expected for consecutive sensor readings. This is not the case with this example, since the tracking algorithm converges at different intervals thorough the video depending on the number of iterations it requires to identify the boat on a given frame. In any case, the standard time series template was able to accommodate the variable time step without any modifications. A remark indicating this was added to the demo log itself.

## Web Applications
Once the positions are obtained from the video, they are used to feed different interfaces on the monitoring dashboard. A visualization created with [Three.js](https://threejs.org/) shows the boat position in a scene with the 3D model of the hull. A chart created with [ZingChart](https://www.zingchart.com/) shows the positions as time series. Some warnings are also displayed in case any of the positions surpasses the threshold ranges specified in the sensor metadata.

### Aquarium: Monitoring dashboard
The [monitoring application](https://icarofonseca.github.io/dt_cv/) receives a video showing the boat and extracts its positions in 3 DOF with the computer vision algorithm Camshift. You can access the source code [here](../blob/master/index.html). Three different modes are available in the application:
* Capture: processes the video captured by the camera plugged to the computer.
* Demo: plays a [video excerpt](../blob/master/data/demo.mp4) recorded from the aquarium setup and shows the corresponding boat positions stored in a [demo log](https://github.com/icarofonseca/dt_cv/blob/master/data/DemoLog.json). The purpose of this button is to illustrate the app functionality. It does not execute the Camshift algorithm, as the positions are already stored in the JSON file.
* Stream: fetches the video from a remote server connected to the aquarium setup. This functionality is currently working only on the Eduroam network at NTNU in Ålesund.

### Basin: Monitoring and control dashboard
The interface is used to monitor and control the model PSV. During an experiment, it shows a 3D visualization with ship motions and propulsion system parameters in real-time and also allows the user to define a setpoint for station keeping with the DP system. This interface proved very useful by allowing debugging and testing of the experimental setup. For example, it helped to identify if the model was drifting towards an undesired position out of the field of view of the motion tracking system and thus risking getting out of control by breaking the DP feedback loop. The situations could then be quickly addressed from the digital twin interface itself.

### Basin: Experiment replay


## Annex 1: streaming configuration
Read about the [[streaming configuration]].

## Annex 2: sensor log templates
Access the [[ISO 19848 templates]].

## References
Standards
* https://data.dnvgl.com/dnvgl-vis/
* https://www.khronos.org/gltf/
* https://www.3dsystems.com/quickparts/learning-center/what-is-stl-file
* https://www.iso.org/standard/66405.html
* https://www.iso.org/standard/66406.html

Motion tracking
* https://docs.opencv.org/master/dd/d00/tutorial_js_video_display.html
* https://docs.opencv.org/3.4/df/def/tutorial_js_meanshift.html

Water shader visualization
* https://github.com/jbouny/ocean
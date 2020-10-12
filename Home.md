This is an example of a simple digital twin toy boat. The digital twin tracks the boat motion with a web camera to discover its position in 3 degrees of freedom, heave, surge and pitch. Once the positions are extracted, they can be used to reproduce the motion in real-time in a simulation environment and other applications.

The digital twin is based on open standards that ensure a wide compatibility with a wide range of devices and aiming to support systematic development of digital twins for complex maritime applications.

GLTF is not linked to ISO automatically. It could be if there are very formalized rules that can be processed algorithmically.

1. Data schema
    1. [[Content packages]]
    2. [[Vessel Information System]]
2. Boat model
    1. [[Hull]]
3. Motion states
    1. [[ISO 19848]]
    2. [[Templates]]
4. Monitoring application
    1. [[Dashboard]]

The ISO 19848 document specifies that regular measuring intervals are expected for consecutive sensor readings. This was not the case with this example, since the tracking algorithm converges at different interval thorough the video streaming. In any case, the structure of the standard structure was able to accommodate the variable time step without any modifications.

### References
Standards
* https://data.dnvgl.com/dnvgl-vis/
* https://www.khronos.org/gltf/
* https://www.iso.org/standard/66405.html
* https://www.iso.org/standard/66406.html

Motion tracking
* https://docs.opencv.org/master/dd/d00/tutorial_js_video_display.html
* https://docs.opencv.org/3.4/df/def/tutorial_js_meanshift.html

Water shader visualization
* https://github.com/jbouny/ocean
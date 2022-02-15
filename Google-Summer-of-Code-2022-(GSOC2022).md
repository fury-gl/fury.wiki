## Introduction to FURY

FURY is a free and open source software library for scientific visualization and 3D animations. FURY contains many tools for visualizing a series of scientific data including graph and imaging data. FURY is participating in GSoC this year for the first time under the umbrella of the Python Software Foundation (PSF).

## How to become a part of FURY's Google Summer of Code 2022

GSoC is a program that allows everyone (students, professional, academic, etc...) to learn contributing to an open-source project while receiving a fellowship from Google, and mentorship from open-source software developers. For details about this year's GSoC, please refer to [this page](https://developers.google.com/open-source/gsoc/).

Before considering becoming part of the FURY GSoC, please read about our [expectations](https://wiki.python.org/moin/SummerOfCode/Expectations). 

All participants should have basic knowledge of computer graphics, scientific computing, and development in Python. For a comprehensive introduction to these topics, please refer to these 2 books:

- [Interactive Computer Graphics - 6th / 7th Edition](https://www.pearson.com/us/higher-education/product/Angel-Interactive-Computer-Graphics-A-Top-Down-Approach-with-Shader-Based-Open-GL-6th-Edition/9780132545235.html) by Edward Angel and Dave Shreiner
- [Effective Computation in Physics](http://shop.oreilly.com/product/0636920033424.do) by Katy Huff and Anthony Scopatz.

However, you should be already familiar with data analysis using Python and Numpy before applying.

Be happy to ask questions directly by choosing one of the following options:
- Subscribing to our [mailing list](https://mail.python.org/mailman3/lists/fury.python.org) and sending a message to fury@python.org
- [Opening a discussion](https://github.com/fury-gl/fury/discussions/new) and Select GSOC Request
- [Joining our discord community.](https://discord.gg/aXRZmmM)

### Getting Started

Potential candidates should follow all these steps before applying for the GSoC:

1. Take a look at the guidelines on [how to contribute to FURY](https://github.com/fury-gl/fury/blob/master/CONTRIBUTING.rst).
2. Go through the tutorials and examples on the website, make sure you're familiar with the library.
3. Run the tests. FURY has unit tests that are at about 90% coverage (amount of lines of code tested). Make sure you know how to run them, and if you've never done Python unit tests before you might want to read up on Pytest library.
4. Figure out how to run a single test! Running one test instead of all of them will speed up your workflow when you are writing your tests! (hint, it's in the contributing docs!)
5. Make your first contribution to FURY !!! Making a small enhancement/bugfix/documentation fix/etc to FURY is really important! It shows your understanding of the library and your Github knowledge. The fix does not need to be related to your proposal. We have and will continue adding some beginner-friendly issues in Github. You can see some of them [here](https://github.com/fury-gl/fury/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)

This is a requirement from the PSF; it can help you get some idea of how things would work during the GSoC.  


<h1 align="center"><u>Project Ideas (5) </u></h1> 

**Notice:** We want to provide the best mentoring to our students, **only 2 or 3 of these projects will be selected.** Not more! 

If you have any questions or if you want to contact a mentor:

- [open a new discussion](https://github.com/fury-gl/fury/discussions/new) with GSOC as a category.
- [join our discord community](https://discord.gg/aXRZmmM) and ask them to our GSOC channel.

Project 1. **GTLF Integration**
------------------------------------------------------------------------
     
**_Description_**:

glTF (GL Transmission Format) is a 3D file format that stores 3D model information in JSON format. The use of JSON minimizes both the size of 3D assets and the runtime processing needed to unpack and use those assets. It was adopted for the efficient transmission and loading of 3D scenes and models by applications. The file format specifications for glTF 2.0 are available [online](https://github.com/KhronosGroup/glTF/tree/main/specification/2.0) for reference. 
The candidate will be able to implement a smooth integration of this file format in FURY. The candidate will provide to the user an easy interaction with this file format to load/save/animate/replace effects and textures of the scene / 3D object. This is a great opportunity for candidates who are interested in the 3D models to become members and contributors to the FURY community.

<p align="center"><img width=25% src="https://github.com/KhronosGroup/glTF-Sample-Models/raw/master/2.0/AnimatedMorphSphere/screenshot/screenshot.gif"><img width=25% src="https://github.com/KhronosGroup/glTF-Sample-Models/raw/master/2.0/MultiUVTest/screenshot/screenshot.jpg"><img width=25% src="https://github.com/KhronosGroup/glTF-Sample-Models/raw/master/2.0/IridescentDishWithOlives/screenshot/screenshot.jpg">
</p>

Here are the different steps to achieve:

- Step 1: Compare existing tools and understand the different GLTF standard
- Step 2: Complete the full integration of GLTF
- Step 3: add animated GLTF
- Step 4: add tutorials and examples
    
**_Difficulty_**: Intermediate

**_Skills Required_**: Python, blender, 3D model

**_Time_**: Full Time

**_Potential Mentors_**:  (Serge Koudoro, TBD)


Project 2. **Keyframe animations in FURY**
------------------------------------------------------------------------

**Description**

Keyframe animation is a way to produce smooth animations by interpolating a scene based on a few key still states of objects. Such a technique have been used to quickly produce 2D and 3D animations of objects and to control the movement of the camera. It has also become popular in scripted game cutscenes and to produce simple animations for the web.

In this project, the student will develop a keyframe animation system for FURY. Such a system should have a public API with functionality to:
- play, pause and rewind a timeline;
- add and remove keyframes at a specific time for transformations of objects (or the camera) such as translation, scale, rotation, color, opacity, and other properties;
- linear and non-linear (eg. spline-based) interpolation;
- rotation interpolation based on quarternions and SLERP

The proposed system must get its inspirations from the web-animations API.

Expected steps for the project:

- Step 1: Understand how FURY works
- Step 2: Implement a basic timeline of events and keyframes, initially with linear interpolation
- Step 3: Implement the capabilities to play, pause and rewind the timeline
- Step 4: Allow the creation and removal of actors from the scene according to the keyframes
- Step 5: Implement non-linear interpolations, such as splines, bezier curves and/or ease-in/ease-out time transforms
- Step 6: Implement quaternion-based interpolation (SLERP)
- Step 7: Allow camera to be interpolated by the keyframe system
- Step 8: Tune the implementation for speed, preferentially using GLSL languate.
- Step 9 (Optional): Allow the definition (and visualization) of motion paths, such as those available in 3D editing tools (e.g., After Effects and Cinema4D)

Along the development process, the student will produce tests and documentation for the resulting code and API.

**_Difficulty_**: Medium-Advanced

**_Time_**: fulltime project

**_Skills Required_**: Python, FURY, Shader Language (preferentially: GLSL)

**_Potential Mentors_**: Filipi N. Silva, TBD

**_Related references and links_**:

Web-animation:
- https://developer.mozilla.org/en-US/docs/Web/API/Web_Animations_API/Using_the_Web_Animations_API

After-effects interpolations:
- https://www.schoolofmotion.com/blog/after-effects-keyframe-types

Implementing keyframe animations partially in shaders:
- https://www.khronos.org/opengl/wiki/Keyframe_Animation
- https://github.com/gszauer/GameAnimationProgramming

Example keyframe animation:

- https://www.youtube.com/watch?v=aoS14-xFfWg

SLERP:
- https://en.wikipedia.org/wiki/Slerp
- https://www.3dgep.com/understanding-quaternions/#more-1815



Project 3. **Enable Global Illumination in FURY**
------------------------------------------------------------------------

**Description**

FURY includes Physically-Based Rendering methods for showing materials as similar as possible to real actual objects. We are currently support spotlights or image-based lighting (IBL) also known as skyboxes but we do not support global illumination. Global illumination allows reflections between objects of the same scene. See the example below.

![](https://media.giphy.com/media/xT8qBukJmGbX4T45sk/giphy-downsized-large.gif)

In addition to allowing for global illumination you will have to support soft and hard shadows. Soft shadows allow for a larger light source than point sources. Hard shadows are usually the default that will be used with spotlights.

Along the development process, the student will produce tests and documentation for the resulting code and API.

**_Difficulty_**: Advanced

**_Time_**: Full-time project

**_Skills Required_**: Excellent knowledge of Shading Languages and GLSL. Good knowledge of Computer Graphics. 

**_Potential Mentors_**: Eleftherios Garyfallidis, Javier Guaje.

**_Related references and links_**:

TBA


Project 4. **Improve UI elements for drawing geometrical shapes**
------------------------------------------------------------------------

Description: The students will be able to implement visualization technologies for drawing different geometric shapes, selecting an object and rotating or resizing it and converting the 2D coordinates into 3D coordinates. These visualization techniques are very helpful to science education at all levels.  This is a great opportunity for students who are interested in UI Elements and coding to improve their visualization techniques and become members and contributors to the FURY community. 

Project steps:
Step 1: Draw 2D geometrical shapes, resize them interactively.
Step 2: Select and move an object.
Step 3: Convert  2D coordinates into 3D models.
Step 4: Create tutorials explaining how the UI element works.



Difficulty: Novice
Skills required: Python, Algorithms, Numpy
Potential Mentors: TBD (Nasim Anousheh, Eleftherios Garyfallidis).
Please before starting developing study existing UI elements here:
https://fury.gl/latest/auto_tutorials/02_ui/viz_ui.html#sphx-glr-auto-tutorials-02-ui-viz-ui-py
 
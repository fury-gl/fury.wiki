## Introduction to FURY

FURY is a free and open source software library for scientific visualization and 3D animations. FURY contains many tools for visualizing a series of scientific data including graph and imaging data. FURY is participating in GSoC this year for the first time under the umbrella of the Python Software Foundation (PSF).

## How to become a part of FURY's Google Summer of Code 2020

GSoC is a program the allows students to learn by contributing to an open-source project while receiving a fellowship from Google, and mentorship from open-source software developers. For details about this year's GSoC, please refer to [this page](https://developers.google.com/open-source/gsoc/).

Before considering becoming part of the FURY GSoC, please read about our [expectations](https://wiki.python.org/moin/SummerOfCode/Expectations). 

All participants should have basic knowledge of computer graphics, scientific computing, and development in Python. For a comprehensive introduction to these topics, please refer to these 2 books:

- [Interactive Computer Graphics - 6th / 7th Edition](https://www.pearson.com/us/higher-education/product/Angel-Interactive-Computer-Graphics-A-Top-Down-Approach-with-Shader-Based-Open-GL-6th-Edition/9780132545235.html) by Edward Angel and Dave Shreiner
- [Effective Computation in Physics](http://shop.oreilly.com/product/0636920033424.do) by Katy Huff and Anthony Scopatz.

However, you should be already familiar with data analysis using Python and Numpy before applying.

Be happy to ask questions directly by subscribing to our [mailing list](https://mail.python.org/mailman3/lists/fury.python.org) and sending a message to fury@python.org or by [creating an issue](https://github.com/fury-gl/fury/issues/new/choose) and Select GSOC Request or by [joining our slack channel.](https://join.slack.com/t/fury-gl/shared_invite/enQtNzE1NTk2Mzc3OTQyLTQyNDZiNTUxNWUyZjFmMzZlNDUxZDQ0MzllYjUyYTY1MjFhMmQyYmI3NjJkYzc3YTMwNmRjOWIzMDBjNTYzMDU)

### Getting Started

Potential candidates should follow all these steps before applying for the GSoC:

1. Take a look at the guidelines on [how to contribute to FURY](https://github.com/fury-gl/fury/blob/master/CONTRIBUTING.rst).
2. Go through the tutorials and examples on the website, make sure you're familiar with the library.
3. Run the tests. FURY has unit tests that are at about 90% coverage (amount of lines of code tested). Make sure you know how to run them, and if you've never done Python unit tests before you might want to read up on Pytest library. Figure out how to run a single test! Running one test instead of all of them will speed up your workflow when you are writing your tests! (hint, it's in the contributing docs!)
4. Make your first contribution to FURY !!! Making a small enhancement/bugfix/documentation fix/etc to FURY is really important! It shows your understanding of the library and your Github knowledge. The fix does not need to be related to your proposal. We have and will continue adding some beginner-friendly issues in Github. You can see some of them [here](https://github.com/fury-gl/fury/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)

This a requirement from the PSF; it can help you get some idea how things would work during the GSoC.  

## Projects

We currently have 6 project ideas:

- **Project 1**: *Create new user interface widget.* (Difficulty: intermediate). [More information here](https://github.com/fury-gl/fury/wiki/Google-Summer-of-Code-2020#project-1-create-new-user-interface-widget)
- **Project 2**: *Improve our animation framework via GLSL* (Difficulty: Advanced). [More information here](https://github.com/fury-gl/fury/wiki/Google-Summer-of-Code-2020#project-2-improve-our-animation-framework-via-glsl)
- **Project 3**: *Create the FURY showcase* (Difficulty: easy). [More information here](https://github.com/fury-gl/fury/wiki/Google-Summer-of-Code-2020#project-3-create-the-fury-showcase)
- **Project 4**: *Make FURY available in Jupyter* (Difficulty: Intermediate). [More information here](https://github.com/fury-gl/fury/wiki/Google-Summer-of-Code-2020#project-4-make-fury-available-in-jupyter)
- **Project 5**: *Bring a Physics Engine to FURY* (Difficulty: Advanced) [More information here](https://github.com/fury-gl/fury/wiki/Google-Summer-of-Code-2020#project-5-bring-a-physics-engine-to-fury)
- **Project 6**: *Bring your own idea!* (Difficulty: Easy/Intermediate/Advanced) If you've got a brilliant idea you'd like to propose, please [make a new issue](https://github.com/fury-gl/fury/issues/new/choose) and select GSOC request to discuss it!

**Notice:** We want to provide the best mentoring to our students, **only 2 or 3 of these projects will be selected.** Not more! 

<h1 align="center"><u>Projects in Details:</u></h1> 

Project 1. **Create new user interface widget**
-----------------------------------------------

**_Description_**: In this project you will build scifi-like 3D and 2D user interfaces inspired from Guardians of 
                   the Galaxy [video](https://www.youtube.com/watch?v=b0ve2nHEVWw). FURY provides many visualization 
                   capabilities. However we were not happy with interactive capabilities found in existing GUIs. For this 
                   reason we built our own UI engine. No Qt! Everything is integrated in the VTK scene. This is an example of an orbital orbital menu.
    
In this project you will extend this work and add more futuristic widgets. The motto of this project is make 
everything interactive without performance issues. Here are the different steps to achieve:

- Step 1: Get familiar with the library by fixing some issues like #75 #76 #108.
- Step 2: Create ComboBox UI and improve FileDialog capabilities.
- Step 3: Select, Explore and develop one of this 3 subjects: Tree UI, Tab UI, Layout management.

**_Difficulty_**: intermediate

**_Skills required_**: Python, OpenGL and VTK

**_Potential Mentors_**: [Serge Koudoro](mailto:skab12@gmail.com) and [David Reagan](mailto:dmreagan@iu.edu)


Project 2. **Improve our animation framework using GLSL**
-------------------------------------------------------
     
**_Description_**: Our new visualization engine supports GLSL shading language. Join our effort to built stunning 
animations of scientific datasets. You will have to program vertex and fragment shaders to generate different 
effects on FURY primitives. Below, an example of fake animated sphere (look at [PR #132](https://github.com/fury-gl/fury/pull/132))

<p align="center"><img src="https://user-images.githubusercontent.com/23106443/70461905-0b0f1b00-1aba-11ea-89f1-2031524108ae.png"></p>

Here are the different steps to achieve:

- Step 1: Understand and Extend our current animation framework by fixing issues and adding new animation effects.
- Step 2: Extend the framework to make it easy to combine animations.
- Step 3: Create Demo of complex animation and generate videos.
    
**_Difficulty_**: high

**_Skills required_**: GLSL, Python, OpenGL and VTK

**_Potential Mentors_**: [Javier Guaje](mailto:jrguajeg@iu.edu), [Serge Koudoro](mailto:skab12@gmail.com)


Project 3. **Create the FURY showcase**
---------------------------------------
     
**_Description_**: FURY can be used with multiple different scientific data. As you can see at [our gallery](http://fury.gl/latest/auto_examples/index.html), our current showcases are primarily focusing on medical applications. We want to extend this gallery for different scientific fields so this will be your mission!

Here are the different steps to achieve:

- Step 1: Build an application for visualizing warping fields.
- Step 2: Build an application for molecular visualization.
- Step 3: Build a GIS application.
- Step 4: Build your own proposed application.
    
**_Difficulty_**: Intermediate

**_Skills required_**: Python, VTK, curiosity, creativity

**_Potential Mentors_**: [David Reagan](mailto:dmreagan@iu.edu), [Javier Guaje](mailto:jrguajeg@iu.edu), 

Project 4. **Make FURY available in Jupyter**
-------------------------------------------------------------------
     
**_Description_**: We would like to make FURY run in Jupyter notebook. Join our effort to built stunning extensions that convert our current python interactor to a vtk.js module. Therefore you will have to improve some of our scripts which are showing our community contribution on our website. If you feel talented, you could also improve the design too.
   
Here are the different steps to achieve:

- Step 1: Convert our scenes to vtkjs
- Step 2: Improve interactivity in javascript and think of a holistic design across python and javascript
- Step 3: Check that shaders are imported properly
    
**_Difficulty_**: Intermediate

**_Skills required_**: Python, Sphinx, Html, css, javascript

**_Potential Mentors_**: [Serge Koudoro](mailto:skab12@gmail.com), [David Reagan](mailto:dmreagan@iu.edu)


Project 5. **Bring a Physics Engine to FURY**
-------------------------------------------------------------------
     
**_Description_**: We would like to add an optional physics engine to FURY. The student will need to understand PyBullet and build a realistic simulation that uses the engine to simulate physics (e.g. collisions) but use FURY to do the visualization. 
   
Here are the different steps to achieve:

- Step 1: Understand how PyBullet and FURY work
- Step 2: Build minimalistic examples that integrate both engines
- Step 3: Build a larger animation that showcases physics simulations
    
**_Difficulty_**: Advanced

**_Skills required_**: Python, PyBullet, FURY

**_Potential Mentors_**: [Serge Koudoro](mailto:skab12@gmail.com)
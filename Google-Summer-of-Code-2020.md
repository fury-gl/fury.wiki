## Introduction to FURY

FURY is a free and open source software library for scientific visualization. FURY contains many tools for visualing different scientific data like graph network, biology data, diffusion magnetic resonance imaging (dMRI) analysis and tractography but also contains implementations of other computational imaging. FURY is participating in GSoC this year for the first time under the umbrella of the Python Software Foundation (PSF).

## How to become a part of FURY's Google Summer of Code 2020

GSoC is a program the allows students to learn by contributing to an open-source project while receiving a fellowship from Google, and mentorship from open-source software developers. For details about this year's GSoC, please refer to [this page](https://developers.google.com/open-source/gsoc/).

Before considering becoming part of the FURY GSoC, please read about our [expectations](https://wiki.python.org/moin/SummerOfCode/Expectations). 

All participants should have basic knowledge of computer graphics, scientific computing, and development in Python. For a comprehensive introduction to these topics, please refer to these 2 books:

- [Interactive Computer Graphics - 6th / 7th Edition](https://www.pearson.com/us/higher-education/product/Angel-Interactive-Computer-Graphics-A-Top-Down-Approach-with-Shader-Based-Open-GL-6th-Edition/9780132545235.html) by Edward Angel and Dave Shreiner
- [Effective Computation in Physics](http://shop.oreilly.com/product/0636920033424.do) by Katy Huff and Anthony Scopatz.

However, you should be already familiar with data analysis using Python and Numpy before applying.

Be happy to ask questions directly by subscribing to our [mailing list](https://mail.python.org/mailman3/lists/fury.python.org) and sending a message to fury@python.org or by [creating an issue](https://github.com/fury-gl/fury/issues/new/choose) and Select GSOC Request
### Advice

Potential candidates should take a look at the guidelines on [how to contribute to FURY](https://github.com/fury-gl/fury/blob/master/CONTRIBUTING.rst). Making a small enhancement/bugfix/documentation fix/etc to FURY already before applying for the GSoC is a requirement from the PSF; it can help you get some idea how things would work during the GSoC. The fix does not need to be related to your proposal. We have and will continue adding some beginner friendly issues in github. You can see some of them [here](https://github.com/fury-gl/fury/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)

## Projects

We currently have 5 project ideas:

- **Project 1**: *Create new user interface widget.* (Difficulty: intermediate). [More information here](https://github.com/fury-gl/fury/wiki/Google-Summer-of-Code-2020#project-1-create-new-user-interface-widget)
- **Project 2**: *Improve our animation framework via glsl* (Difficulty: Advanced). [More information here](https://github.com/fury-gl/fury/wiki/Google-Summer-of-Code-2020#project-2-improve-our-animation-framework-via-glsl)
- **Project 3**: *Create the Fury showcase* (Difficulty: easy). [More information here](https://github.com/fury-gl/fury/wiki/Google-Summer-of-Code-2020#project-3-create-the-fury-showcase)
- **Project 4**: *Improve website features via a new sphinx extensions* (Difficulty: Intermediate). [More information here](https://github.com/fury-gl/fury/wiki/Google-Summer-of-Code-2020#project-4-improve-website-features-via-a-new-sphinx-extensions)
- **Project 5**: *Bring your own idea!* (Difficulty: Easy/Intermediate/Advanced) If you've got a brilliant idea you'd like to propose, please [make a new issue](https://github.com/fury-gl/fury/issues/new/choose) and select GSOC request to discuss it!

**Notice:** We want to provide the best mentoring to our students, **only 2 or 3 of these projects will be selected.** Not more! 

<h1 align="center"><u>Projects in Details:</u></h1> 

Project 1. **Create new user interface widget**
-----------------------------------------------

**_Description_**: In this project you will build scifi-like 3D and 2D user interfaces inspired from Guardians of 
                   the Galaxy [video](https://www.youtube.com/watch?v=b0ve2nHEVWw). FURY provides many visualization 
                   capabilities. However we were not happy with interactive capabilities found in existing GUIs. For this 
                   reason we built our own UI engine. No Qt! Everything is integrated in the VTK scene. See example below 
                   that was generated during our 2016 GSoC participation. This is an example of an orbital orbital menu.

<p align="center"><img src="http://i.giphy.com/b0pJ7djNSIWFa.gif"></p>
    
In this project you will extend this work and add more futuristic widgets. The motto of this project is make 
everything interactive without performance issues. Here are the different steps to achieve:

- Step 1: Get familiar with the library by fixing some issues like #75 #76 #108.
- Step 2: Create ComboBox UI
- Step 3: Select, Explore and develop one of this 3 subjects: Tree UI, Tab UI, Layout management.

**_Difficulty_**: intermediate

**_Skills required_**: Python, OpenGL and VTK

**_Mentors_**: [Serge Koudoro](mailto:skab12@gmail.com) and [David Reagan](mailto:dmreagan@iu.edu)


Project 2. **Improve our animation framework via glsl**
-------------------------------------------------------
     
**_Description_**: Our new visualization engine supports GLSL shading language. Join our effort to built stunning 
animation of scientific datasets. You will have to program vertex and fragment shaders to generate different 
effects on VTK polydata. For examples, see code [here](https://github.com/dmreagan/vtk-shaders). Here is an example 
without shaders 

<p align="center"><img width="600" height="400" src="https://media.giphy.com/media/l49JEQvtIForHhvlC/giphy.gif"></p>
   
Here are the different steps to achieve:

- Step 1: Understand and Extend our current animation framework by fixing issues and adding new animation (Blink, Shear, waves... )
- Step 2: Extend the framework to make it easy to combine animations.
- Step 3: Create Demo of complexe animation and generate videos.
    
**_Difficulty_**: high

**_Skills required_**: GLSL, Python, OpenGL and VTK

**_Mentors_**: [Javier Guaje](mailto:guaje@iu.edu), [Serge Koudoro](mailto:skab12@gmail.com)


Project 3. **Create the Fury showcase**
---------------------------------------
     
**_Description_**: Fury can be use with multiple different scientific data. As you can see on [our gallery](http://fury.gl/latest/auto_examples/index.html), our current showcases are primilary focus on medical. We want to extend this gallery for different scientific field so this will be your mission!

Here are the different steps to achieve:

- Step 1: Build an application for a dynamic image registration visualization.
- Step 2: Build an biology application for molecules and graph visualization .
- Step 3: Build GIS application.
- Step 4: Build your proposed application.
    
**_Difficulty_**: Intermediate

**_Skills required_**: Python, VTK, curiosity, creativity

**_Mentors_**: [David Reagan](mailto:dmreagan@iu.edu), [Javier Guaje](mailto:guaje@iu.edu), 

Project 4. **Improve website features via a new sphinx extensions**
-------------------------------------------------------------------
     
**_Description_**: Our current website is generated via Sphinx. We would like to add interaction in all images. Join our effort to built stunning extensions that convert our current python interactor to a vtk.js module. Therefore you will have to improve some of our script which are showing our community contribution on our website. If you feel talented, you could also improve the design of it too.
   
Here are the different steps to achieve:

- Step 1: Create a sphinx extensions (vtkpython to vtkjs extension for custom interaction)
- Step 2: Improve sphinx community extensions
- Step 3, (optional): improve design, structure of our current website.
    
**_Difficulty_**: Intermediate

**_Skills required_**: Python, Sphinx, Html, css, javascript

**_Mentors_**: [Serge Koudoro](mailto:skab12@gmail.com)
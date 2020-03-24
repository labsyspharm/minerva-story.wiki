# Welcome to the Minerva Wiki!

This is the headquarters of Minerva Documentation. You will find here the source code, instructions on using the Minerva browser, as well as information about our latest releases.

# What is Minerva?
**Minerva** is a suite of software tools for tissue atlases and digital pathology that enables interactive viewing and fast sharing of large image data. It comprises of **Minerva Story**, a narrative, web-based image viewer, and **Minerva Author**, a tool that let's you easily create Minerva stories.

***

# Minerva Story
[Video here]

Minerva Story is a javascript web application based on Openseadragon. In addition to the navigation of large zoomable tiled images provided by Openseadragon, Minerva Story allows the display of text and figures that correspond to specific views of the image. The series of annotated image waypoints defines a story that guides users through a large image with many features otherwise noticable only to experts.

Minerva Story is designed for large-scale microscopy images. It is specifically targeted towards multichannel microsocpy images where there are more image channels than can be rendered simultaneously to the screen. Each point in a story corresponds to a rendered group of channels overlaid with one or more segmentation masks.

The application runs only as client-side javascript in a web browser. The code is built as a jekyll application to allow convenient binding of the configuration files and serving from github pages. The images must be served as a tiled image pyramid from an external web host such as a public bucket on AWS S3.

<img src="https://user-images.githubusercontent.com/31513137/77214214-79fe0600-6ae4-11ea-9505-f6f9962f6e7d.png" align="middle" style="border: 1px solid black" width="800px" />

# Minerva Author
[Video here]

Minerva Author is a javascript web application based on Openseadragon that runs locally on your computer. Using a lightweight python (flask) backend, it opens an OME TIFF file in a viewer that allows you to group channels to render together with colors and ranges per channel. You can set the name of each channel as well as the name of each channel group.

Once you’ve set up renderable channel groups, you can begin to write the story. You can write a sequence of points in the story each with a name, a description, rectangular overlays, arrow overlays, and a specific view of a given channel group. Once you hit “save”, the application will output a configuration file and tiled image pyramid compatible with Minerva Story.

<img src="https://user-images.githubusercontent.com/31513137/77324286-e8151980-6cec-11ea-9184-7820c8c0b676.png" align="middle" style="border: 1px solid black" width="800px" /> 

# How does Minerva work?

Minerva follows a client-server model for delivering content. Images in OME-TIFF format are imported into Minerva Author where a user sets image settings and annotations. Minerva author then renders image pyramids and a configuration file that is read by Minerva Story to deliver the content to clients.

<img src="https://user-images.githubusercontent.com/31513137/77316330-9ade7b00-6cdf-11ea-9ba7-ceb5efb3715e.png" align="middle" style="border: 1px solid black" />



***
# Minerva Milestones
We are actively developing the Minerva suite of tools to transform large image data viewing and sharing. Stay tuned for exciting announcements!
<table>
    <thead>
        <tr>
            <th style="width:100%">

|  	        | Concept | Req. Review | Production | Documentation | Rollout | Publication |
| :---        |     :---:      |     :---:     |     :---:      |     :---:    |     :---:      |     :---:     |
| **Minerva Story**   |:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:  |.    |
| **Minerva Author**   |:heavy_check_mark:| :heavy_check_mark:|:heavy_check_mark: |:heavy_check_mark:|:heavy_check_mark:|. |
| **Minerva Cloud**   |:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:| | | |
| **Minerva Analysis**   |:heavy_check_mark:|:heavy_check_mark:| | | ||
| **Minerva Atlas**   |:heavy_check_mark:|:heavy_check_mark:| | | |  |


</table>

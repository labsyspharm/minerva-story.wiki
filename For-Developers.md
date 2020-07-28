# Minerva architecture

Minerva follows a client-server architecture for delivering content. Images in OME-TIFF format are imported into Minerva Author where a user sets image settings and annotations. Minerva author then renders image pyramids and a configuration file that is read by Minerva Story to deliver the content to clients.

<img src="https://user-images.githubusercontent.com/31513137/77316330-9ade7b00-6cdf-11ea-9ba7-ceb5efb3715e.png" align="middle" style="border: 1px solid black" />

# More on Minerva Story

Minerva Story is a javascript web application based on Openseadragon. In addition to the navigation of large zoomable tiled images provided by Openseadragon, Minerva Story allows the display of text and figures that correspond to specific views of the image. The series of annotated image waypoints defines a story that guides users through a large image with many features otherwise noticable only to experts.

Minerva Story is designed for large-scale microscopy images. It is specifically targeted towards multichannel microsocpy images where there are more image channels than can be rendered simultaneously to the screen. Each point in a story corresponds to a rendered group of channels overlaid with one or more segmentation masks.

The application runs only as client-side javascript in a web browser. The code is built as a jekyll application to allow convenient binding of the configuration files and serving from github pages. The images must be served as a tiled image pyramid from an external web host such as a public bucket on AWS S3.

Minerva Story's code is split into two repositories:

* [minerva-story](https://github.com/labsyspharm/minerva-story): Jekyll website template for deploying the server-side static resources.
* [minerva-browser](https://github.com/labsyspharm/minerva-browser): The client-side JavaScript code. Also available through NPM as `minerva-browser`. This has been split into its own package for reuse in other applications and websites.

# More on Minerva Author

Minerva Author is a javascript web application based on Openseadragon that runs locally on your computer. Using a lightweight python (flask) backend, it opens an OME TIFF file in a viewer that allows you to group channels to render together with colors and ranges per channel. You can set the name of each channel as well as the name of each channel group.

Once you’ve set up renderable channel groups, you can begin to write the story. You can write a sequence of points in the story each with a name, a description, rectangular overlays, arrow overlays, and a specific view of a given channel group. Once you hit “save”, the application will output a standalone instance of Minerva Story, containing the configuration file and tiled image pyramid.

Minerva Author's source code is available in here:
* [minerva-author](https://github.com/labsyspharm/minerva-author): Minerva Author Github repository

## Minerva Story
You don't need to install anything yourself as Minerva Story can be edited and deployed entirely through GitHub. If you want to perform local content editing and testing or deploy to a different web host, you will need to install [Ruby](https://www.ruby-lang.org/) and follow the instructions in the README at the [minerva-story repository](https://github.com/labsyspharm/minerva-story).


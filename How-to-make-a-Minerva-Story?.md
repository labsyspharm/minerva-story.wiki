**Minerva Author** is the tool that helps you easily author your own Minerva story. 

Below are step-by-step instructions on how to download, install, and get started using Minerva Author. 

You can follow along using this [example dataset](https://github.com/labsyspharm/minerva-story/wiki/Example-Dataset). When loading your own OME-TIFF files, ensure that the image channels are stored as unsigned 8-bit integers or unsigned 16-bit integers, as output by the [MCMicro pipeline](https://labsyspharm.github.io/mcmicro/running-mcmicro.html#running-mcmicro).

Note: Minerva Author runs on Google Chrome and Firefox. It requires WebGL 2 support and thus will not run in Safari or Internet Explorer.

Once you have created a Minerva Story, you can manually edit the exhibit json file, which follows [this schema](https://labsyspharm.github.io/minerva-story/json-schema/exhibit/build/).

#  

<div align="left">
  <a href="https://vimeo.com/438339590?autoplay=1" target="_blank"><img src="https://user-images.githubusercontent.com/31513137/87883065-b5490c80-c9d2-11ea-9ea3-e7605c853a0b.png" style="border: 1px solid black" width="700px"> </a>
</div>

# 1. Download Minerva Author 

### Mac
* Download this zip file [for MacOS](https://github.com/labsyspharm/minerva-author/releases/download/v1.4.10/minerva_author_v1_4_10_macos.zip)

### Windows
* Download this zip file [for Windows](https://github.com/labsyspharm/minerva-author/releases/download/v1.4.10/minerva_author_v1_4_10_windows.zip)


Click [here](https://github.com/labsyspharm/minerva-story/wiki/How-to-run-Minerva-Author%3F-(from-source-code)) for instructions on how to run from source code.

# 2. Run Minerva Author

* Unzip the downloaded file
* Double click on the executable file **minerva_author.exe**. 

This will open a terminal on your computer and begin running the program
<img src="https://user-images.githubusercontent.com/31513137/78614058-83ed6c00-783b-11ea-83da-8c80c519b483.png" align="middle" style="border: 1px solid black" width="600px" /> 

It will also launch the program on your browser

<img src="https://user-images.githubusercontent.com/31513137/80242843-08a9f980-8634-11ea-9142-cc86f582d0da.png" align="middle" style="border: 1px solid black" width="600px" /> 

If the program does not automatically launch, then open a browser and enter `localhost:2020` into the address bar
<img src="https://user-images.githubusercontent.com/31513137/78614082-98316900-783b-11ea-89f3-7bc8fbbbb0d1.png" align="middle" style="border: 1px solid black" width="600px" /> 


# 3. Import Data

* Select the OME-TIFF file you wish to create a Minerva Story for. 

This is the image you wish to create a Minerva Story for. It must be in OME-TIFF file format. Future releases of Minerva may accommodate other image file standards.

Alternatively, if you have already started authoring a story want to return to it, select the top-level .json file saved from the previous session.

* Enter the file path to a list of channel names

This file must be a .csv with the following format: [example](https://github.com/labsyspharm/minerva-story/wiki/Example-Dataset)

* Enter an output name (e.g. LUNG-3-PR) for this story. This string will be used in the output filenames. Avoid spaces and special characters. Underscores and dashes are ok.

* Click "Import" and wait for image pyramid to be generated.

Note: The duration of this step scales with size of OME-TIFF file.

<img src="https://user-images.githubusercontent.com/31513137/80243351-16ac4a00-8635-11ea-852e-bed8eccc13a5.png" align="middle" style="border: 1px solid black" width="600px" /> 





# 4. Start Authoring!

* Enter sample info.

Begin by giving your sample a title and a description. 

<img src="https://user-images.githubusercontent.com/31513137/80244410-dcdc4300-8636-11ea-9f9c-06599fe4b5cc.png" align="middle" style="border: 1px solid black" width="600px" /> 

This information will be displayed in the table of contents page in the Minerva Story.

<img src="https://user-images.githubusercontent.com/31513137/80245108-16617e00-8638-11ea-8145-c34a31358080.png" align="middle" style="border: 1px solid black" width="600px" /> 


* Create channel groups

A channel group is a predefined group of image channels and rendering settings (color, contrast, etc.) that will be displayed at each waypoint of the Minerva story and that the users can toggle between.

Click the "Add Group" button and enter a name for the channel group.

<img src="https://user-images.githubusercontent.com/31513137/80246437-66d9db00-863a-11ea-9daa-2ec837c6da6e.png" align="middle" style="border: 1px solid black" width="600px" /> 

Then, select the channels you want to assign to the channel group.

<img src="https://user-images.githubusercontent.com/31513137/80246515-88d35d80-863a-11ea-9ce8-565d206d9ed6.png" align="middle" style="border: 1px solid black" width="600px" /> 

Next, change the color for each channel.

<img src="https://user-images.githubusercontent.com/31513137/80246583-a4d6ff00-863a-11ea-8184-b857e9befe73.png" align="middle" style="border: 1px solid black" width="600px" /> 

Finish by adjusting the channel contrast using the slide bar.

<img src="https://user-images.githubusercontent.com/31513137/80246667-c89a4500-863a-11ea-9b08-35ab1c11b9ef.png" align="middle" style="border: 1px solid black" width="600px" /> 

Create as many channel groups as you would like. You can always come back to this tab to add more.

* Create waypoints

Now it's time to add narrative text and annotate the image. Select the "Edit Story" tab.




Start by selecting the channel group you want displayed at this waypoint.
<img src="https://user-images.githubusercontent.com/31513137/80246795-04350f00-863b-11ea-9d56-6d174752a5e3.png" align="middle" style="border: 1px solid black" width="600px" /> 

Then enter the title and narrative description for the waypoint.
<img src="https://user-images.githubusercontent.com/31513137/80246856-1c0c9300-863b-11ea-8428-60b4a35470e9.png" align="middle" style="border: 1px solid black" width="600px" /> 

Add as many waypoints as you would like. You can change the zoom, pan, and add annotations such as boxes and arrows to the image.

<img src="https://user-images.githubusercontent.com/31513137/80246929-3ba3bb80-863b-11ea-88ee-f6ed44ef6ca9.png" align="middle" style="border: 1px solid black" width="600px" /> 

Once you have created all desired channel groups and completed authoring the waypoints, click the save button. You will see the load bar reach 100% once it is done saving. 
<!---
<img src="https://user-images.githubusercontent.com/31513137/80247105-86bdce80-863b-11ea-9aae-d1df59dc5b03.png" align="middle" style="border: 1px solid black" width="600px" /> 

This will output:
1) A folder with a subfolder for each channel group containing image pyramids (tiles saved at multiple resolutions). These image pyramids are displayed in Minerva Story and the pyramid format allows for fast rendering on the web.
2) A yaml file. This is the configuration file that contains your narrations and annotations to be displayed in Minerva Story.
3) A dat file. This file stores information about the channel groups, rendering settings, and waypoints you created. It can be imported into Minerva Author as a that can be imported into Minerva Author at a later time so you can load and edit the story you have just created. 
<img src="https://user-images.githubusercontent.com/31513137/80247299-d00e1e00-863b-11ea-9e27-469550098a72.png" align="middle" style="border: 1px solid black" width="600px" /> 


Congrats - you have now authored your first story! These outputs from Minerva Author will become the inputs to Minerva Story. To render your story, see [instructions on how to run Minerva Story](https://github.com/labsyspharm/minerva-story/wiki/How-to-run-Minerva-Story-locally%3F).
--->

<!---
# System Requirements
* Python version XXX 
* XX-bit processor
* XX GB RAM
* XX MB hard disk space
--->
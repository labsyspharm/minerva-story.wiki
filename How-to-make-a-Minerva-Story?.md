**Minerva Author** is the tool that helps you easily author your own Minerva story. 

Below are step-by-step instructions on how to download, install, and get started using Minerva Author. 

You can follow along using this [example dataset](https://github.com/labsyspharm/minerva-story/wiki/Example-Dataset).

Note: Minerva Author runs on Google Chrome and Firefox. It may not be optimized for other browsers such as Safari.

# 1. Download Minerva Author 

### Mac
* Download this zip file [for MacOS](https://minerva-author-test.s3.us-east-2.amazonaws.com/macos_minerva_author_v1_1_0.zip)

### Windows
* Download this zip file [for Windows](https://minerva-author-test.s3.us-east-2.amazonaws.com/windows_minerva_author_v1_1_0.zip)


Click [here](https://github.com/labsyspharm/minerva-story/wiki/How-to-make-a-Minerva-Story%3F-(using-terminal)) for instructions on how to download using terminal.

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

Alternatively, if you have already started authoring a story want to return to it, select the dat file from the previous session.

* Enter the file path to a list of channel names

This file must be a .csv with the following format: [example](https://github.com/labsyspharm/minerva-story/wiki/Example-Dataset)

* Enter an output name (e.g. LUNG-3-PR) for this story. This string will be used in the output filenames. Avoid spaces and special characters. Underscores and dashes are ok.

* Click "Import" and wait for image pyramid to be generated.

Note: The duration of this step scales with size of OME-TIFF file.

<img src="https://user-images.githubusercontent.com/31513137/80243351-16ac4a00-8635-11ea-852e-bed8eccc13a5.png" align="middle" style="border: 1px solid black" width="600px" /> 





# 4. Start Authoring!
* Create channel groups

A channel group is a predefined group of image channels and rendering settings (color, contrast, etc.) that will be displayed at each waypoint of the Minerva story and that the users can toggle between.

Begin by entering a name for the channel group you wish to create and like "Create..."

<img src="https://user-images.githubusercontent.com/31513137/78614240-09711c00-783c-11ea-871b-9d0df6c9072c.png" align="middle" style="border: 1px solid black" width="600px" /> 

Then, select the channels you want to assign to the channel group.

<img src="https://user-images.githubusercontent.com/31513137/78614262-1988fb80-783c-11ea-9fe9-01dab92d9c1c.png" align="middle" style="border: 1px solid black" width="600px" /> 

Next, change the color for each channel.

<img src="https://user-images.githubusercontent.com/31513137/78614276-27d71780-783c-11ea-8137-73f549dfa5ca.png" align="middle" style="border: 1px solid black" width="600px" /> 

Finish by adjusting the channel contrast using the slide bar.

<img src="https://user-images.githubusercontent.com/31513137/78614304-358c9d00-783c-11ea-9a2d-24a3e10ea9c2.png" align="middle" style="border: 1px solid black" width="600px" /> 


* Create waypoints

Now it's time to add narrative text and annotate the image. Select the "Edit Story" tab.

Start by selecting the channel group you want displayed at this waypoint.
<img src="https://user-images.githubusercontent.com/31513137/78614341-4b01c700-783c-11ea-9df7-3926d7dad6c2.png" align="middle" style="border: 1px solid black" width="600px" /> 

Then enter the title and narrative description for the waypoint.
<img src="https://user-images.githubusercontent.com/31513137/78614365-5ead2d80-783c-11ea-9a73-d94892ce2589.png" align="middle" style="border: 1px solid black" width="600px" /> 

You can change the zoom, pan, and add annotations such as boxes and arrows to the image.
<img src="https://user-images.githubusercontent.com/31513137/78614398-7684b180-783c-11ea-8f24-bc9b14310541.png" align="middle" style="border: 1px solid black" width="600px" /> 

Once you have created all desired channel groups and completed authoring the waypoints, click the save button. This will output 1) a folder named "out" with a subfolder for each channel group containing image pyramids (tiles saved at multiple resolutions) and 2) a out.yaml file (the configuration file) on your computer. 
<img src="https://user-images.githubusercontent.com/31513137/78614425-8603fa80-783c-11ea-850a-14508abcc70e.png" align="middle" style="border: 1px solid black" width="600px" /> 


Congrats - you have now authored your first story! These outputs from Minerva Author will become the inputs to Minerva Story. To render your story, see [instructions on how to run Minerva Story](https://github.com/labsyspharm/minerva-story/wiki/How-to-run-Minerva-Story-locally%3F).

<!---
# System Requirements
* Python version XXX 
* XX-bit processor
* XX GB RAM
* XX MB hard disk space
--->
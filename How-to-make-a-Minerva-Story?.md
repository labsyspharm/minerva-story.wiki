**Minerva Author** is the tool that helps you easily author your own Minerva story. 

Below are step-by-step instructions on how to download, install, and get started using Minerva Author. Click [here](https://github.com/labsyspharm/minerva-story/wiki/How-to-make-a-Minerva-Story%3F-(using-terminal)) for instructions on how to download using terminal.

You can follow along using this [example dataset](https://github.com/labsyspharm/minerva-story/wiki/Example-Dataset).

# 1. Download Minerva Author 

### Mac
* Download this zip file [for MacOS](https://minerva-author-test.s3.us-east-2.amazonaws.com/macos_minerva_author_v1_0_0.zip)

### Windows
* Download this zip file [for Windows](https://minerva-author-test.s3.us-east-2.amazonaws.com/windows_minerva_author_v1_0_0.zip)


# 2. Run Minerva Author

* Unzip the downloaded file
* Double click on the executable file minerva_author.exe. 

This will open a terminal on your computer and begin running the program
<img src="https://user-images.githubusercontent.com/31513137/77267629-9c755800-6c79-11ea-9b7b-eb7d1ae49732.png" align="middle" style="border: 1px solid black" width="600px" /> 

* Open a browser and enter `localhost:2020` into the address bar
<img src="https://user-images.githubusercontent.com/31513137/77268396-1c9cbd00-6c7c-11ea-96a6-fcc8c871afd2.png" align="middle" style="border: 1px solid black" width="600px" /> 


# 3. Import Data

* Enter the file path to an OME-TIFF image

This is the image you wish to create a Minerva Story for. It must be in OME-TIFF file format. Future releases of Minerva may accommodate other image file standards.
<!---
<img src="https://user-images.githubusercontent.com/31513137/77268561-bc5a4b00-6c7c-11ea-96e3-c85a6c83dad5.png" align="middle" style="border: 1px solid black" width="600px" /> 
--->
* Enter the file path to a list of channel names

This file must be a .csv with the following format: [example](https://github.com/labsyspharm/minerva-story/wiki/Example-Dataset)
<!---
<img src="https://user-images.githubusercontent.com/31513137/77268652-03e0d700-6c7d-11ea-80e0-102325f6b603.png" align="middle" style="border: 1px solid black" width="600px" /> 
--->
* Click "Import" and wait for image pyramid to be generated.

Note: The duration of this step scales with size of OME-TIFF file. A ~XX MG image take XX minutes; a ~XX GB image takes XX hours.

<img src="https://user-images.githubusercontent.com/31513137/77268817-7baf0180-6c7d-11ea-810c-adb3a37511ef.png" align="middle" style="border: 1px solid black" width="600px" /> 





# 4. Start Authoring!
* Create channel groups

A channel group is a predefined group of image channels and rendering settings (color, contrast, etc.) that will be displayed at each waypoint of the Minerva story and that the users can toggle between.

Begin by entering a name for the channel group you wish to create and like "Create..."

<img src="https://user-images.githubusercontent.com/31513137/77320467-fc561800-6ce6-11ea-8260-1268007f3818.png" align="middle" style="border: 1px solid black" width="600px" /> 

Then, select the channels you want to assign to the channel group.

<img src="https://user-images.githubusercontent.com/31513137/77320917-c4030980-6ce7-11ea-8691-fae49cfa1c97.png" align="middle" style="border: 1px solid black" width="600px" /> 

Next, change the color for each channel.

<img src="https://user-images.githubusercontent.com/31513137/77320947-cebd9e80-6ce7-11ea-8a49-bac1f76e8c69.png" align="middle" style="border: 1px solid black" width="600px" /> 

Finish by adjusting the channel contrast using the slide bar.

<img src="https://user-images.githubusercontent.com/31513137/77320188-7fc33980-6ce6-11ea-8798-f8be4f4e4912.png" align="middle" style="border: 1px solid black" width="600px" /> 


* Create waypoints

Now it's time to add narrative text and annotate the image. Select the "Edit Story" tab.

Start by selecting the channel group you want displayed at this waypoint.
<img src="https://user-images.githubusercontent.com/31513137/77324251-da5f9400-6cec-11ea-9b32-166062bdff76.png" align="middle" style="border: 1px solid black" width="600px" /> 

Then enter the title and narrative description for the waypoint.
<img src="https://user-images.githubusercontent.com/31513137/77324286-e8151980-6cec-11ea-9184-7820c8c0b676.png" align="middle" style="border: 1px solid black" width="600px" /> 

You can change the zoom, pan, and add annotations such as boxes and arrows to the image.
<img src="https://user-images.githubusercontent.com/31513137/77324640-738eaa80-6ced-11ea-82bc-f2c2fdf3b14f.png" align="middle" style="border: 1px solid black" width="600px" /> 

Once you have created all desired channel groups and completed authoring the waypoints, click the save button. This will output 1) a folder named "out" with a subfolder for each channel group containing image pyramids (tiles saved at multiple resolutions) and 2) a out.yaml file (the configuration file) on your computer. 
<img src="https://user-images.githubusercontent.com/31513137/77325538-e3516500-6cee-11ea-98ae-31ee86250f3f.png" align="middle" style="border: 1px solid black" width="600px" /> 


Congrats - you have now authored your first story! These outputs from Minerva Author will become the inputs to Minerva Story. To render your story, see [instructions on how to run Minerva Story](https://github.com/labsyspharm/minerva-story/wiki/How-to-deploy-Minerva-Story%3F).


# System Requirements
* Python version XXX 
* XX-bit processor
* XX GB RAM
* XX MB hard disk space

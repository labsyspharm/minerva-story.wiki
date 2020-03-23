**Minerva Author** is the tool that helps you to create your own Minerva story. 

Below are step-by-step instructions on how to download, install, and get started using Minerva Author.

You can follow along using this [example dataset]().

# 1. Download Minerva Author
### Mac
* Download this zip file [for MacOS](https://minerva-author-test.s3.us-east-2.amazonaws.com/macos_minerva_author_v1_0_0.zip)

### Windows
* Download this zip file [for Windows](https://minerva-author-test.s3.us-east-2.amazonaws.com/windows_minerva_author_v0_1_0.zip)


# 2. Install Minerva Author
* Unzip the file
* Double click on the executive file minerva_author.exe



If using terminal, follow instructions below:


# 1. Download Minerva Author
## For Mac
* Clone **[this repository](https://github.com/labsyspharm/minerva-author)** to your local computer
* Navigate to the **src** folder
* Double click on **app.py** to run the executive file

Click [here]() on instructions for how to download using terminal.

## For Windows
* Clone **[this repository](https://github.com/labsyspharm/minerva-author)** to your local computer
* Navigate to the **src** folder
* Double click on **app.py** to run the executive file

Click [here]() on instructions for how to download using terminal.

## System Requirements
* Python version XXX 
* XX-bit processor
* XX GB RAM
* XX MB hard disk space

# 2. Install Minerva Author


```
conda create --name author python=3.6

pip install -r requirements.txt
```

# 3. Run Minerva Author

* Run Minerva Author by double clicking on app.py or run from terminal

```
python src/app.py
```

* Open a browser to `localhost:2020`

* Enter the file path to an OME-TIFF image

This is the image you wish to create a Minerva Story for. It must be in OME-TIFF file format. Future releases of Minerva may accommodate other image file standards.

* Enter the file path to a list of channel names

This file must be a .csv for the following format: [example] ()

* Click "Import" and wait for image pyramid to be generated.

Note: The duration of this step scales with size of OME-TIFF file. A ~XX MG image take XX minutes; a ~XX GB image takes XX hours.

* 
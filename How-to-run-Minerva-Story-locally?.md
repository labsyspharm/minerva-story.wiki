Now that you have authored a story using [Minerva Author](https://github.com/labsyspharm/minerva-story/wiki/How-to-make-a-Minerva-Story%3F), it's time to share it with the world using Minerva Story!

<!--- The Minerva Story application runs only as client-side javascript in a web browser. The code is built as a jekyll application to allow convenient binding of the configuration files and serving from github pages. The images must be served as a tiled image pyramid from an external web host such as a public bucket on AWS S3. --->

Below are step-by-step instructions on how to serve Minerva Story locally from your computer. Click [here]() for instructions on how to serve it as a Jekyll application from Github.

# 1. Clone Minerva Story Repository
* Clone the Minerva Story repository to your computer.

First open terminal on your computer, navigate to the appropriate folder, and enter the following code.

```
git clone https://github.com/labsyspharm/minerva-story.git
```

You will see a "done" message in the terminal once cloning is complete and a folder named "minerva-story" with the following contents.

<img src="https://user-images.githubusercontent.com/31513137/77660434-adf78200-6f4f-11ea-929a-c87fa6d678bc.png" align="middle" style="border: 1px solid black" width="800px" /> 

<img src="https://user-images.githubusercontent.com/31513137/77660953-5e658600-6f50-11ea-9fb1-7f99e362a879.png" align="middle" style="border: 1px solid black" width="800px" /> 


# 2. Add your story content

* Add your yaml file to the repository

Copy and paste the yaml file that was outputted by Minerva Author into the **_data** folder. It is ok to create subfolders.

<img src="https://user-images.githubusercontent.com/31513137/77661576-3296d000-6f51-11ea-84eb-5f63d016e9d6.png" align="middle" style="border: 1px solid black" width="800px" /> 

* Add rendered image pyramids to the repository.

Copy and paste the rendered image pyramids outputted by Minerva Author in the **out** folder into the **images** folder of the minerva-story repository.

Note you can rename the yaml file and out folder as you wish as long as you adjust for the changes in the subsequent steps.

<img src="https://user-images.githubusercontent.com/31513137/77662617-7c33ea80-6f52-11ea-9465-408ec5f949b1.png" align="middle" style="border: 1px solid black" width="800px" /> 

* Add an index file to the repository.

Start by making a copy of the **index.md** file and renaming it to match your data. Here, it has been renamed as index_out.md.

<img src="https://user-images.githubusercontent.com/31513137/77663587-99b58400-6f53-11ea-966b-36789954c6ae.png" align="middle" style="border: 1px solid black" width="800px" /> 

Then, open your new index file in a text editor such as Visual Studio Code, TeXShop, etc. Here, it is opened using Visual Studio Code.

<img src="https://user-images.githubusercontent.com/31513137/77665654-57da0d00-6f56-11ea-9409-6fcbe0f0dbe9.png" align="middle" style="border: 1px solid black" width="800px" /> 

Set the "paper" to the subfolder of **_data** containing your yaml file.

<img src="https://user-images.githubusercontent.com/31513137/77665705-66c0bf80-6f56-11ea-8cf2-494badad4ea5.png" align="middle" style="border: 1px solid black" width="800px" /> 

Set the "figure" to the name of your yaml file.

<img src="https://user-images.githubusercontent.com/31513137/77665728-704a2780-6f56-11ea-9427-6c1f41a3034e.png" align="middle" style="border: 1px solid black" width="800px" /> 


# 3. Deploy
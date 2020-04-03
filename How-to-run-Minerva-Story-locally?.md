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

* Add rendered image pyramids to the repository.

Copy and paste the rendered image pyramids outputted by Minerva Author in the **out** folder into the **images** folder of the minerva-story repository.


<img src="https://user-images.githubusercontent.com/31513137/77662617-7c33ea80-6f52-11ea-9465-408ec5f949b1.png" align="middle" style="border: 1px solid black" width="800px" /> 

* Add your yaml file to the repository.

Copy and paste the yaml file that was outputted by Minerva Author into a subfolder of the **_data** folder. You can use the existing **example** subfolder or create your own.

<img src="https://user-images.githubusercontent.com/31513137/77661576-3296d000-6f51-11ea-84eb-5f63d016e9d6.png" align="middle" style="border: 1px solid black" width="800px" /> 

Note you can rename the yaml file and out folder as you wish as long as you adjust for the changes in the subsequent steps.

* Edit the yaml file to indicate the location of the rendered image pyramids. 

Begin by opening the yaml file in a text editor such as Visual Studio Code, TeXShop, etc. Here, it is opened using Visual Studio Code. Then, change the "Path" of the images to the relative path to the directory in your local repository where the rendered image pyramids, or the **out** folder, is located.

<img src="https://user-images.githubusercontent.com/31513137/77667220-4b56b400-6f58-11ea-9edb-f513a6286315.png" align="middle" style="border: 1px solid black" width="800px" /> 


* Add an index file to the repository.

Start by making a copy of the **index.md** file and renaming it to match your data. Here, it has been renamed as index_out.md.

<img src="https://user-images.githubusercontent.com/31513137/77663587-99b58400-6f53-11ea-966b-36789954c6ae.png" align="middle" style="border: 1px solid black" width="800px" /> 

Then, open your new index file in a text editor.


Set the "paper" to the name of the subfolder of _data, in this case the **example** folder, containing your yaml file.


Set the "figure" to the name of your yaml file.

<img src="https://user-images.githubusercontent.com/31513137/77666069-dafb6300-6f56-11ea-8916-40f488562332.png" align="middle" style="border: 1px solid black" width="800px" /> 

Good job -- you are now ready to deploy minerva story on a local server!


# 3. Deploy

* Install dependencies.

### Installing Ruby On MacOS
In terminal, run the following commands:
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```
```
brew install gnupg
```
```
gpg --keyserver hkp://pool.sks-keyservers.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB
```
```
\curl -sSL https://get.rvm.io | bash -s stable --ruby
```

Then close and reopen the terminal window before running the next command.

```
rvm use 2.7.0
```

### Install Jekyll and Bundler

In terminal, navigate to the **minerva-story** folder and install  jekyll and bundler using the following code:

```
gem install jekyll bundler
bundle install
```

* Run development server.

Next, run Minerva Story by entering the following code into the terminal

```
bundle exec jekyll serve
```

You will see the following in your terminal once ready:

<img src="https://user-images.githubusercontent.com/31513137/77668405-bfde2280-6f59-11ea-8f7e-a82ade3b4426.png" align="middle" style="border: 1px solid black" width="800px" /> 

* Launch Minerva Story.

Now it's time to launch Minerva Story in your browser! Open a browser and enter `localhost:4000/index_out` into the address bar.

<img src="https://user-images.githubusercontent.com/31513137/77669781-ae961580-6f5b-11ea-9957-71a8d22e695a.png" align="middle" style="border: 1px solid black" width="800px" /> 

Congrats! You have now launch Minerva Story locally on your computer and should see the following screen. 

<img src="https://user-images.githubusercontent.com/31513137/77670077-10567f80-6f5c-11ea-9ed8-899d1515732e.png" align="middle" style="border: 1px solid black" width="800px" /> 

You can keep editing the yaml file (or anything in your local minerva-story repository and the changes will be updated in the browser in real-time).
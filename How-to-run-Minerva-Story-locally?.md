Now that you have authored a story using [Minerva Author](https://github.com/labsyspharm/minerva-story/wiki/How-to-make-a-Minerva-Story%3F), it's time to share it with the world using Minerva Story!

<!--- The Minerva Story application runs only as client-side javascript in a web browser. The code is built as a jekyll application to allow convenient binding of the configuration files and serving from github pages. The images must be served as a tiled image pyramid from an external web host such as a public bucket on AWS S3. --->

Below are step-by-step instructions on how to serve Minerva Story locally from your computer. Click [here]() for instructions on how to serve it as a Jekyll application from Github.

<!--- 

# 1. Install Dependencies

### Installing Git and Ruby on Windows

- [Run Git Installer.](https://gitforwindows.org/)

- [Install Ruby 2.6.6 with Devkit.](https://github.com/oneclick/rubyinstaller2/releases/download/RubyInstaller-2.6.6-1/rubyinstaller-devkit-2.6.6-1-x64.exe)

  - Run the `ridk install` step on the last stage of the Ruby Installation wizard

- Open a new command prompt window and run `ridk enable`

### Installing Ruby On MacOS
#### Ruby installation method version #1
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

#### Ruby installation method version #2
In terminal, run the following commands:
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
```
brew install ruby
```
```
echo 'export PATH="/usr/local/opt/ruby/bin:$PATH"' >> ~/.bash_profile
```
```
source ~/.bash_profile
```
-->



# 1. Clone Minerva Story Repository
* Clone the Minerva Story repository to your computer.

**Note: if you are using Minerva Author version 1.3.0 or later, the Minerva Story repo will already be in the "out" folder within the executable folder, so you can skip step #2 and step #3.**

First open terminal on your computer, navigate to the appropriate folder, and enter the following code. 

Note: make sure this is done in a new terminal window that is separate from the terminal window you used for Minerva Author.

```
git clone https://github.com/labsyspharm/minerva-story.git
```

You will see a "done" message in the terminal once cloning is complete and a folder named "minerva-story" with the following contents.

<img src="https://user-images.githubusercontent.com/31513137/78614766-881a8900-783d-11ea-845c-f5816e9cebdd.png" align="middle" style="border: 1px solid black" width="800px" /> 

<img src="https://user-images.githubusercontent.com/31513137/78614779-92d51e00-783d-11ea-9034-4fe80b9d98fa.png" align="middle" style="border: 1px solid black" width="800px" /> 


# 2. Add your story content

**NOTE: If you are using Minerva Author 1.3.0 or greater, step 3 can be skipped. Go directly to step 4.**

* Add rendered image pyramids to the repository.

Copy and paste the rendered image pyramids outputted by Minerva Author in the **out** folder into the **images** folder of the minerva-story repository.


<img src="https://user-images.githubusercontent.com/31513137/78614793-9ff20d00-783d-11ea-8b14-aabc83c7f174.png" align="middle" style="border: 1px solid black" width="800px" /> 

* Add your yaml file to the repository.

Copy and paste the yaml file that was outputted by Minerva Author into a subfolder of the **_data** folder. You can use the existing **example** subfolder or create your own.

<img src="https://user-images.githubusercontent.com/31513137/78614827-bac48180-783d-11ea-8992-232661c76686.png" align="middle" style="border: 1px solid black" width="800px" /> 

Note you can rename the yaml file and out folder as you wish as long as you adjust for the changes in the subsequent steps.

* Edit the yaml file to indicate the location of the rendered image pyramids. 

Begin by opening the yaml file in a text editor such as Visual Studio Code, TeXShop, etc. Here, it is opened using Visual Studio Code. Then, change the "Path" of the images to the relative path to the directory in your local repository where the rendered image pyramids, or the **out** folder, is located.

<img src="https://user-images.githubusercontent.com/31513137/78614891-e9daf300-783d-11ea-9c4f-7675f4d5673a.png" align="middle" style="border: 1px solid black" width="800px" /> 


* Add an index file to the repository.

Start by making a copy of the **index.md** file and renaming it to match your data. Here, it has been renamed as index_out.md.

<img src="https://user-images.githubusercontent.com/31513137/78614911-f8290f00-783d-11ea-89fa-56b463566525.png" align="middle" style="border: 1px solid black" width="800px" /> 

Then, open your new index file in a text editor.


Set the "paper" to the name of the subfolder of _data, in this case the **example** folder, containing your yaml file.


Set the "figure" to the name of your yaml file without the file extension.

<img src="https://user-images.githubusercontent.com/31513137/78614951-1727a100-783e-11ea-8323-cee050bbbf7e.png" align="middle" style="border: 1px solid black" width="800px" /> 

Good job -- you are now ready to deploy minerva story on a local server!


# 4. Deploy

## Install Jekyll and Bundler

In terminal, navigate to the **minerva-story** folder and install  jekyll and bundler using the following code:

```
gem install jekyll bundler
bundle install
```

* Run development server for Minerva Story by entering the following code into the terminal

```
bundle exec jekyll serve
```

You will see the following in your terminal once ready:

<img src="https://user-images.githubusercontent.com/31513137/78614973-2ad30780-783e-11ea-9acc-30a43c04295b.png" align="middle" style="border: 1px solid black" width="800px" /> 

* Launch Minerva Story.

Now it's time to launch Minerva Story in your browser! Open a browser and enter `localhost:4000` into the address bar.
(On Minerva Author versions older than 1.3.0, the address to use will be: `localhost:4000/index_out`)

<img src="https://user-images.githubusercontent.com/31513137/78614995-3a525080-783e-11ea-898f-db66fabefc7a.png" align="middle" style="border: 1px solid black" width="800px" /> 

Congrats! You have now launch Minerva Story locally on your computer and should see the following screen. 

<img src="https://user-images.githubusercontent.com/31513137/78615004-476f3f80-783e-11ea-8181-b05d5c752abd.png" align="middle" style="border: 1px solid black" width="800px" /> 

You can keep editing the yaml file (or anything in your local minerva-story repository and the changes will be updated in the browser in real-time).
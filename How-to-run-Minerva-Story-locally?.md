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

**Note: if you are using Minerva Author version 1.3.0 or later, the Minerva Story repo will already be in the "out" folder within the executable folder, so you can skip step #1.**

First open terminal on your computer, navigate to the appropriate folder, and enter the following code. 

Note: make sure this is done in a new terminal window that is separate from the terminal window you used for Minerva Author.

```
git clone https://github.com/labsyspharm/minerva-story.git
```

You will see a "done" message in the terminal once cloning is complete and a folder named "minerva-story" with the following contents.

<img src="https://user-images.githubusercontent.com/31513137/78614766-881a8900-783d-11ea-845c-f5816e9cebdd.png" align="middle" style="border: 1px solid black" width="800px" /> 

<img src="https://user-images.githubusercontent.com/31513137/78614779-92d51e00-783d-11ea-9034-4fe80b9d98fa.png" align="middle" style="border: 1px solid black" width="800px" /> 

# 2. Deploy

* Run development server for Minerva Story by entering the following code into the terminal

```
npx http-server -p 8000
```

* Launch Minerva Story.

Now it's time to launch Minerva Story in your browser! Open a browser and enter `localhost:8000` into the address bar.
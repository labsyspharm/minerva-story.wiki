After you have used *Minerva Author* to create your story, follow these instructions to host your story on the web.

[Requirements](#requirements)

1. [Hosting JPEG Images](#hosting-images)
    1. [Uploading to AWS S3](#uploading-to-s3)
    2. [Configuring the image path](#configuring-the-image-path)
2. [Hosting JSON configuration files](#hosting-json)
    1. [Creating a Github repo](#creating-a-github-repo)
    2. [Updating your Github repo](#updating-your-github-repo)
    3. [Activating GitHub Pages](#activating-gitHub-pages)

# Requirements

- Files output from Minerva Author
- A GitHub account (to host the configuration files on github pages)
- Access to a provider (such as AWS S3) to host a large image directory

![Minerva Author Architecture](https://user-images.githubusercontent.com/9781588/115775721-3af25200-a381-11eb-8473-bdf2371d0f16.png)

**Note:** If you are a member of the LSP, the Minerva Team will help you host your story on one of our websites (e.g., cycif.org). Reach out to the Minerva Team in the #minerva-story Slack Channel for assistance. 

# Hosting images

If the total size of your Minerva Story output exceeds 100MB, you should host the `images` directory on a paid web hosting provider such as Amazon S3. Once the images are hosted externally, you should manually update the `Image` array in the `exhibit.json` file to reference the URL of the hosted image directory.

## Uploading to S3

If you decide to use AWS, you can get started with their documentation to set up the AWS CLI:

1. [Install the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html)

2. [Configure your AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html#cli-configure-quickstart-config)

3. Create an S3 bucket with [aws s3api create-bucket](https://docs.aws.amazon.com/cli/latest/reference/s3api/create-bucket.html)
    - use the `--acl public-read` flag to make the bucket publicly available

4. Copy your images to S3 with [aws s3 cp](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3/cp.html)
    - use the `--acl public-read` flag to make the image directory publicly available

## Configuring the image path

Once you upload your images to S3, you will need to edit the `exhibit.json` file in your Minerva Story, where `YOUR_S3_BUCKET/YOUR_PATH_TO_YOUR_IMAGES` should be replaced with the location on AWS S3 where you have uploaded your `images` directory.
```
  "Images": [
    {
      "Path": "https://s3.amazonaws.com/YOUR_S3_BUCKET/YOUR_PATH_TO_YOUR_IMAGES",
      "Description": "***",
      "Name": "i0",
      "Width": ***,
      "Height": ***,
      "MaxLevel": *
    }
  ],
```

# Hosting json

## Creating a Github repo

**Note**: You only need to perform this step once before hosting multiple Minerva Stories in separate directories on the same GitHub repository.

- Navigate to [github.com/new](https://github.com/new)

    - Fill out the Repository name

    - Click "Create repository"

![quick_setup](https://user-images.githubusercontent.com/9781588/95468724-cd368980-094c-11eb-81aa-bfa50419b433.png)

- In the new repository, click the "Clipboard" icon to copy the URL to your repository.

## Updating your Github repo

### Option #1 (Drag and Drop)

- Click the "uploading an existing file" link under Quick Setup in your new repository.

![drag_files_here](https://user-images.githubusercontent.com/9781588/95474422-14277d80-0953-11eb-9c82-8e5f887c8e4a.png)

- Drag the files and folders from your Minerva Story folder output by Minerva Author.

  - Click "Commit changes"

### Option #2 (Command Line)
- Open a terminal or command prompt to the Minerva Story folder output by Minerva Author.

  - The folder should have the following contents:

```
exhibit.json
images
data
index.html
```

  -  In the terminal or command prompt, enter the following commands (replace YOUR_URL with the copied URL from the previous step):

```
git init
git remote add origin YOUR_URL
git add 'exhibit.json' 'data' 'index.html'
git commit -m 'initial commit'
git push --set-upstream origin main
```

- After you change files in your minerva story directory, run the following commands:

    - Type `git add -A` to add new files to the Git Staging area.

    - Type `git commit -m "custom message"` with any "custom message".

    - Type `git push` to upload your files to your fork on Github.

## Activating GitHub Pages

- In a web browser, navigate to your Github repository.

    - Click the "Settings" tab.

    - Scroll to the "Github Pages" section.

    - Click the "None" dropdown under the Source subsection.

    - Select the "main" branch to publish to Github pages.

<img width="956" src="https://user-images.githubusercontent.com/9781588/88827170-99462780-d197-11ea-93aa-6f4f56db1ac8.png">

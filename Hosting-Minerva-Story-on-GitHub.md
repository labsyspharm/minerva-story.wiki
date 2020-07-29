## Forking Minerva Story

- Click the "Fork" button in the upper-right corner of [Minerva Story's Github Page](https://github.com/labsyspharm/minerva-story).

- On the main page for your fork:
    - Click the green "Code" button.
    - Then copy the URL for your fork.

<img width="361" src="https://user-images.githubusercontent.com/9781588/88822600-1078bd00-d192-11ea-9bba-6783c491be6b.png">

## Modifying your fork

- Open a new Terminal or Command Prompt.

    - Enter `git clone` followed by the pasted URL for your fork.

- Navigate to your fork's minerva-story directory in Finder or File Explorer.

    - Copy all `.md` files to your fork from a minerva-story directory output by Minerva Author.

    - Copy the `_data` directory to your fork from a minerva-story directory output by Minerva Author.

    - Modify the `.yaml` files in `_data` to point to image directory URLs uploaded to a hosting provider such as AWS S3.

        - Each `Path` within `Images` should reference a full URL pointing to the root directory that contains the channel groups.

## Uploading your changes

- In the Terminal or Command Prompt type `cd minerva-story` to navigate to your fork's directory.

    - Type `git add -A` to add new files to the Git Staging area.

    - Type `git commit -m "update md and yaml"` (you may use your own message instead of "update md and yaml").

    - Type `git push` to upload your files to your fork on Github.

## Activating GitHub Pages

- In a web browser, navigate to the main page of your fork.

    - Click the "Settings" tab.

    - Scroll to the "Github Pages" section.

    - Click the "None" dropdown under the Source subsection.

    - Select the "master" branch to publish to Github pages.

<img width="956" src="https://user-images.githubusercontent.com/9781588/88827170-99462780-d197-11ea-93aa-6f4f56db1ac8.png">

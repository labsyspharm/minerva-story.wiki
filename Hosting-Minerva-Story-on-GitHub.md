## Creating a Github repo

- Navigate to [github.com/new](https://github.com/new)

    - Fill out the Repository name

    - Click "Create repository"

![quick_setup](https://user-images.githubusercontent.com/9781588/95468724-cd368980-094c-11eb-81aa-bfa50419b433.png)

- In the new repository, click the "Clipboard" icon to copy the URL to your repository.

## Connect your Github repo

- Open a terminal or command prompt to the Minerva Story folder output by Minerva Author.

  - The folder should have the following contents:

```
bundle.js       exhibit.json    images          index.html
```

  -  In the terminal or command prompt, enter the following commands (replace YOUR_URL with the copied URL from the previous step):

```
git init
git remote add origin YOUR_URL
git add -A
git commit -m 'initial commit'
git push --set-upstream origin master
```

## Uploading your changes

- Open a Terminal or Command Prompt navigated to your Minerva Story directory.

    - Type `git add -A` to add new files to the Git Staging area.

    - Type `git commit -m "custom message"` with any "custom message".

    - Type `git push` to upload your files to your fork on Github.

## Activating GitHub Pages

- In a web browser, navigate to your Github repository.

    - Click the "Settings" tab.

    - Scroll to the "Github Pages" section.

    - Click the "None" dropdown under the Source subsection.

    - Select the "master" branch to publish to Github pages.

<img width="956" src="https://user-images.githubusercontent.com/9781588/88827170-99462780-d197-11ea-93aa-6f4f56db1ac8.png">

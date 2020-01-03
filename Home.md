- Here's how to: [create image tiles](Create-Image-Tiles) for the viewer.
- Here's how to: [configure a figure](Configure-Figure) for the viewer.

### Here's how to run your own instance of the viewer:

First, install Ruby on [Mac](https://jekyllrb.com/docs/installation/macos/#install-ruby), [Windows](https://rubyinstaller.org/), or [Ubuntu](https://jekyllrb.com/docs/installation/ubuntu/). Then, In a command-line console, enter the following commands.
```
git clone --single-branch --branch simple git@github.com:johnhoffer/cycif.org.git
cd cycif.org
gem install jekyll bundler
bundle exec jekyll serve
```

Then, open a web browser to [`http://localhost:4000`](http://localhost:4000)
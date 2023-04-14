# Documentation

## Required Installation
The following is a quick list of software that needs to be installed on your computer. There will be more details in further sections.
1. [install git](https://git-scm.com/downloads)
    * [git](https://git-scm.com/) is needed to interact with GitHub.
    * [YouTube video resource on git](https://youtu.be/SWYqp7iY_Tc)
1. [install GitHub desktop client](https://desktop.github.com/)
    * > This is a simple git client with a user interface that makes working with GitHub and Git easier
        * Other alternatives include [GitKraken](https://www.gitkraken.com/)
1. [install ruby programming language](https://www.ruby-lang.org/en/downloads/)
    * this will install the ruby programming language, and [ruby gems](https://rubygems.org/), ruby's package manager
    * > CRIPT Scripts is built on Ruby language
    * [**short** YouTube video resource on Ruby](https://youtu.be/UYm0kfnRTJk)
    * [**long** YouTube video resource on Ruby](https://youtu.be/pPy0GQJLZUM)
1. Please install [vscode](https://code.visualstudio.com/download) text editor
    * any [IDE](https://www.codecademy.com/article/what-is-an-ide) or [text editor](https://en.wikipedia.org/wiki/List_of_text_editors) of your choice should work, but [vscode](https://code.visualstudio.com/) is recommended

---

### Clone the CRIPT Scripts Repository
Using the GitHub client please clone the CRIPT Scripts repository
> [GitHub client tutorial on how to clone a repository onto local computer](https://docs.github.com/en/desktop/contributing-and-collaborating-using-github-desktop/adding-and-cloning-repositories/cloning-a-repository-from-github-to-github-desktop)

---

## Jekyll
CRIPT Scripts uses a popular ruby package called [Jekyll](https://jekyllrb.com/docs/)
1. open a terminal in the directory where you have CRIPT Scripts repository

![CRIPT Scripts terminal](https://user-images.githubusercontent.com/26590757/231303460-20fd79b9-2425-4b2d-a92f-5a414b58aa1d.png)

> ### Resources
> * [**short** terminal YouTube video tutorial](https://www.youtube.com/watch?v=CV-ven_rxhw)
> * [**long** terminal YouTube video tutorial](https://www.youtube.com/watch?v=uwAqEzhyjtw)

<br />

### How to Install Required Ruby Gems
1. To install needed Ruby packages called gems, within the terminal please run
```bash
gem install Jekyll bundler
```

this is to installs both [Jekyll](https://jekyllrb.com/) and [Bundler](https://bundler.io/)

* **Resource:** [YouTube Video tutorial on Jekyll](https://youtu.be/F8iOU1ci19Q)

> Note: CRIPT Scripts uses [just the docs](https://just-the-docs.github.io/just-the-docs/) Jekyll theme

### How to Start Jekyll Server
1. to run the Jekyll website locally please run the following command within the terminal
```bash
bundle exec jekyll serve
``` 
1. if you open your browser and paste in `http://127.0.0.1:4000/` in the URL bar at the top, you should see CRIPT Scripts loaded locally on your computer
    * The URL will also be shown within the terminal as well
> This is great way to preview your changes on your computer before uploading it to the website

### How to Stop Jekyll Server
To Stop the Jekyll Local Server:
**Windows:** `ctrl` + `c`
**Apple & Linux:** `cmd` + `c`

---

## Updating CRIPT Scripts

### Basics
The language that CRIPT Scripts files are written is [Markdow](https://www.markdownguide.org/getting-started/) although [HTML](https://developer.mozilla.org/en-US/docs/Web/HTML) can be added to where necessary

within the root directory there is an `index.md` this is the file that will be displayed upon landing on [CRIPT Scripts website](https://criptscripts.org/)

### Layout
```md
---
layout: default
title: Scripts
has_children: true
---
```
> the above is written in [YAML](https://yaml.org/) that sets the settings for that page. [More on YAML](https://www.redhat.com/en/topics/automation/what-is-yaml).

* `layout` The above code says that the layout of each page will be default
    > Note: I have never needed to change the layout and keeping it as default works fine
* `title` The title section is the title that will appear on the browser tab and on the side in the Table of Contents

![CRIPT Scripts title section chrome](https://user-images.githubusercontent.com/26590757/231316044-cbf5a117-35d5-405e-9b72-25623a84822f.png)

* `has_children` This says whether there will be pages under this tab or if this is a single page

> Note: It takes some time for the server to update locally and the changes to be reflected

### Adding CRIPT Sections
> More documentation to come📄

### Adding CRIPT Pages to Sections
> More documentation to come📄

#### Responding with Files vs GitHub link
It is more preferable to respond with a link when possible. 
This is because most users would rather just download and look at the files they need instead of going to a GitHub repository, navigating it, 
and getting to the correct file

> More documentation to come📄


---

## How to Publish Your Changes
After you are satisfied with your changes you can push to a new branch.

Merging your branch to [Master branch](https://github.com/C-Accel-CRIPT/criptscripts) or pushing to it directly will trigger a [GitHub workflow](https://github.com/C-Accel-CRIPT/criptscripts/actions) that will build the CRIPT Scripts website and deploy it to [CRIPT Scripts](https://criptscripts.org/)
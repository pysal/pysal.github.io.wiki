This page briefly describes the procedures to follow if you want to edit the [`pysal.github.io`](http://pysal.github.io) website. The website has been setup to work with `jekyll`, a static website generator that is very lightweight, creates beautiful pages using mostly markdown files and works seamlessly with Github.

As a general rule, we subscribe to the same collaboration model followed in PySAL and adopted from the standard set of Github procedures (see [this](https://github.com/pysal/pysal/wiki/GitHub-Standard-Operating-Procedures) link for reference). This means that, if you want to parcitipate, you'll have to fork the repo and work on your copy, issueing Pull Requests (PRs) into the official repo (a.k.a. this one).

## Building the page locally / dependencies

It is strongly recommended that you always build the page locally before pushing changes that will go into a PR. To be able to build the page on your machine, you'll need [`jekyll`](http://jekyllrb.com/). Go to the official website for instructions on how to install it.

Assuming you have `jekyll` installed, navigate to the folder of the repo:

```bash
cd path/to/pysal.github.io
```
And run the jekyll built-in mini server:

```bash
jekyll serve --watch
```

This builds the page and makes it accessible from your browser at http://0.0.0.0:4000/ The first time it is built, a new subfolder is created in the the repository named `_site`. This contains a static html version of the page (you can even just open the html files in there). The `--watch` flag keeps jekyll running and "listening" for new changes in any of the files. Whenever there is one, it rebuilds the site (refresh your browser to see changes).

## Structure of the website

The page is composed of both html and markdown files you can find either in the main folder or under `_includes`. All of these get processed into only html files (that go into `_site`) when the page is built by jekyll.

**IMPORTANT**: never edit any file under `_site` because it'll get dynamically overwritten next time the site is built.

## Editing the website

There are two ways to edit the website:

* Locally (recommended): make changes to the files, build locally and, when you're happy with the output, commit, push and issue a PR.
* Online: change the files (html or markdown) online in your fork and issue a PR. This is possible because `jekyll` works on Githubs servers and rebuilds the page anytime there are changes pushed to it. However this is strongly discouraged because you can't see the result of the changes until the page gets built remotely.

Pages that are supposed to be edited with certain frequency have been set up so all you need to edit is a markdown file. This gets translated and inserted in the html when the page is built. Editable markdown files are under `_includes`:

* `funding.md`
* `grid.md`
* `index.md`
* `news.md`
* `upcoming_events.md`

There are also html versions of those pages in the main directory, but they only contain the shell of the page, the contents are meant to be included through the markdown.

### Adding a new image to the grid page

For the most part, you will only want to edit content in the markdown files (a new item in news, an upcoming event, etc.). Those are straightforward edits as it only involves changing a markdown file. 

Adding a new element to the gallery is a bit trickier because, for the moment, the item needs to be added to the html file. However, it is still not very complicated. Here are the steps:

* Come up with an image that will represent the link in the gallery (take a look at those already [in place](http://pysal.github.io/grid.html) to get a sense) and place it on the `grid_cards` folder.
* Open `grid.html`. The blurb you want to edit is marked between the following two comments:
```html
<!-- Edit here to add a new image to the grid!!! -->
<!-- -------------------------------------------- -->
```
* A new image in the grid will look like the following:
```html
<a
    href="http://nbviewer.ipython.org/gist/darribas/9943372"><img src="grid_cards/isp_corr.png" border="0" alt="Spatial corr" width="50%"
     /></a>
```
First goes the url where you'll go when you click on the image, then the path to the image, the name that will appear if the image can't load and the width (which we set always to 50% so we have two columns of cards in the gallery).
* **IMPORTANT**: Make sure that elements in the list are linked so they can appear in two aligned columns. To do that, make sure you start the new bullet point on the same line as the previous ends. If you do that, the "connecting" line should look like:
```html
/></a><a
```
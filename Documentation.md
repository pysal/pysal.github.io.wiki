This site is built using [Github Pages](http://pages.github.io) and [Jekyll](http://jekyllrb.com/).

##Updating the Website

To add to Upcoming Events, News, or Funding, edit their [markdown](http://daringfireball.net/projects/markdown) files in the `/_includes` directory.

##Building the Website Locally

To build and serve the website locally, you must have [Jekyll](http://jekyllrb.com/) and [rdiscount](http://github.com/davidfstr/rdiscount) installed. Both of these packages require [Ruby 1.9.2](https://www.ruby-lang.org/en/downloads/). 

To build the website locally, first clone the repository to your computer:

`git clone https://github.com/pysal/pysal.github.io.git && cd ./pysal.github.io`

Then, install jekyll and rdiscount:

`sudo gem install jekyll rdiscount`

Finally, run Jekyll tjeko serve the website. 
Add the `--watch` tag if you would like to have jekyll monitor the directory for changes and update the site:

`jekyll serve --watch`

To view, open `http://localhost:4000` in your web browser of choice
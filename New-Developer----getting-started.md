#FoodOasisLA New Developer Guide

## The Gist

Surely you've already visited the site at <https://foodoasis.la/>.  Click on the search bar, type in a zip code (around L.A.) and you should see a map with the food resources we've already identified.

foodoasis.la is actually a [Github Pages](https://pages.github.com/) static website.  That means there is no backend!  The source for the static pages are in the [site](https://github.com/foodoasisla/site) repository.  If you make pull requests, they will probably be to the site repository.  All the data in the site repository is processed by [Jekyll](https://jekyllrb.com/) and output into the [foodoasis.la](https://github.com/foodoasisla/foodoasis.la) repository.  When visitors interact with foodoasis.la, they are actually hitting a github server, and drawing html, javascript and CSS files out of the foodoasis.la script.  Thus, you can think of the site repository as the staging repository, and the foodoasis.la as the live repository.  _Don't make changes directly to the foodoasis.la repository, but even if you do they will be clobbered the next time jekyll runs._(IS THIS TRUE?)


The site repository includes several types of files:

* Markup files -- HTML or Markdown (.md files)
* Data files -- in various formats -- CSV, TSV (tab-separated values), JSON, YAML.  There is also data in some of the Markdown files, for example [here](https://raw.githubusercontent.com/foodoasisla/site/master/_community-garden/arleta.md).
* Code -- Javascript and CSS.  Also, some of the HTML and JS files are really code for the [Liquid](https://shopify.github.io/liquid/) templating language.




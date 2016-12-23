# How to hack on this project

Before starting work on this project, you need to have Ruby installed on your system.  That is beyond the scope of this document.

1. Fork the [hackathon repo](https://github.com/Unallocated/hackathon)
1. Clone your repo and cd into its directory
 - `git@github.com:$YOUR_USERNAME/hackathon.git && cd hackathon`
2. Install bundler
 - `gem install bundler`
3. Checkout the github pages branch
 - `git checkout gh-pages`
4. Install the needed dependencies
 - `bundle install`
5. Hack on the site 
 - [Here are the jekyll docs](https://jekyllrb.com/docs/quickstart/) which describe how to do that
6. Commit your changes and push them back to github with 
 - `git push origin gh-pages`
7. Open a PR on the [main Unallocated repo](https://github.com/Unallocated/hackathon)

### Preparation:

Get a local copy of fossasia.github.io (fork and clone).  There is a file called 'Gemfile' in the root, this is required for installing and configuring the gem.

### Steps:

Install node.js and Ruby.

node.js: http://nodejs.org/

Ruby: https://www.ruby-lang.org/en/downloads/

Once you get everything ready, it's time to start.
In your command line, run `gem install bundler`

Next, navigate to the fossasia.github.io directory, where the Gemfile is located. Run `bundle install` in the command line. It install dependencies for the github-pages gem. The full list of dependencies can be found [here](https://github.com/github/pages-gem#list-dependency-versions).

When you succeed, you should see at the end of your command lines <br />`Using bundler 1.7.11` <br />`Your bundle is complete!` <br />`Use 'bundle show [gemname]' to see where a bundled gem is installed.` <br />Run `bundle exec jekyll serve` and the repo will be compiled and run just like Github would do. Visit localhost:4000 to see your page. 

### Common difficulties encountered

If you encounter `SSL_connect returned=1 errno=0 state=SSLv3 read server certificate B: certificate verify failed `, you can change `source 'https://rubygems.org'` into `source 'https://rubygems.org'` in Gemfile. If the problem still exists, you can take a look at this stakeoverflow article about [Certificate Verify Failed](http://stackoverflow.com/questions/27262582/i-get-certificate-verify-failed-on-installing-bundler-for-ruby-on-rails-on-wi)

During `bundle install`, if you encounter `Gem::InstallError: The 'RedCloth' native gem requires installed build tools.` As told by the insructions, you can download DevKit from http://rubyinstaller.org/downloads and follow the instructions at http://github.com/oneclick/rubyinstaller/wiki/Development-Kit

If you see `Gem::Ext::BuildError: ERROR: Failed to build gem native extension.` and <br />`An error occurred while installing rdiscount (2.1.7), and Bundler cannot
continue.` <br />`Make sure that 'gem install rdiscount -v '2.1.7'' succeeds before bundling.` <br />You should try to run `gem install rdiscount -v`, sometimes it would succeed and bundilng could continue successfully.
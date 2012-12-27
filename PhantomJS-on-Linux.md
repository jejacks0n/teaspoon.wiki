This page is to help get PhantomJS running on Linux.

First, for some reason that I don't understand it seems that phantomjs.rb doesn't properly depend on phantomjs-linux. If you understand what's wrong there please contribute a fix to the [phantomj.rb project](https://github.com/westoque/phantomjs.rb).

Because of this you'll probably have to include the `phantomjs-linux` gem in your Gemfile.

It's also been reported that since the bin file included with phantomjs-linux is compiled for 32bit versions you may have to `sudo apt-get install ia32-libs` (check [this issue](https://github.com/modeset/teabag/issues/17)).



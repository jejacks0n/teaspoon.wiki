It was recently pointed out to me that in simple use cases Teaspoon isn't as simple as it could be. In theory we would like you to be able to drop in the gem and get going without anything else, but it's not setup quite like that.  This article explains how you can use Teaspoon to better outline your dependency chain and why we've set it up like this.

If you don't care about this sort of thing and you have a simple setup you can simply leave the `= require application.js` in your spec helper.

## Your Dependency Chain

Back before the rise of the asset pipeline concept you probably put script tags in for all of your javascripts unless you had a custom build process.  Then along came Sprockets (there were others, like Jammit, etc.), and they provided ways to "compile" your assets down into a single file, or files optimized for various parts of your site.  This was awesome, and I think brought javascript more in line with other languages.

Long story short, we can and should be declaring our dependencies for a given file at the top of that file.  I still see a lot of "manifests" in application.js -- where anything and everything is required.  And while this works, and isn't a cardinal sin or anything, I think we should take a step back and consider utilizing a better way to declare our dependencies.

I'm not a fan of RequireJS and CommonJS because they're actually more complex than needed if you're using something like Sprockets.

If we require our dependencies in our implementation files where they're needed, we can run one off specs that properly require spec_helper and the file(s) we're testing.  Which can give us a huge performance increase on large projects where compilation from coffeescript to javascript is happening.

Here's an example setup that I like:

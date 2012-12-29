There really are some great resources out there for testing Javascript these days, and many of them integrate nicely with Rails. Though, over the past 4 years this hasn't been entirely true, and we've changed test runners no less than 4 times in about as many years.

There was blueridge, and then we used jasmine-rails, and Evergreen, and finally Jasminerice. While each of these were/are good projects (and their development much appreciated), there was always some feature that we wanted and weren't able to get into the projects -- I tried to / contributed to no less than two of the projects mentioned.

At the end of the day, problems still remained. Most of the libraries were either too simplistic in nature (only allowed running from the browser/no configuration), or were too complicated -- using guard etc. and most focusing on only one test framework.

I wanted really good Rails asset pipeline support. Wouldn't it be great if the tests were easy to run in CI? Wouldn't it be great if we could group tests into suites? I wish we could write our own formatters and reporters. Teabag was born of the desire for solutions to those things.

On a tangent, one library worth noting is [Konacha](https://github.com/jfirebaugh/konacha), which we stumbled across only after Teabag was mostly done. In hindsight I wish I would've been able to give Konacha a try before starting Teabag -- either way I could instantly see the correlations between what Konacha is trying to solve and the issues I wanted to address as well. It's a good project worth checking out.

I want to get people working on these problems. I want Javascript to be a first class citizen in Rails, to be tested well (and easily). It's starting to head in that direction, and I want any project that's helping that to be recognized and either taken from, or contributed to. In a standards friendly way so I don't have to rewrite half of my specs every time one of the projects falls by the wayside.

The thing that had initially spawned Teabag was that Evergreen dependencies were out of date, and the project looked/looks? to be unmaintained. I had specifically been looking for Jasmine solutions because I was trying to update a project that has a ton of Jasmine specs, and was important to have running on CI. I wasn't thrilled with any of the existing prospects. It wasn't until after I started on the project that I played around with Mocha (being delightfully surprised), so we added support for it. QUnit was added near the end to help match a more TestUnit sort of practice.

There it is.. and here's a list of other projects worth investigating. If I missed one please let me know.

- [Konacha](https://github.com/jfirebaugh/konacha)
- [Jasminerice](https://github.com/bradphelan/jasminerice)
- [Evergreen](https://github.com/jnicklas/evergreen)
- [jasmine-rails](https://github.com/searls/jasmine-rails)
- [guard-jasmine](https://github.com/netzpirat/guard-jasmine)

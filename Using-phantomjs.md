Teaspoon will use phantomjs by default. Most of the time this should just work. 

If phantomjs is found on your system it will be used, otherwise the phantomjs.rb gem will be used.

## Troubleshooting

### Path Issues

Some Linux systems are are not detecting the path to an installed phantomjs binary.  

If after [installing phantomjs](http://phantomjs.org/download.html), it is still not being detected on your platform, you can set the `PHANTOMJS_BIN` environment variable.

Example:

```bash
PHANTOMJS_BIN=/usr/local/bin/phantomjs bundle exec teaspoon
```

You can check out [this issue](https://github.com/modeset/teaspoon/issues/17) for more information.

### Older Package Versions

The package manager on some Linux systems installs an old version of phantomjs.  If a phantomjs problem is encountered, try installing the latest version directly from [phantomjs.org](http://phantomjs.org/download.html). 

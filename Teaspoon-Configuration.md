### General Configuration Directives

<dl>

<dt> mount_at </dt><dd>
  Determines where the Teaspoon routes will be mounted. Changing this to "/jasmine" would allow you to browse to <code>http://localhost:3000/jasmine</code> to run your tests.<br/><br/>

  <b>default:</b> <code>"/teaspoon"</code>
</dd>

<dt> root </dt><dd>
  Specifies the root where Teaspoon will look for files. If you're testing an engine using a dummy application it can be useful to set this to your engines root (e.g. <code>Teaspoon::Engine.root</code>).<br/>
  <b>Note:</b> Defaults to <code>Rails.root</code> if nil.<br/><br/>

  <b>default:</b> <code>nil</code>
</dd>

<dt> asset_paths </dt><dd>
  Paths that will be appended to the Rails assets paths.<br/>
  <b>Note:</b> Relative to <code>root</code> defined above.<br/><br/>

  <b>default:</b> <code>["spec/javascripts", "spec/javascripts/stylesheets", "test/javascripts", "test/javascripts/stylesheets"]</code>
</dd>

<dt> fixture_paths </dt><dd>
  Fixtures are rendered through a controller, which allows using HAML, RABL/JBuilder, etc. Files in this path will be rendered as fixtures.<br/><br/>

  <b>default:</b> <code>["spec/javascripts/fixtures", "test/javascripts/fixtures"]</code>
</dd>

</dl>

### Suite Configuration Directives

<dl>

<dt> use_framework(name[, version]) </dt><dd>
  Specify the framework and optionally version you would like to use. This will do some basic setup for you -- which you can override with the directives below. This should be specified first, as it can override other directives.<br/><br/>
  <b>Note:</b> If no version is specified, the latest is assumed.<br/><br/>

  <b>available:</b> jasmine, mocha, qunit<br/>
  <b>version:</b> run <code>rake teaspoon:info</code> for available framework versions.<br/>
  <b>default:</b> <code>[no default]</code>
</dd>

<dt> matcher </dt><dd>
  Specify a file matcher as a regular expression and all matching files will be loaded when the suite is run. These files need to be within an asset path. You can add asset paths using the `config.asset_paths`.<br/>
  <b>Note:</b> Can be set to <code>nil</code> to match no files.<br/><br/>

  <b>default:</b> <code>"{spec/javascripts,app/assets}/**/*_spec.{js,js.coffee,coffee}"</code>
</dd>

<dt> helper </dt><dd>
  This suites spec helper, which can require additional support files. This file is loaded before any of your test files are loaded.<br/><br/>

  <b>default:</b> <code>"spec_helper"</code>
</dd>

<dt> javascripts </dt><dd>
  The core Teaspoon javascripts. If you're using the `use_framework` directive this will be set based on that, but it can be useful to provide an override to use a custom version of a test framework.<br/>
  <b>Note:</b> It's recommended you use this as a last resort, as you can require support libraries from your spec helper.<br/>

  <b>default:</b> <code>[]</code>
</dd>

<dt> stylesheets </dt><dd>
  You can include your own stylesheets if you want to change how Teaspoon looks.<br/>
  <b>Note:</b> Spec related CSS can and should be loaded using fixtures.<br/><br/>

  <b>default:</b> <code>["teaspoon"]</code>
</dd>

<dt> boot_partial </dt><dd>
  Partial to be rendered in the head tag of the runner. You can use the provided ones or define your own by creating a `_boot.html.erb` in your fixtures path, and adjust the config to `"/boot"` for instance.<br/><br/>

  <b>available:</b> boot, boot_require_js<br/>
  <b>default:</b> <code>"boot"</code>
</dd>

<dt> body_partial </dt><dd>
  Partial to be rendered in the body tag of the runner. You can define your own to create a custom body structure if needed.<br/><br/>

  <b>default:</b> <code>"body"</code>
</dd>

<dt> hook(name, &block) </dt><dd>
  You can define hooks that can be executed at spec run time. These can be used to do data setup/teardown or other various tasks that might need to be completed for a test run. There's more complete information in the [Hooks](#hooks) section.<br/><br/>

  <b>default:</b> <code>{}</code>
</dd>

<dt> expand_assets </dt><dd>
  Determine whether specs loaded into the test harness should be embedded as individual script tags or concatenated into a single file. Similar to Rails' asset <code>debug: true</code> and <code>config.assets.debug = true</code> options. By default, Teaspoon expands all assets to provide more valuable stack traces that reference individual source files.<br/><br/>

  <b>default:</b> <code>true</code>
</dd>

<dt> js_extensions </dt><dd>
  A list of non-.js file extensions Teaspoon should consider JavaScript files. When expanding assets (with <code>expand_assets</code> set to <code>true</code>), Teaspoon must convert extensions to <code>.js</code>. This is a list of extensions to substitute for <code>.js</code>.<br/><br/>

  <b>default:</b> <code>[/(\.js)?.coffee/, /(\.js)?.es6/, ".es6.js"]</code>
</dd>

</dl>

### Console Runner Specific

These configuration directives are applicable only when running via the rake task or command line interface. These directives can be overridden using the command line interface arguments or with ENV variables when using the rake task.

<dl>

<dt> driver </dt><dd>
  Specify which headless driver to use. Supports <a href="http://phantomjs.org">PhantomJS</a>, <a href="http://seleniumhq.org/docs/03_webdriver.jsp">Selenium Webdriver</a> and <a href="https://github.com/thoughtbot/capybara-webkit">Capybara Webkit</a>.<br/><br/>

  <a href="https://github.com/modeset/teaspoon/wiki/Using-PhantomJS">Using PhantomJS</a>.<br/>
  <a href="https://github.com/modeset/teaspoon/wiki/Using-Selenium-WebDriver">Using Selenium WebDriver</a><br/><br/>
  <a href="https://github.com/modeset/teaspoon/wiki/Using-Capybara-Webkit">Using Capybara Webkit</a><br/><br/>

  <b>available:</b> :phantomjs, :selenium, :capybara_webkit<br/>
  <b>default:</b> <code>:phantomjs</code>

  <ul>
    <li>CLI: -d, --driver DRIVER</li>
    <li>ENV: DRIVER=[DRIVER]</li>
  </ul>
</dd>

<dt> driver_options </dt><dd>
  Specify additional options/switches for the driver.<br/><br/>

  <a href="https://github.com/modeset/teaspoon/wiki/Using-PhantomJS">Using PhantomJS</a>.<br/>
  <a href="https://github.com/modeset/teaspoon/wiki/Using-Selenium-WebDriver">Using Selenium WebDriver</a><br/><br/>
  <a href="https://github.com/modeset/teaspoon/wiki/Using-Capybara-Webkit">Using Capybara Webkit</a><br/><br/>

  <b>default:</b> <code>nil</code>

  <ul>
    <li>CLI: --driver-options OPTIONS</li>
    <li>ENV: DRIVER_OPTIONS=[OPTIONS]</li>
  </ul>
</dd>

<dt> driver_timeout </dt><dd>
  Specify the timeout for the driver. Specs are expected to complete within this time frame or the run will be considered a failure. This is to avoid issues that can arise where tests stall.<br/><br/>

  <b>default:</b> <code>180</code>

  <ul>
    <li>CLI: --driver-timeout SECONDS</li>
    <li>ENV: DRIVER_TIMEOUT=[SECONDS]</li>
  </ul>
</dd>

<dt> server </dt><dd>
  Specify a server to use with Rack (e.g. thin, mongrel). If nil is provided Rack::Server is used.<br/><br/>

  <b>default:</b> <code>nil</code>

  <ul>
    <li>CLI: --server SERVER</li>
    <li>ENV: SERVER=[SERVER]</li>
  </ul>
</dd>

<dt> server_port </dt><dd>
  Specify a port to run on a specific port, otherwise Teaspoon will use a random available port.<br/><br/>

  <b>default:</b> <code>nil</code>

  <ul>
    <li>CLI: --server-port PORT</li>
    <li>ENV: SERVER_PORT=[PORT]</li>
  </ul>
</dd>

<dt> server_timeout </dt><dd>
  Timeout for starting the server in seconds. If your server is slow to start you may have to bump this, or you may want to lower this if you know it shouldn't take long to start.<br/><br/>

  <b>default:</b> <code>20</code>

  <ul>
    <li>CLI: --server-timeout SECONDS</li>
    <li>ENV: SERVER_TIMEOUT=[SECONDS]</li>
  </ul>
</dd>

<dt> fail_fast </dt><dd>
  Force Teaspoon to fail immediately after a failing suite. Can be useful to make Teaspoon fail early if you have several suites, but in environments like CI this may not be desirable.<br/><br/>

  <b>default:</b> <code>true</code>

  <ul>
    <li>CLI: -F, --[no-]fail-fast</li>
    <li>ENV: FAIL_FAST=[true/false]</li>
  </ul>
</dd>

<dt> formatters </dt><dd>
  Specify the formatters to use when outputting the results.<br/>
  <b>Note:</b> Output files can be specified by using <code>"junit>/path/to/output.xml"</code>.<br/><br/>

  <b>available:</b> dot, documentation, clean, json, junit, pride, rspec_html, snowday, swayze_or_oprah, tap, tap_y, teamcity<br/>
  <b>default:</b> <code>"dot"</code>

  <ul>
    <li>CLI: -f, --format FORMATTERS</li>
    <li>ENV: FORMATTERS=[FORMATTERS]</li>
  </ul>
</dd>

<dt> color </dt><dd>
  Specify if you want color output from the formatters.<br/><br/>

  <b>default:</b> <code>true</code>

  <ul>
    <li>CLI: -c, --[no-]color</li>
    <li>ENV: COLOR=[true/false]</li>
  </ul>
</dd>

<dt> suppress_log </dt><dd>
  Teaspoon pipes all console[log/debug/error] to $stdout. This is useful to catch places where you've forgotten to remove them, but in verbose applications this may not be desirable.<br/><br/>

  <b>default:</b> <code>false</code>

  <ul>
    <li>CLI: -q, --[no-]suppress-log</li>
    <li>ENV: SUPPRESS_LOG=[true/false]</li>
  </ul>
</dd>

<dt> use_coverage </dt><dd>
  Specify that you always want a coverage configuration to be used.<br/><br/>

  <b>default:</b> <code>nil</code>

  <ul>
    <li>CLI: -C, --coverage=CONFIG_NAME</li>
    <li>ENV: USE_COVERAGE=[CONFIG_NAME]</li>
  </ul>
</dd>

</dl>

### Coverage Configuration Directives

<dl>

<dt> reports </dt><dd>
  Which coverage reports Istanbul should generate. Correlates directly to what Istanbul supports.<br/><br/>

  <b>available:</b> text-summary, text, html, lcov, lcovonly, cobertura, teamcity<br/>
  <b>default:</b> <code>["text-summary", "html"]</code>
</dd>

<dl>

<dt> output_path </dt><dd>
  The path that the coverage should be written to - when there's an artifact to write to disk.<br/>
  <b>Note:</b> Relative to <code>config.root</code>.<br/><br/>

  <b>default:</b> <code>"coverage"</code>
</dd>

<dl>

<dt> ignore </dt><dd>
  Assets to be ignored when generating coverage reports. Accepts an array of filenames or regular expressions. The default excludes assets from vendor, gems and support libraries.<br/><br/>

  <b>default:</b> <code>[%r{/lib/ruby/gems/}, %r{/vendor/assets/}, %r{/support/}, %r{/(.+)_helper.}]</code>
</dd>


<dl>

<dt> statements </dt><dd>
  Specify a statement threshold. If this coverage threshold isn't met the test run will fail. (0-100) or nil.<br/><br/>

  <b>default:</b> <code>nil</code>
</dd>

<dl>

<dt> functions </dt><dd>
  Specify a function threshold. If this coverage threshold isn't met the test run will fail. (0-100) or nil.<br/><br/>

  <b>default:</b> <code>nil</code>
</dd>

<dl>

<dt> branches </dt><dd>
  Specify a branch threshold. If this coverage threshold isn't met the test run will fail. (0-100) or nil.<br/><br/>

  <b>default:</b> <code>nil</code>
</dd>

<dt> lines </dt><dd>
  Specify a line threshold. If this coverage threshold isn't met the test run will fail. (0-100) or nil.<br/><br/>

  <b>default:</b> <code>nil</code>
</dd>

</dl>
    yourself@pkgtstvid:~/projects/helloworld$ starrynight generate-autoconfig --trace=debug | bunyan
    This command should be run in the root of an application.
    [2015-07-27T09:39:15.219Z] ERROR: starrynight/2169 on pkgtstvid: No, not really an error but you supplied --trace=debug
    [2015-07-27T09:39:15.224Z] DEBUG: starrynight/2169 on pkgtstvid:
        autoConfigObject { starrynight: { version: '3.2.65' },
          nightwatch: { version: '0.7.6' },
          src_folders: [ './tests/nightwatch/walkthroughs' ],
          output_folder: './tests/nightwatch/reports',
          custom_commands_path: 
           [ './tests/nightwatch/commands',
             './tests/nightwatch/commands/api/entry',
             './tests/nightwatch/commands/api/meteor',
             './tests/nightwatch/commands/actions',
             './tests/nightwatch/commands/components',
             './tests/nightwatch/commands/methods' ],
          custom_assertions_path: [ './tests/nightwatch/assertions' ],
          globals_path: './tests/nightwatch/globals.json',
          selenium: 
           { start_process: true,
             server_path: '${npm_config_prefix}/lib/node_modules/starrynight/node_modules/selenium-server-standalone-jar/jar/selenium-server-standalone-2.45.0.jar',
             log_path: 'tests/nightwatch/logs',
             host: '127.0.0.1',
             port: 4444,
             cli_args: { 'webdriver.chrome.driver': '${npm_config_prefix}/lib/node_modules/starrynight/node_modules/chromedriver/bin/chromedriver' } },
          test_settings: 
           { default: 
              { launch_url: 'http://localhost:5000',
                selenium_host: '127.0.0.1',
                selenium_port: 4444,
                pathname: '/wd/hub',
                silent: true,
                disable_colors: false,
                firefox_profile: false,
                ie_driver: '',
                screenshots: [Object],
                desiredCapabilities: [Object],
                exclude: './tests/nightwatch/unittests/*' },
             phantomjs: { desiredCapabilities: [Object] },
             unittests: 
              { selenium: [Object],
                filter: './tests/nightwatch/unittests/*',
                exclude: '' } } }
    [2015-07-27T09:39:15.226Z]  INFO: starrynight/2169 on pkgtstvid: Updating .meteor/nightwatch.json with file paths.
    [2015-07-27T09:39:15.226Z]  INFO: starrynight/2169 on pkgtstvid: ------------------------------------------
    [2015-07-27T09:39:15.226Z]  INFO: starrynight/2169 on pkgtstvid: Searching files for .test directories.... 
    [2015-07-27T09:39:15.312Z] DEBUG: starrynight/2169 on pkgtstvid:
        autoConfigObject { starrynight: { version: '3.2.65' },
          nightwatch: { version: '0.7.6' },
          src_folders: [ './tests/nightwatch/walkthroughs' ],
          output_folder: './tests/nightwatch/reports',
          custom_commands_path: 
           [ './tests/nightwatch/commands',
             './tests/nightwatch/commands/api/entry',
             './tests/nightwatch/commands/api/meteor',
             './tests/nightwatch/commands/actions',
             './tests/nightwatch/commands/components',
             './tests/nightwatch/commands/methods' ],
          custom_assertions_path: [ './tests/nightwatch/assertions' ],
          globals_path: './tests/nightwatch/globals.json',
          selenium: 
           { start_process: true,
             server_path: '${npm_config_prefix}/lib/node_modules/starrynight/node_modules/selenium-server-standalone-jar/jar/selenium-server-standalone-2.45.0.jar',
             log_path: 'tests/nightwatch/logs',
             host: '127.0.0.1',
             port: 4444,
             cli_args: { 'webdriver.chrome.driver': '${npm_config_prefix}/lib/node_modules/starrynight/node_modules/chromedriver/bin/chromedriver' } },
          test_settings: 
           { default: 
              { launch_url: 'http://localhost:5000',
                selenium_host: '127.0.0.1',
                selenium_port: 4444,
                pathname: '/wd/hub',
                silent: true,
                disable_colors: false,
                firefox_profile: false,
                ie_driver: '',
                screenshots: [Object],
                desiredCapabilities: [Object],
                exclude: './tests/nightwatch/unittests/*' },
             phantomjs: { desiredCapabilities: [Object] },
             unittests: 
              { selenium: [Object],
                filter: './tests/nightwatch/unittests/*',
                exclude: '' } } }
    [2015-07-27T09:39:15.317Z]  INFO: starrynight/2169 on pkgtstvid: Writing .meteor/nightwatch.json
    [2015-07-27T09:39:15.317Z] DEBUG: starrynight/2169 on pkgtstvid: writeJson result is : undefined

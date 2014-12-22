After switching to ui-route instead of angulars default ngRoute, none of my tests were working anymore.

Eventhough I used bower to install angular-ui-route with `sudo bower install angular-ui-route`, I still had to manually add angular-ui-route.js to the `karma.conf.js` like so:
```
    files: [
      'bower_components/angular/angular.js',
       ...
      'bower_components/angular-ui-router/release/angular-ui-router.js',
       ...
      'test/spec/**/*.js'
    ],
```

## Learned
`Bower install` does not add the library to your karma.conf.js.
## Dependency management
* npm `npm install`
* [npm scripts](https://docs.npmjs.com/misc/scripts)
* ~~Dependencies with Bower: Bower is in hiatus and adds a layer in the build process for no apparent reason.~~

## Develop
`npm dev`

## CI/CD
* Travis: [getting started](https://docs.travis-ci.com/user/getting-started/) and then check the specific language you use (e.g. [Javascript](https://docs.travis-ci.com/user/languages/javascript-with-nodejs)).
    * [To deploy in Heroku](https://docs.travis-ci.com/user/deployment/heroku/) NB: make sure you have a Heroku app already with the correct name. Troubleshoot triggering a build from Github, checking the build logs in Travis or `heroku run bash` from the Heroku console.
    * [The Travis build lifecycle](https://docs.travis-ci.com/user/customizing-the-build#The-Build-Lifecycle)

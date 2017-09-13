## Build tool with npm
* Install deps: `npm install`
* Develop: `npm dev`
* Start web app: `npm start`
* [Intro](https://medium.com/javascript-training/introduction-to-using-npm-as-a-build-tool-b41076f488b0)
    * [Scripts for Sass compilation](https://github.com/hellobrian/sass-recipes/tree/master/node-sass)
* [npm scripts lifecycle](https://docs.npmjs.com/misc/scripts)
* ~~Dependencies with Bower: Bower is in hiatus and adds a layer in the build process for no apparent reason.~~

## CI/CD
* Travis: [getting started](https://docs.travis-ci.com/user/getting-started/) and then check the specific language you use (e.g. [Javascript](https://docs.travis-ci.com/user/languages/javascript-with-nodejs)).
    * [To deploy in Heroku](https://docs.travis-ci.com/user/deployment/heroku/) NB: make sure you have a Heroku app already with the correct name. Troubleshoot triggering a build from Github, checking the build logs in Travis or `heroku run bash` from the Heroku console.
    * [The Travis build lifecycle](https://docs.travis-ci.com/user/customizing-the-build#The-Build-Lifecycle)

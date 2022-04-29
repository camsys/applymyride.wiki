Applymyride
================

The app doesn't use ruby directly, but the build process requires the haml rubygem be installed as haml is used to create the html views. (This should work with ruby version > 2.1 and < 3.0, but see below* if < 2.5)

You may need to install node.js first (e.g. `brew install node` on Mac, the latest version should run correctly now).

+ `sudo gem install haml -v '~> 4.0'` (haml 5 will not work)
    
    Ensure if you have multiple haml versions installed, that the package uses version 4. Other versions may need to be uninstalled to accommodate for this.

+ `sudo gem install compass`

+ `npm install`

+ `sudo npm install -g grunt`

+ `sudo npm install -g bower`

+ `bower install`

+ `grunt serve` (to test if it's working)

\* If your ruby version is < 2.5, you'll need to first install libssl 1.0: `brew install rbenv/tap/openssl@1.0`, then you'll need to install your version of ruby with the correct command depending on whether you use rbenv or rvm:
+ ``rvm install 2.3.8 -C --with-openssl-dir=`brew --prefix openssl@1.0\` ``
+ RUBY_CONFIGURE_OPTS="--with-openssl-dir=$(brew --prefix openssl@1.0)" rbenv install 2.3.8

Developer Productivity And AngularJS
================
Note that AngularJS is **NOT** interchangeable with Angular. AngularJS refers to Angular v1.x while Angular just refers to any version of Angular over v1.x. You can see the differences in the [AngularJS To Angular article](https://angular.io/guide/ajs-quick-reference) in the official Angular docs. The [AngularJS documentation](https://docs.angularjs.org/guide) has also been linked for your reference.

That said, below are some dev tools to help debug the app:
- Ng-inspect
  - [Firefox](https://addons.mozilla.org/en-US/firefox/addon/ng-inspect/)
  - [Chrome](https://chrome.google.com/webstore/detail/ng-inspect-for-angularjs/cidepfmbgngpdapgncfhpecbdhmnnemf?hl=en-US)
- [Batarang(note there's no chrome version](https://chrome.google.com/webstore/detail/angularjs-batarang/ighdmehidhipcmcojjgiloacoafjmpfk?hl=en)

Deploy
================

+ install aws cli tools (http://docs.aws.amazon.com/cli/latest/userguide/installing.html)

+ retreive your AWS user account security keys (you may need to generate them if they don't already exist)

+ run  `aws configure`  to setup your AWS user security credentials (https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html#cli-configure-quickstart-config).

+ build the application with the command: `grunt --force`

+ execute one of the environment specific deployment scripts (eg. `./deploy.dev.sh`)

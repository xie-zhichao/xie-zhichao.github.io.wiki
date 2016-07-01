> npm install jshint gulp-jshint --save-dev
代替
> npm install gulp-jshint --save-dev
否则报出错误
> Cannot find module 'jshint/src/cli'
原因：
**package.json中列出的是jshint**

_【spalger】_
_TLDR jshint is a dependency of gulp-jshint, it is listed in the package.json. There is not one version of jshint that would make everyone happy. The purpose of semver is to prevent new versions from breaking your builds, please use it._
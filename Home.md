## 语言
[英语](https://github.com/DvShu/self-log '英语') | 简体中文
## 描述
基于 [log4js](https://log4js-node.github.io/log4js-node/index.html "log4js") 的日志记录.
### 安装
```
// npm
npm install self-log

// yarn
yarn add self-log
```
### 使用
#### 1. self-log
直接使用 `self-log`
```Javascipt
const SelfLog = require('self-log');
const selfLog = new SelfLog(filename);

# use self-log default category 'app'
selfLog.debug('debug')
selfLog.info('info')
selfLog.warn('warn')
selfLog.error('error')

# getLogger
const logger = SelfLog.getLogger('test');

logger.debug();
```
* filename: [String] - 可选; 日志文件路径; 如果传递了 *filename* 参数，`info` 级别以上的日志将会同时记录到控制台和文件。
* getLogger: 详细参考 [log4js-getLogger](https://log4js-node.github.io/log4js-node/api.html "log4js-getLogger") 的 *getLogger*
#### 2. self-log + log4js
使用 `self-log` 来进行配置，然后使用 `log4js` 进行日志记录。
##### 安装 log4js
``` Node
yarn add log4js
```
##### Use
```Node
const log4js = require('log4js');
new (require('self-log'))(filename);
const logger = log4js.getLogger('test');

logger.debug();
```
3. 在 `koa` 中使用
```Node
var koa = require('koa');
var selfLog = new (require('self-log'))('app');

var app = koa();
app.use(selfLog.requestLogger()); //Logs requests and responses.

app.use(function (ctx, next) {
  selfLog.info('Got a request from %s for %s', ctx.request.ip, ctx.path);
  return next();
});

app.listen(8000);
```
> 备注: `self-log` 不会记录对于静态资源请求的日志. Exclude `['js', 'css', 'jpg', 'png', 'html', 'ico', 'map']`.


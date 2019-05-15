# It's not for this repository 
--------

## 定制书写规范问题

### 代码规范
* `多使用Eslint, sassLint进行检查`
  - EsLint配置
  - sassLint配置
  - package.json配置
### 实践规范
* 命名规范
  - 文件，文件夹，路由使用横杠隔开命名，禁用大写
  - 变量，函数驼峰语义化命名
  - 每个view的模块入口文件都命名为index，样式与模板文件分
* 书写规范
  - [Vue规范](https://cn.vuejs.org/v2/style-guide/)，后续会丰富eslint的规则加强对vue代码的监测
  - 常量抽离到utils/constant.js
  - 复用的方法抽离到utils下
  - 复用的视图封装成组件放到components文件夹，并且新建一个文件夹（命名为组件的名称，里面应有一个index.js，一份样式文件，应至少包含一个vue文件）
  - form组件中都需要填上placeholder
  - 模态框都单独一个组件
  - 少用float，多用flex布局
  - 对象属性引用使用`.`符号
  - 引用对象的多个属性或者声明一个多属性对象时，尽量使用ES6大括号语法，而且尽量一行一个属性
  - 变量结构性赋值
  - assign和...，建议使用...
  - 熟悉运用map,filter,find,forEach,some,every,includes,reduce等用法
### 开发流程规范

* git的熟练使用
  - git stash转换分支开发
  - git commit -m 提交时使用中文注明提交日志
  - git tag 分版本开发要给分支打上tag，便于切换
* 代码注释
  - 大量的数据转换操作等复杂数据方法，需要注释
  - 未开发完成的功能也要及时注释
  - 对于封装好的组件 how to use 需要注释
  - 废弃的方法的注释及时删除
* WIKI
  - 暂时未定，后续补充一个repository去单独列出学习积累过程，开发规范，算法详解，ES新增语法详解.
# 代码分割（Code Splitting）

## 什么是代码分割？为什么要代码分割？

现在的前端开发流行SPA（Single Page Application），简而言之是整个页面只有一个HTML文件（Single Page），其中的内容完全由JS来控制。在这个开发模式下，JS的作用就从以前的**帮助和用户交互的辅助角色**变成了**绝对的核心**。于是，为了控制复杂度，保证项目成功率，在前端开发中，我们需要引入**软件工程**，（而不是像之前一样手工作坊式开发）。引入的措施中，需要注意以下三点：

- 引入React/Vue/Angular等前端框架

构建GUI一直是一个非常麻烦的工作，React等前端框架帮助用户管理视图，减少了开发者的负担

- 模块化。

通过`require`（CommonJS）或者`import`(ES Module)而不是直接在html写<script>标签来引用其他模块

- 拆分代码然后将所有文件打包。

通过webpack等工具将所有源代码打包成一个或者几个module，这样可以减少浏览器请求资源的次数，降低服务器和压力，也便于对依赖的模块的管理。在编译时，webpack将会根据每个文件的`import {} from '';`代码，分析各个文件（模块）的依赖关系，然后将所有文件打包成一个文件。

前两点会造成**JS的代码量和大小剧增**。老版本的[VicBlog前端](https://github.com/viccrubs/VicBlog-Frontend)打包后的文件高达**5 MB**。这听起来不是个问题，但是加上第三点就比较致命了：

**用户需要拿到整个JS文件才能看到网页**。

这带来了以下的问题：

- 降低用户访问速度。下载5 MB的文件还是需要一些时间的，并且执行这5 MB的JS也需要一定时间
- 浪费带宽。用户一次访问不需要用到所有功能。把所有文件一次性拿到本地是不必要的。

于是，代码分割（Code Splitting）被提出来的。它通过**把项目拆分为多个的chunk，各个chunk按需加载**，解决了以上的问题。

## 如何进行代码分割？

有一个[ES提案](https://tc39.github.io/process-document/)中提到了使用`import()`语法进行**动态导入ES模块**的功能。虽然这语法本来还没有成为标准，但是几乎打包工具（例如我们的webpack）都已经支持，并通过这一个语法实现了代码分割。

使用`import("path/to/module")`将会返回一个Promise对象，Promise对象resolve后是一个对象，其包含目标module中导出的（export）的值。

## 示例

使用webpack以及如下`webpack.config.js`

```js
const path = require('path');

module.exports = {
  mode: 'production',
  entry: {
    a: './a.js'
  },
  output: {
    chunkFilename: '[name].bundle.js',
    path: path.resolve(__dirname, 'dist')
  },
};

```

以下代码，使用webpack打包，将会把a.js和b.js打包成为**一个js文件**。运行打包后的js文件，输出B。

b.js
```js
export const CONST_B = "B";
```

a.js
```js
import { CONST_B } from './b';

console.log(CONST_B);
```

打包信息
```
Hash: 3d2aa1977d28bfa24826
Version: webpack 4.16.1
Time: 590ms
Built at: 2018-07-21 17:33:37
Asset       Size  Chunks             Chunk Names
 a.js  968 bytes       0  [emitted]  a
Entrypoint a = a.js
[0] ./a.js + 1 modules 82 bytes {0} [built]
    | ./a.js 55 bytes [built]
    | ./b.js 27 bytes [built]
```

b.js内容不变，将a.js修改为以下代码，使用webpack打包，将会输出**2个文件(chunk)**。其中1.bundle.js里保存有b.js的内容。在浏览器中执行a.js代码时，将会动态加载1.bundle.js的文件。

a.js
```js
import("./b").then(obj => console.log(obj.CONST_B));
```

输出信息
```
Hash: 21063402a4c8fbc2f543
Version: webpack 4.16.1
Time: 181ms
Built at: 2018-07-21 17:34:21
      Asset       Size  Chunks             Chunk Names
       a.js   2.04 KiB       0  [emitted]  a
1.bundle.js  148 bytes       1  [emitted]
Entrypoint a = a.js
[0] ./a.js 52 bytes {0} [built]
[1] ./b.js 27 bytes {1} [built]
```

## 效果

代码分割效果是显著的。

对于[Tag x00](http://tagx00.ml)项目，前端总大小为11.8 MB，若不采用代码分割，则用户需要下载11.8 MB的内容才能访问网站。

进行了有效的代码分割后，前端被分割成56个chunk，其中仅有2个chunk大于1 MB，首屏加载的网络访问仅812 KB，即用户只需要下载812 KB的内容就可以看到网站的首页。各个chunk也会在用户访问的时候才加载。

## AsyncComponent组件

本套件提供了一套方便进行异步获取数据的组件：AsyncComponent。通过它，可以实现代码分割，参考第二个使用示例。

src/app/routing/AsyncComponent.tsx

```typescript
interface AsyncComponentProps<T> {
  render: (props: T) => Promise<ReactNode>; // 接受一个参数，返回Promise<ReactNode>。
  props?: T; // 传入render方法的参数
  componentWhenLoading?: ReactNode; // Promise处于Pending状态时，显示的组件
  componentProducerWhenLoadingFailed?: (e) => ReactNode; // 当Promise被Rejected后，获得显示组件的回调。参数为reject的参数。
  onRenderSuccess?(): void; // 当Promise被成功resolve时的回调
}
```

### 使用示例

异步获取数据并显示

```typescript
import React from 'react';
import { Inject } from "react.di";
import { WorkerService } from "../../../api/WorkerService";
import { AsyncComponent } from "../../../router/AsyncComponent";

interface Props {
  username: string;
}

export class WorkerDashboardPage extends React.Component<Props, {}> {
  
  @Inject workerService: WorkerService;
  
  workerInfo = async () => {
    const info = await this.workerService.getWorkerInfo(this.props.username);
    return <div>{info}</div>
  };

  render() {
    return <AsyncComponent render={this.workerInfo}/>
  }
}

```

异步加载组件并显示

```typescript
import { observer } from "mobx-react";
import React from "react";
import { AsyncComponent } from "../../../router/AsyncComponent";

interface NavbarModalsProps {
}

@observer
export class NavbarModals extends React.Component<NavbarModalsProps, any> {

  loadLoginModal = async () => {
    const Modal = (await import("../../Modals/LoginModal/index")).LoginModal;
    return <Modal/>;
  };

  render() {
    return <div><AsyncComponent render={this.loadLoginModal}/>
    </div>;
  }
}
```

### 基于URL的代码分割

在这个组件基础上，本套件还提供了AsyncRoute组件等，用来方便实现**基于URL的代码分割**。

具体请查看[Routing](https://github.com/viccrubs/FrontendStarterKit/wiki/Routing)。

## 扩展阅读

webpack对Code Splitting的介绍

https://webpack.js.org/guides/code-splitting/

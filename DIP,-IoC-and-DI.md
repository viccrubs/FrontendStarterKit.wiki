# 依赖倒置，控制反转，依赖注入

依赖倒置(DIP)、控制反转(IoC)和依赖注入(DI)在后端都说烂了。在面向对象的世界观里，IoC和DI通过反射机制，能够帮助程序员写出低耦合的代码。实践也证明了这个说法的正确性：使用IoC和DI写出来的程序，确实能够减少模块间的耦合。Java的Spring说到底就是一个DI框架。

由于低耦合是所有程序设计所需要追求的目标之一，我们将DIP，IoC和DI引入前端开发，帮助前端减少模块间的直接依赖，写出更加高内聚低耦合的代码。

# 复习

关于这三个概念的介绍网络上汗牛充栋，软工二也讲过，这里就使用简单的语句再复习一下。

## Dependency Inversion Principle，依赖倒置原则

1. 上层模块不应该依赖底层模块，它们都应该依赖于抽象。
2. 抽象不应该依赖于细节，细节应该依赖于抽象。

具体来说，业务层不应该依赖数据层（上层模块不应该依赖于底层模块），而应该是业务层依赖于数据层的**接口**（依赖于抽象），数据层实现数据层的**接口**（依赖于抽象）。简单来说，即**面向接口编程**。

## Inversion of Control，控制反转

依赖者不直接创建被依赖者的对象，而使用工厂（Factory）或者容器（IoC Container）创建对象。这样，当被依赖的类被换掉时（例如从实现A接口的AImpl1修改为AImpl2），不需要修改依赖者的类，而只需要修改工厂或者容器定义即可。

## Dependency Injection，依赖注入

依赖注入是控制反转的简化和进一步解耦，使依赖管理更加灵活，也符合**组合代替继承原则（Favor Composition over Inheritance）**。

在经典的工厂模式中，虽然仍然是工厂创建对象，但是依赖者需要自己从工厂拿对象（例如`AFactory.create()`），稍显麻烦。而DI则是让工厂在实例化自己的时候，就把自己的依赖注入（Inject）进入自己对象，不需要手动调用工厂或者容器的方法。

有多种注入模式，比较简单的是**单例**和**非单例**。单例模式即为所有注入相同类型的地方都注入同一个对象；非单例模式即为每一个需要注入的地方，都初始化一个新的对象。

在IoC容器里，保存着**类型或者标识符（称为identifier）到实际对象（单例）或者实际类型（非单例）的字典**，字典的每一项称为一个**provider**。每向IoC注册一个Provider，将会把identifier和字典关联起来。当从一个IoC容器里拿到一个对象时，IoC容器会分析这个对象的依赖图，并根据依赖图从IoC中取得（单例）或者初始化（非单例）对应类型的对象。

例如如下定义，使用非单例模式注入A, B, C

```typescript

class A {

}

class B {
  @Inject a: A;
}

class C {
  @Inject b: B;
}
```

当通过IoC容器取得一个C实例时，IoC容器在实例化C实例的过程中，会将字段b初始化为B的一个新的对象；在初始化对象B的时候，会初始化一个新的A对象。

有三种注入方法，举例：（A依赖B对象）

1. 构造器注入

```typescript
class A { 
  constructor(@Inject private b: B) {
     // b是由DI框架注入的一个B类型的对象。 
  }
}
```

2. 字段注入

```typescript
class A {
  @Inject b: B;
}
```

3. 通过setter注入

```typescript
class A {
  private _b: B;
  @Inject set b(bObj: B) {
    this._b= bObj;
  }
}
```



# 为什么要用DI？

为什么要用DI？直接import其他模块不好吗？

我一开始将DI引入项目的的动力是处理[和API的交互](https://github.com/viccrubs/FrontendStarterKit/wiki/Interaction-with-API)。一开始调用API接口时，是直接把API Service作为全局对象，直接import进行调用。可是，当我想用Mock时问题来了：我没有办法**很方便地在Mock和真实API之间切换**。当时一个办法是使用工厂模式，可是工厂模式写得很冗余，每次都要自己写getObject()之类的代码，并且还是避免不了使用全局对象。

为了方便一个组件获得MobX的Store，MobX提供一个简要的管理Store的方法，即使用inject将store**注入**到目标组件的props里去。如下：

```tsx
const userStore = new UserStore();

@inject("userStore")
@observer
class Children extends React.Component<{ userStore?: UserStore },{}> {
  render() {
    const { userStore } = this.props;
    //...
  }
} 

function Root(props) {
  return <Provider userStore={userStore}>
  <Children/>
  </Provider>;
}
```

这样，通过在最外层组件里包裹一层Provider，所有子组件都可以获得Store。这就是一个简单的通过高阶组件（HOC）实现的DI。使用这套框架，可以解决我之前提到的API的问题：**把一个API Service也看作是一个Store，将其包裹成在Provider里，根据使用Mock或者不使用Mock，提供不同的API Service即可**。

可是，它有一些弱点：

1. 过于繁琐

需要从`this.props`里才能拿到注入的store，并且为了通过TypeScript检查，每个需要使用注入的store的子组件都需要在自己的Props类型定义里声明自己需要的store的名字和类型。

2. Provider的名字强耦合

Provider的Props提供的store的名字是啥（例如图中的是`"userStore"`），那么子组件也应该通过同样的名字inject和从this.props取（例子中，子组件也得在inject里写`"userStore"`，通过`this.props`取得注入的store时也必须通过`"userStore"`取，props类型定义中也应该出现这个名字）。这个名字在所有位置总共出现过4次，不利于维护和修改。为了解决这个问题，一般会使用一个单独的文件存放名字常量（例如`STORE_USER`），但是这样又增加了取得Store时的代码量。见下

```tsx
const STORE_USER = "STORE_USER";
const userStore = new UserStore();

@inject(STORE_USER)
@observer
class Children extends React.Component<{ [STORE_USER]?: UserStore },{}> {
  render() {
    // const { userStore } = this.props; 名字不定，不能这么使用解构语法。
    const userStore = this.props[STORE_USER]; // 太麻烦
    //...
  }
} 

const stores = {
  [STORE_USER]: userStore
};

function Root(props) {
  return <Provider {...stores}>
  <Children/>
  </Provider>;
}
```

3. 不能在Store里注入Store

这是我最终放弃使用MobX的Provider的最重要的原因。一个Store依赖其他Store是很常见的需求，例如一个Store依赖一个API Service（UserStore依赖UserService进行网络访问），一个Service依赖另一个Service（UserService依赖HttpService进行网络访问）。不能实现这个需求意味着全局变量强耦合等问题仍然存在。

为了弥补这些弱点，我最终选择了放弃MobX的inject机制，而使用一个独立的DI框架。这就是react.di。

# DI with react.di

[react.di](https://github.com/RobinBuschmann/react.di)一个非常简单又好用的DI库，基于一个JS的DI框架[inversify](https://github.com/inversify)，改造得非常适合React应用程序开发。

react.di利用了TypeScript强类型的特性，避免了MobX**名称耦合**的问题。react.di可以使用类型名或者自定义常量作为identifier，支持通过构造器和字段注入对象。同时，它也支持多个依赖对象间的互相注入，但需要注意避免循环注入。

## 使用

### 注册

在这个套件中，api、国际化、路由、全局Store模块都通过DI的形式注入项目。`src/providers/index.ts`统一所有的providers为一个providers数组，并提供useMock字段进行mock控制。各个模块providers的目录和功能见下表

| 模块 | Providers目录 | 功能 |
| --- | --- | --- |
| API | `src/api/apiProviders.ts` | 统一所有的API Service。通过useMock参数控制是否提供Mock。 |
| 国际化 | `src/internalization/i18nProviders.ts` | 提供LocaleStore和现有语言配置。一般不需要修改。|
| 路由 | `src/routing/routingProviders.ts` | 提供RouterStore。一般不需要修改。 |
| 全局Store | `src/store/storeProviders.ts` | 提供全局Store。|

每增加一个API和全局Store，需要将其增加到对应的Providers里，以让其可以在其他模块中被使用。

注册一个Provider语法如下：

```ts
{ 
  provide: identifier（类型名或者常量）,
  (useClass: 类型名，根据noSingleton的值不同，进行单例模式或者非单例模式的调用)或者(useValue: 常量，直接提供一个常量)
  noSingleton: true/false （true为非单例模式，非单例模式只能useClass。默认为false）
}
```

例子：
src/api/apiProviders.ts

```typescript
import { Binding } from "react.di";
import { UserService } from "./UserService";
import { UserServiceMock } from "./mock/UserServiceMock";
import { HttpService } from "./HttpService";

export default function(useMock: boolean) {
  return [
    {provide: UserService, useClass: useMock ? UserServiceMock : UserService},
    {provide: HttpService, useClass: HttpService}
  ] as Binding[];
}
```

### 将对象注入React组件

注入React组件是通过**字段注入**。

例子：LocaleMessage

src/internationalization/components/LocaleMessage.tsx
```tsx
@observer
export class LocaleMessage extends React.Component<LocaleMessageProps, State> {

  @Inject localeStore: LocaleStore; //注入LocaleStore对象

  render() {
    try {
      return this.localeStore.get(this.props.id, this.props.replacements);
    } catch (e) {
      console.error(e);
      return this.props.id;
    }
  }

}
```

### 一个对象注入另一个对象

对象间注入是通过**构造器注入**。如果一个类也可以被注入（基本上所有需要注入其他对象的类，自己的对象也应该只能通过注入拿到（而不是new）），需要对这个类加上`@Injectable` decorator。

src/api/UserStore.tsx

```typescript
@Injectable // 表示自己也能被注入。
export class UserService {

  constructor(@Inject private http: HttpService) {
    // 注入一个HttpService对象。
  }

  //...
}
```

# 扩展阅读

DIP, IOC, DI介绍

https://blog.csdn.net/briblue/article/details/75093382

react.di文档

https://github.com/RobinBuschmann/react.di

MobX Store介绍

https://cn.mobx.js.org/best/store.html
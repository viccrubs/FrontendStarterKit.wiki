# 国际化

国际化（Internationalization，简称i18n，因为第一个字母i和最后一个字母n之间总共有18个字母），是一个非常麻烦的问题。现在社区里有许多国际化的框架，例如[react-intl](https://github.com/yahoo/react-intl)。它们虽然成熟且功能强大，却不能完美满足我的需求（对react-intl来说，对于大规模应用，它过于繁杂）。于是，我自己写了一套基于MobX的国际化框架。

# 特性

- 强类型
- 支持占位符，可动态替换
- 按需加载
- 使用傻瓜
- 支持fallback语言

# Get Started

1. 写语言定义文件。定义字符串，每个字符串对应的key path（例如字符串`"主页"`的key path是`navbar.home`）称为此条定义的ID。可以使用`{placeholder}`语法设置占位符，占位符可用于动态替换。

中文语言定义文件：src/assets/i18n/cn.ts

```typescript
export default {
  common: {
    loading: "加载中",
    login: {
      needLogin: "需要登录",
      roleNotMatch: "权限不正确。需要权限：{expected}，实际权限：{actual}."
    }
  },
  languageSelector: {
    loading: "加载中"
  },
  navbar: {
    home: "主页",
    about: "关于"
  }
}
```

2. 写语言配置文件

src/assets/i18n/index.json

```json
[
  {
    "id": "zh-CN", //语言ID
    "name": "简体中文", // 语言名字
    "acceptedNavigatorLanguages": ["zh-CN"], // 使用此语言的navigator.language
    "definitionFileName": "cn", // 语言定义文件名
    "fallback": true // 是否是fallback语言。当程序当前语言缺失某个ID时，将会使用fallback语言对应的字符串。语言定义文件的类型也是基于默认语言。默认语言是cn。
  },
  {
    "id": "en-US",
    "name": "English",
    "acceptedNavigatorLanguages": ["en-US"],
    "definitionFileName": "en"
  }
]
```

3. 在组件中使用。id可以输入定义ID（例如`"common.loading"`），也可以使用辅助工具`lang()`强类型地生成ID。下文例子显示了如何使用lang()生成ID。推荐通过`lang()`书写ID，以获得IDE的智能提示和错误提示。

src/page/HomePage/index.tsx

```tsx
export default class HomePage extends React.Component<Props, {}> {
  render() {
    return <LocaleMessage id={lang().common.loading}/>
    // 等价于 <LocaleMessage id={"common.loading"}/>
  }
}

```

4. 输出

> 加载中

# 详细使用

## 动态替换

```tsx

const definition = { a: {b: "Hello, {name}. How's today, {name}?. {go}" } };

<LocaleMessage id={lang().a.b} replacements={ 
  name: "Mike", 
  go: <a href="www.google.com">Go</a> 
}/> 

// Hello, Mike. How's today, Mike? {A a tag to www.google.com}

```

## 只能使用String，不能使用ReactNode

使用`src/internationalization/components/Localize`

```tsx

const definition = { a: "It works"};

const StupidComponentThatOnlyAcceptsString = (props: { str: string}) => props.str;

<Localize replacements={{ myStr: lang().a }}>
  { props => <StupidComponentThatOnlyAcceptsString str={props.myStr}/> }
</Localize>

// It works.

```

## 不在render方法里使用

直接注入LocaleStore。

```tsx

const definition = { alertContent: "Alert!" };

class MyComponent extends React.Component<{},{}> {

  @Inject localeStore: LocaleStore;

  onClick = () => {
    alert(this.localeStore.get(lang().alertContent)});
  }

  render() {
    return <button onClick={this.onClick}/>;
  }
}

// 出现一个按钮。点击后弹出警告框，内容是Alert!
```

## 语言fallback

有两个语言，**当前语言是en**，fallback语言是cn。由于默认语言是cn，所以编译不会出错。

```tsx

const en = { a: { b: "EN ab" }}
const cn = { a: { b: "CN ab", c: "CN ac"}};

<LocaleMessage id={lang().a.b}/> // EN ab
<LocaleMessage id={lang().a.c}/> // CN ac

```

## 修改当前语言

当当前语言切换后，所有使用内建组件（LocaleMessage和Localize）的地方都会自动刷新，显示成修改后的语言。

```typescript

interface LocaleStore {
  ...
  async changeLanguage(id: string) { } 
  ...
}

```
# xatto

xattoはVirtualDOMを使用した機能とコンテキストに基づくビューレイヤライブラリです。  
これは[jorgebucaran/superfine](https://github.com/jorgebucaran/superfine)をフォークして開発されています。

## Getting Started

> 注：このドキュメントの例では、[Babel](https://babeljs.io/)や[TypeScript](https://www.typescriptlang.org/)などのJavaScriptコンパイラ、JSX（TSX）transpiler、および[Parcel](https://parceljs.org/)や[Webpack](https://webpack.js.org/)などのモジュールバンドルを使用していることを前提としています。

`xatto`の主なAPIは2つです。  
1つは`xatto.x`です。これは新しい仮想DOMノードツリーを返します。  
もう1つは`xatto.atto`です。指定されたDOM要素内のコンポーネントをマウント(または更新)する関数を返します。 (`mutate`関数)

例：増加または減少させることができるカウンタ

```jsx
import { x, atto } from "xatto"

const down = context => ({ count: context.count - 1 })
const up = context => ({ count: context.count + 1 })

const Component = (props, children, context) => (
  <div>
    <h1>{context.count}</h1>
    <button onclick={down}>-</button>
    <button onclick={up}>+</button>
  </div>
)

atto(Component, document.getElementById("app"))({
  count: 10
})
```

## Installation

`xatto`は[npm](https://www.npmjs.com/)でパッケージとして入手できます。

```sh
npm install xatto
```

```js
import { x, atto } from "xatto"
```

[CDN](https://unpkg.com)でも入手できます。

```html
<script src="https://unpkg.com/xatto"></script>
<script>
  var x = window.xatto.x;
  var atto = window.xatto.atto;
  // ...
</script>
```

### より簡単な方法

```sh
git clone https://github.com/atomita/xatto-starter-kit.git project
cd project
npm install
npm run serve
```

## 概要

### `context`

`context`は、コンポーネントを記述するJavaScriptオブジェクトです。  
実行中にコンポーネント内を移動する動的データで構成されています。  
`context`を変更するには、`mutate`関数(またはコンポーネント内のイベントハンドラ)を使用する必要があります。

### `mutate`関数

それは`xatto.atto`によって返される関数です。

コンテキストを渡して、`xatto.atto`で指定されたコンポーネントを指定されたコンテナーにまとめてマウントします。  
2回目以降は更新します。

### コンポーネント

コンポーネントは仕様を仮想DOMと呼ばれる単純なJavaScriptオブジェクトの形式で返し、それに応じて`xatto`は実際のDOMを更新します。  
`context`が変わるたびにコンポーネントが呼び出されるので、新しいコンテキストに基づいてDOMの外観を指定できます。

`context`は3番目の引数で参照できます。

```jsx
import { x, atto } from "xatto"

const Component = (props, children, context) => (
  <div>{context.name}</div>
)

atto(Component, document.getElementById("app"))({
  name: "foo"
})
```

**Fragments supported**

```jsx
const Component = (props, children) => (
  <>
    <div>foo</div>
    <div>bar</div>
  </>
)
```

#### Context sliceとfill

子コンポーネントは、親コンポーネントで `<Context slice="path">`を使用することで、`context`の一部をルートの`context`であるかのように扱うことができます。

また、`fill`属性はスライスされた`context`の一部が未定義の場合に使う値を指定することができます。

```jsx
import { x, atto, Context } from "xatto"

const Parent = (props, children, context) => (
  <div>
    <span>{context.name}</span>
    <ul>
      <li><Context slice="children.0"><Child /></Context></li>
      <li><Context slice="children.1" fill={{ name: "baz" }}><Child /></Context></li>
    </ul>
  </div>
)

const Child = (props, children, context) => (
  <span>{context.name}</span>
)

atto(Parent, document.getElementById("app"))({
  name: "foo",
  children: [
    {
      name: "bar"
    }
  ]
})
```


### イベントハンドラ

イベントハンドラは`xatto`によりラップされています。  
通常、最初の引数で渡されるイベントオブジェクトは4番目の引数です。  
戻り値は`mutate`関数に渡されます。

イベントハンドラの引数:

1. `context`
1. `{ ...extra, ...detail, dispatch }`
    - `detail`は[CustomEvent.detail](https://developer.mozilla.org/en-US/docs/Web/API/CustomEvent/detail)です
    - `dispatch`は[CustomEvent](https://developer.mozilla.org/en-US/docs/Web/API/CustomEvent)を発行するための関数です
1. `props`
1. [event](https://developer.mozilla.org/en-US/docs/Web/API/Event)


#### ライフサイクルイベント

ライフサイクルイベントは、仮想DOMによって管理される要素が作成、更新、または削除されたときに通知を受けるために使用できます。  
アニメーション、データの取得、サードパーティのライブラリラッピング、リソースのクリーンアップなどに使用できます。

##### oncreate
このイベントは、要素が作成されてDOMにアタッチされた後に発生します。

##### onupdate
このイベントは、要素の属性を更新するたびに発生します。

##### onremove
このイベントは、要素がDOMからデタッチされる前に発生します。  
`detail.done`は要素を切り離すための関数を渡されます。

##### ondestroy
このイベントは、要素がDOMからデタッチされる直前に発生します。

##### onlifecycle
このイベントは、各ライフサイクルイベントが発生する直前に発生します。  
`detail.type`にはライフサイクルイベント名が渡されます。

#### `key`属性

`key`属性は`xatto`がDOMを更新するたびにノードを識別するのに役立ちます。  
これにより、位置を変更した場合に要素を新しい位置に並べ替えることができます。

`key`属性は、兄弟ノード間で一意である必要があります。

## 必要な場合があるpolyfill

- [Promise](https://caniuse.com/#search=promise)
  - [es6-promise - npm](https://www.npmjs.com/package/es6-promise)
- [CustomEvent](https://caniuse.com/#feat=customevent)
  - [custom-event-polyfill - npm](https://www.npmjs.com/package/custom-event-polyfill)
- [WeakMap](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakMap#Browser_compatibility)
  - [weakmap-polyfill - npm](https://www.npmjs.com/package/weakmap-polyfill)

## License

xatto is MIT licensed. See [LICENSE](LICENSE.md).

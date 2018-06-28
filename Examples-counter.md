```jsx
// @jsx x
import { x, atto } from "xatto"

const down = (event, context) => ({ count: ~~context.count - 1 })
const up = (event, context) => ({ count: ~~context.count + 1 })

const view = ({ xa: { context }, ...attrs }, children) => (
  <div>
    <h1>{~~context.count}</h1>
    <button onclick={down}>-</button>
    <button onclick={up}>+</button>
  </div>
)

atto(view, document.getElementById("app"))()
```

<iframe height='265' scrolling='no' title='counter by xatto' src='//codepen.io/atomita/embed/PaYmVa/?height=265&theme-id=light&default-tab=js,result&embed-version=2' frameborder='no' allowtransparency='true' allowfullscreen='true' style='width: 100%;'>See the Pen <a href='https://codepen.io/atomita/pen/PaYmVa/'>counter by xatto</a> by atomita (<a href='https://codepen.io/atomita'>@atomita</a>) on <a href='https://codepen.io'>CodePen</a>.
</iframe>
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

<p data-height="265" data-theme-id="light" data-slug-hash="PaYmVa" data-default-tab="js,result" data-user="atomita" data-embed-version="2" data-pen-title="counter by xatto" class="codepen">See the Pen <a href="https://codepen.io/atomita/pen/PaYmVa/">counter by xatto</a> by atomita (<a href="https://codepen.io/atomita">@atomita</a>) on <a href="https://codepen.io">CodePen</a>.</p>
<script async src="https://static.codepen.io/assets/embed/ei.js"></script>
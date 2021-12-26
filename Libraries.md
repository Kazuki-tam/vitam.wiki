## Micromodal.js
Micromodal.js is a lightweight, configurable and a11y-enabled modal library written in pure JavaScript.  
https://micromodal.vercel.app/

## Smooth Scroll
Smooth Scroll is, without a doubt, my most popular and widely used plugin.  
https://github.com/cferdinandi/smooth-scroll

## Toggle Tab - Original function
Tab function may help you build a toggle tab UI.
Tab function takes advantage of WAI-ARIA mainly.

### 1. Markup HTML
Wrapper ID, panel ID, role, aria-controls, aria-selected and aria-hidden are necessary.

```
<div id="sample-tab">
  <ul role="tablist">
    <li role="presentation">
      <button role="tab" aria-controls="panel1" aria-selected="true">
        Tab 1
      </button>
    </li>
    <li role="presentation">
      <button role="tab" aria-controls="panel2" aria-selected="false">
        Tab 2
      </button>
    </li>
  </ul>
  <div id="panel1" class="sample-Tab-content" role="tabpanel" aria-hidden="false">
    <p>Panel1 Content</p>
  </div>
  <div id="panel2" class="sample-Tab-content" role="tabpanel" aria-hidden="true">
    <p>Panel2 Content</p>
  </div>
</div>
```

### 2. Styling Tab UI

```
[aria-hidden='true'] {
  display: none;
}
[aria-hidden='false'] {
  display: block;
}
```

### 3. Call Tab Function
Call the tab function in your namespace file.

```
import { tab } from '../../libs/tab';

tab('sample-tab');
``` 

If you want to specify the panel in the initial expansion state, specify the panel name in the second argument.

```
tab('sample-tab', 'panel2');
```

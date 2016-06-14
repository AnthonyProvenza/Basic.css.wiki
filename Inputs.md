# Inputs - basic.css


| Element        | Code                             | Interchangeable (class) |
|----------------|----------------------------------|-------------------------|
| Input          | `<input class="basic">`          | :x:                     |
| Animated Input | `<input class="basic animated">` | :x:                     |
| Disabled Input | `<input type="basic disabled">`  | :x:                     |

## Labeled Inputs
Label before input
```html
<div class="basic labeled input">
    <span>Front</span>
    <input>
</div>
```
Label after input
```html
<div class="basic labeled input">
    <input>
    <span>After</span>
</div>
```
Label before and after input
```html
<div class="basic labeled input">
    <span>Before</span>
    <input>
    <span>After</span>
</div>
```

**Please Note:**
Sometimes a labeled input's margin won't show. To keep it's margins, simply add the `bfix` class to the parent object
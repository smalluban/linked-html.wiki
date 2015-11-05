#### Contents

* [Installation](#installation)
* [Loading](#loading)
* [Basics](#basics)
* [What's next](#whats-next)
* [Browser support](#browser-support)

## Installation

```
npm/bower install linked-html
```

You can also download package directly from github. Be aware that only tagged releases contain built version of the library (in `dist/` path).

## Loading

### With bundling tools
```javascript
import { Engine, Expression } from 'linked-html';
```
If you use ES6 load library from source:
```javascript
import { Engine, Expression } from 'linked-html/linked-html';
```

### In browser
```html
<script src="path/to/linked-html/dist/linked-html.js"></script>
```

Then use global variable `LinkedHtml`:
```javascript
var Engine = LinkedHtml.Engine;
var Expression = LinkedHtml.Expression;
```

## Basics

#### Create HTML content

First of all we need some static html content:

```html
<div class="new">
  <h1>Mug white with black roses</h1>
  <img src="/path/to/product/thumb.png" />
  <div class="info">
    <p class="desc">
      Mug white with floral motifs and Golden liseret, black flowers.
      Fast shipping upon receipt of payment, anywhere in the world.
    </p>
    <p class="price">$6.75</p>
  </div>
</div>
```

#### Add markers

To link data model add **markers** (custom attributes beginning with `--`):

```html
<div class="new" --class="new: new">
  <h1 --text="name">Mug white with black roses</h1>
  <img src="/path/to/product/thumb.png" --prop="src: thumbUrl" />
  <div class="info" --context="info">
    <p class="desc" --text="desc">
      Mug white with floral motifs and Golden liseret, black flowers.
      Fast shipping upon receipt of payment, anywhere in the world.
    </p>
    <p class="price" --text="price">$6.75</p>
  </div>
</div>
```

In this example there are `class`, `prop`, `context` and `text` markers. Library  provides few more of them with other functionality. In general, markers are nothing more then ordinary functions called in compiling process:

```javascript
// Engine has map that points `--text` to `TextMarker` function
TextMarker(engine, node, evaluate);
// For <h1> Engine will call:
TextMarker(engine, h1, "name")
```

#### Use expressions

Markers can do anything. However they are especially created for linking data with html nodes. For make this happen we need **Expression** module that will interpret string content of the attribute. Built-in markers use two types of structures:

```html
<div --marker="[expression]"></div>
<div --marker="[key]: [expression]; [key]: [expression]"></div>
```

For example `class` marker links existence of class names (`[key]`) with property pointed by `[expression]`. Expression create live connection with path to property which is interpreted from string value.

#### Initialize engine

The library starts with **Engine** module. The simplest way to create new instance is:

```javascript
const el = document.getElementById('example');
const myView = new Engine(el);
```

Engine instance has only one own property - `state`. For html content created above, `state` property of `myView` will log:

```javascript
// console.log(myView.state)
{
  "new": true,
  "name": "Mug white with black roses",
  "thumbUrl": "/path/to/product/thumb.png",
  "info": {
    "desc": "Mug white with floral motifs...",
    "price": "$6.75"
  }
}
```

**Expression** creates one-way data binding with destination value. Getting or setting `state` property of **Engine** instance queues change detection. Markers uses that feature to reflected `state` changes in DOM.

```javascript
myView.state.new = false;
myView.state.name = 'Super Mug ...';
```

With next repaint DOM will be updated:

```html
...
<div class --class="new: new">
  <h1 --text="name">Super Mug...</h1>
...
```

## What's next

For the best understanding Linked HTML read full documentation in order:

#### [Expression](/smalluban/linked-html/wiki/Expression)

* [Overview](/smalluban/linked-html/wiki/Expression#overview)
* [Destination path](/smalluban/linked-html/wiki/Expression#destination-path)
* [Filters](/smalluban/linked-html/wiki/Expression#filters)
* [Flags](/smalluban/linked-html/wiki/Expression#flags)
* [API](/smalluban/linked-html/wiki/Expression#api)

#### [Markers](/smalluban/linked-html/wiki/Markers)

* [Overview](/smalluban/linked-html/wiki/Markers#overview)
* [ClassList \[class\]](/smalluban/linked-html/wiki/Markers#ClassList-class)
* [Context \[context\]](/smalluban/linked-html/wiki/Markers#Context-context)
* [EventListener \[on\]](/smalluban/linked-html/wiki/Markers#EventListener-on)
* [Foreach \[foreach\]](/smalluban/linked-html/wiki/Markers#Foreach-foreach)
* [Link \[link\]](/smalluban/linked-html/wiki/Markers#Link-link)
* [Property \[prop\]](/smalluban/linked-html/wiki/Markers#Property-prop)
* [Text \[text\]](/smalluban/linked-html/wiki/Markers#Text-text)
* [API](/smalluban/linked-html/wiki/Markers#api)

#### [Engine](/smalluban/linked-html/wiki/Engine)

* [Overview](/smalluban/linked-html/wiki/Engine#overview)
* [Initializing](/smalluban/linked-html/wiki/Engine#initializing)
* [Extending](/smalluban/linked-html/wiki/Engine#extending)
* [API](/smalluban/linked-html/wiki/Engine#api)

## Browser support

The latest **Google Chrome**, **Firefox**, **Safari** and **EDGE** pass all tests without polyfills.

For older browsers require some ES2015 and DOM polyfills. Recommended solution is [core-js](https://github.com/zloirock/core-js).

| Browser / Feature       | IE11 | IE10 | IE9 | Safari 8 | Safari 7 |
|-------------------------|:----:|------|-----|----------|----------|
| Object.assign (core-js) |  no  |  no  |  no |    no    |    no    |
| Array.from (core-js)    |  no  |  no  |  no |    no    |    no    |
| Map, Set (core-js)      |  yes |  no  |  no |    yes   |    no    |
| MutationObserver        |  yes |  no  |  no |    yes   |    yes   |
| requestAnimationFrame   |  yes |  yes |  no |    yes   |    yes   |
| element.classList       |  yes |  yes |  no |    yes   |    yes   |

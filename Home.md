Linked HTML is a library for creating dynamic user interfaces from static html content.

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

### Create HTML content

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

### Add markers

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

In this example You can find `class`, `prop`, `context` and `text` markers. Library also provide few more of them with other functionality. But in general markers are nothing more then ordinary functions called in compiling process:

```javascript
// Engine has map that points `text` to `TextMarker` function
TextMarker(engine, node, evaluate);
// For <h1> Engine will call:
TextMarker(engine, h1, "name")
```

### Use expressions

Markers can do anything. However they are especially created for linking data with html nodes. For make this happen we need **Expression** module that will interpret string content of the attribute. Built-in markers use two types of structures:

```html
<div --marker="[expression]"></div>
<div --marker="[key]: [expression]; [key]: [expression]"></div>
```

For example `class` marker links existence of class names (`[key]`) with property pointed by `[expression]`. Expression create live connection with path to property which is interpreted from string value.

### Initialize engine

Everything starts with **Engine** module. The simplest way to create new instance is:

```javascript
const myView = new Engine(document.getElementById('example'));
```

Engine instance has only one own property `state`. For our html content created above, after creating `myView`, `state` property will be:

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

**Expression** module create live one-way data binding with destination value. While getting or setting `state` property of **Engine** instance, it queues change detection. Markers uses that to reflected `state` changes in DOM.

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

Read full documentation about:

* [Engine](/smalluban/linked-html/wiki/Engine)
* [Expression](/smalluban/linked-html/wiki/Expression)
* [Markers](/smalluban/linked-html/wiki/Markers)

## Browser support

...
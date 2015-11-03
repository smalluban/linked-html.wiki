Linked HTML is a library for creating dynamic user interfaces from static html content.

## Getting Started

### Installation 

The library is distributed with npm and bower: 

* `npm install linked-html` 
* `bower install linked-html`

You can also download package directly from github. Be aware that only releases with tagged version contain proper built version of the library (in `dist/` path).

### Loading

Library is created as a container for modules. All modules documented here have to be imported first. Usually you should import module like this:

```javascript
import { Engine } from 'linked-html';
```

But is better to import from sources when you use bundling tools and [Babel](https://github.com/babel/babel):

```javascript
import { Engine } from 'linked-html/linked-html';
```

Loading from sources works only with `npm` distribution. 
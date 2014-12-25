# Guide

## TextHighlighter constructor

Consider following code:

```javascript
var hltr = new TextHighlighter(el, options);
```

* `el` (mandatory) - is a HTML element to which highlighter is applied to. This means that highlighting is working only within this element.
* `options` (optional) - is an object with additional options, especially highlighter callback functions. For the full list of options see [API reference](http://mir3z.github.io/texthighlighter/doc/TextHighlighter.html#TextHighlighter).

### Callbacks

There are three callback function which can be specified in constructor options:

* `onBeforeHighlight` - this function is called _before_ any highlight is created. It receives [range](http://www.w3.org/TR/DOM-Level-2-Traversal-Range/ranges.html) object as its only argument. This function should return boolean value. Return `true` to continue highlighting or `false` to prevent highlighting.
* `onAfterHighlight` - this function is called _after_ highlighting is done. It receives three arguments: range, created highlights and a timestamp. Range is the same range object as in `onBeforeHighlight`. Second arguments is an array of created and normalized highlights (span tags). The last arguments is the timestamp. Please note that during single highlighting process it may be necessary to create multiple span elements. All these span elements get the same timestamp, so timestamps allow to group span elements in one logical highlight.
* `onRemoveHighlight` - this function is called before highlight is removed. Removing highlight is passed as arguments. This function should return `true` to finally remove the highlight or `false` to prevent removal.

## Highlighting

Highlighting is done by wrapping selected text in `span` tags. Just select any text and a colorful highlight should appear.

You may also use `find` method, which finds and highlights all occurrences of given text.

### Normalization

Highlighting process may require to wrap text in multiple `span` elements. These spans are normalized which ensures that highlighting is done with minimal possible number of span tags. Also highlights should not be nested if possible. This keeps DOM as clean as possible without redundant elements.

## Obtaining highlights
_TBD..._

## Removing highlights
_TBD..._
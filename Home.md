> Style DOM elements that follow the Synergy naming convention using JavaScript

* [Overview](#overview)
* [Installation & Setup](#TODO)
* [polymorph()](#synergy-query)
* [API](#api)

## Overview

> [Learn how to integrate with React Synergy modules](#TODO)

## Installation & Setup

@TODO

## polymorph()

```jsx
polymorph(element, styles, config, globals, parentElement);
```

<table class="table">
    <thead>
        <tr>
            <th>Param</th>
            <th>Type</th>
            <th>Info</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>element</code></td>
            <td><code><a href="https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement">HTMLElement</a></code></td>
            <td>The DOM element to style</td>
        </tr>
        <tr>
            <td><a href="#styles"><code>styles</code></a></td>
            <td><code>(Object|Function)</code></td>
            <td>The style rules to apply to <code>element</code></td>
        </tr>
        <tr>
            <td><a href="#config"><code>[config]</code></a></td>
            <td><code>Object</code></td>
            <td>Module configuration</td>
        </tr>
        <tr>
            <td><a href="#globals"><code>[globals]</code></a></td>
            <td><code>Object</code></td>
            <td>Global/theming properties</td>
        </tr>
        <tr>
            <td><a href="#parentElement"><code>[parentElement]</code></a></td>
            <td><code><a href="https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement">HTMLElement</a></code></td>
            <td>The parent module HTML element (if <code>element</code> is a component or sub-component)</td>
        </tr>
    </tbody>
</table>

### Styles

###### Example Module Markup

```html
<div class="accordion">
    <div class="accordion_panel">
        <div class="accordion_title">foo</div>
        <div class="accordion_content">bar</div>
    </div>
    <div class="accordion_panel-active">
        <div class="accordion_title">fizz</div>
        <div class="accordion_content">buzz</div>
    </div>
</div>
```

###### Style the root module

```jsx
{
    'position': 'relative'
}
```

###### Style `panel` Components

```jsx
{
    panel: {
        'display': 'block'
    }
}
```

###### Style `panel` Components with `active` Modifier

```jsx
{
    panel: {
        modifier('active') {
            'display': 'block'
        }
    }
}
```

###### Alternatively

```jsx
{
    panel: panel => ({
        'display': panel.modifier('active') ? 'block' : null
    })
}
```

### Config

### Globals

### ParentElement
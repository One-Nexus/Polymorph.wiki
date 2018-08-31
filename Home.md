> Style DOM elements that follow the Synergy naming convention (including BEM) using JavaScript

* [Overview](#overview)
* [Installation & Setup](#TODO)
* [polymorph()](#synergy-query)
* [API](#api)

## Overview

> [Learn how to integrate with React Synergy modules](#TODO)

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
document.querySelectorAll('.accordion').forEach(element => {
    polymorph(element, {
        'position': 'relative'
    });
});
```

###### Style `panel` components

```jsx
document.querySelectorAll('.accordion').forEach(element => {
    polymorph(element, {
        panel: {
            'display': 'block'
        }
    });
});
```

###### Style `panel` components with `active` modifier

```jsx
document.querySelectorAll('.accordion').forEach(element => {
    polymorph(element, {
        panel: {
            'color': 'white',

            'modifier(active)': {
                'color': 'blue'
            }
        }
    }
});
```

###### Alternatively

```jsx
document.querySelectorAll('.accordion').forEach(element => {
    polymorph(element, {
        panel: panel => ({
            'color': panel.matches('.accordion_panel-active') ? 'blue' : 'white'
        })
    }
});
```

###### Using `sQuery`

> [Learn more about sQuery](https://github.com/One-Nexus/sQuery/wiki)

```jsx
sQuery('accordion', element => {
    polymorph(element, {
        panel: panel => ({
            'display': panel.modifier('active') ? 'block' : 'none'
        })
    }
});
```

###### Style `title` components when parent `panel` component has `active` modifier

```jsx
document.querySelectorAll('.accordion').forEach(element => {
    polymorph(element, {
        panel: {
            'modifier(active)': {
                title: {
                    'color': 'red'
                }
            }
        },
        title: {
            'color': 'blue'
        }
    }
});
```

###### Alternatively

```jsx
document.querySelectorAll('.accordion').forEach(element => {
    polymorph(element, {
        title: title => ({
            'color': title.closest('.accordion_panel-active') ? 'red' : 'blue'
        })
    }
});
```

###### Using sQuery

> [Learn more about sQuery](https://github.com/One-Nexus/sQuery/wiki)

```jsx
sQuery('accordion', element => {
    polymorph(element, {
        title: title => ({
            'color': sQuery(title).parent('panel').hasModifier('active') ? 'red' : 'blue'
        })
    }
});
```

## Installation & Setup

@TODO

## polymorph()

```jsx
polymorph(element, styles, config, globals, parentElement)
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

* [`styles` as Object](#TODO)
* [`styles` as Function](#TODO)
* [Style Root Module](#TODO)
* [Style Components](#TODO)
* [Style Sub-Components](#TODO)
* [Conditional Styles](#TODO)

#### `styles` as Object

```jsx
polymorph(element, {
    'display': 'block',
    'position': 'relative',
    
    'modifier(hidden)': {
        'display': 'none'
    },

    someComponent: {
        'color': 'red',
        'font-size': '24px'
    },

    anotherComponent: component => ({
        'color': someCondition(component) ? 'blue' : 'black',
        'font-size': '12px'
    })
});
```

#### `styles` as Function

```jsx
styles(element, config, globals)
```

```jsx
polymorph(element, (element, config, globals) => {
    'display': element.matches('[class*="-hidden"]') ? 'none' : 'block',
    'position': 'relative',
    
    someComponent: {
        'color': config.colorPrimary,
        'font-size': config.sizePrimary
    },

    anotherComponent: component => ({
        'color': globals.someCondition(component) ? 'blue' : 'black',
        'font-size': config.sizeSecondary
    })
});
```

### Config

### Globals

### ParentElement
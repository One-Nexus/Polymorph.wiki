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
            <td><code>(Object|Array)</code></td>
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

For basic styling of modules and components you can pass an Object containing your desired stylistic properties.

###### Example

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
        'color': window.UI.someUtility(component) ? 'blue' : 'black',
        'font-size': '12px'
    })
});
```

#### `styles` as Array

You can pass the `styles` parameter as an Array that follows a specific signature, allowing you to pass configuration and add more flexibility.

###### Expected Signature 

```jsx
[styles(element, config, globals), config, globals]
```

```jsx
[
    Function (HTMLElement, Object, Object) => (Array.<Object>|Object), 
    Object, 
    Object
]
```

###### Example

```jsx
const config = {
    colorPrimary: 'red',
    sizePrimary: '24px',
    sizeSecondary: '12px'
}

polymorph(element, [(element, config, globals) => ({
    'display': element.matches('[class*="-hidden"]') ? 'none' : 'block',
    'position': 'relative',
    
    someComponent: {
        'color': config.colorPrimary,
        'font-size': config.sizePrimary
    },

    anotherComponent: component => ({
        'color': globals.someUtility(component) ? 'blue' : 'black',
        'font-size': config.sizeSecondary
    })
}), config, window.UI);
```

### Config

[Pass a configuration Object to your styles](#expected-signature), allowing you to separate potentially configurable properties from your source code.

###### Example

```jsx
const config = {
    colorPrimary: 'red',
    sizePrimary: '24px',
    sizeSecondary: '12px'
}

polymorph(element, [(element, config) => ({
    'display': element.matches('[class*="-hidden"]') ? 'none' : 'block',
    'position': 'relative',
    
    someComponent: {
        'color': config.colorPrimary,
        'font-size': config.sizePrimary
    }
}), config);
```

### Globals

[Pass a global Object to your styles](#expected-signature), allowing you to share common tools and utilities.

###### Example

```jsx
window.UI.someUtility = element => {...};

polymorph(element, [(element, config, globals) => ({
    'display': element.matches('[class*="-hidden"]') ? 'none' : 'block',
    'position': 'relative',

    someComponent: component => ({
        'color': globals.someUtility(component) ? 'blue' : 'black',
        'font-size': '12px'
    })
}),{}, window.UI);
```

### ParentElement

> Utilising this parameter is not recommended, it only exists for internal use

If `element` is not the root Module DOM element (for example, it is a Component or Sub-Component), then you must pass the parent element's DOM node as this parameter.

###### Example

```html
<div class="accordion" id="alpha">
    <div class="accordion_panel">
        <div class="accordion_title" id="beta">foo</div>
        <div class="accordion_content">bar</div>
    </div>
    <div class="accordion_panel-active">
        <div class="accordion_title">fizz</div>
        <div class="accordion_content">buzz</div>
    </div>
</div>
```

```jsx
polymorph(document.getElementById('beta'), styles, config, globals, document.getElementById('beta'))
```
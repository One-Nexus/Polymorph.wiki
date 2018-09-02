[![Inline docs](http://inch-ci.org/github/One-Nexus/sQuery.svg?branch=master)](http://inch-ci.org/github/One-Nexus/sQuery)
[![Build Status](https://travis-ci.com/One-Nexus/sQuery.svg?branch=master)](https://travis-ci.com/One-Nexus/sQuery)
[![codecov](https://codecov.io/gh/One-Nexus/sQuery/branch/master/graph/badge.svg)](https://codecov.io/gh/One-Nexus/sQuery)

> Style DOM elements that follow the Synergy naming convention ([including BEM](#use-with-bem)) using JavaScript

<img height="56px" src="http://www.onenexus.io/polymorph/images/polymorph-logo.png" />

* [Overview](#overview)
* [Installation & Setup](#installation--setup)
* [polymorph()](#polymorph)
* [API](#api)
* [Events](#Events)
* [Use With sQuery](#use-with-squery)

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

###### Using In-Built `modifier` Method

> This ensures no class names are hard coded

> [Learn more](#TODO) about the `modifier` method

```jsx
document.querySelectorAll('.accordion').forEach(element => {
    polymorph(element, {
        panel: panel => ({
            'color': polymorph.modifier(panel, 'active') ? 'blue' : 'white'
        })
    }
});
```

###### Using `sQuery` (Recommended)

> [Learn more about sQuery](https://github.com/One-Nexus/sQuery/wiki)

```jsx
sQuery('accordion', element => {
    polymorph(element, {
        panel: panel => ({
            'color': panel.modifier('active') ? 'blue' : 'white'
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
            'color': title.parent('panel').is('active') ? 'red' : 'blue'
        })
    }
});
```

## Installation & Setup

* [Installation](#installation)
* [Setup](#setup)

### Installation

```
npm install --save @onenexus/polymorph
```

### Setup

* [Import `polymorph`](#import-polymorph)
* [Synergy Options](#synergy-options)
* [Use with BEM](#use-with-bem)

#### Import `polymorph`

```jsx
import 'polymorph' from '@onenexus/polymorph';

polymorph(document.getElementById('someElement'), someConfigurationObject);
```

#### Synergy Options

The One-Nexus tools which work with DOM elements that follow the Synergy naming convention all attempt to share the same configuration by looking for a `window.Synergy` object. This object and the configuration values can be set manually, or by calling the `polymorph.init()` method (if you use other One-Nexus tools, this object may already exist).

##### polymorph.init()

```js
polymorph.init({ preset, componentGlue, modifierGlue })
```

<table class="table">
    <thead>
        <tr>
            <th>Param</th>
            <th>Type</th>
            <th>Default</th>
            <th>Info</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>preset</code></td>
            <td><code>String('Synergy|'BEM')</code></td>
            <td><code>'Synergy'</code></td>
            <td>Choose a preset for <code>componentGlue</code> and <code>modifierGlue</code></td>
        </tr>
        <tr>
            <td><code>componentGlue</code></td>
            <td><code>String</code></td>
            <td><code>'_'</code></td>
            <td>The glue to join components to modules, and sub-components to components</td>
        </tr>
        <tr>
            <td><code>modifierGlue</code></td>
            <td><code>String</code></td>
            <td><code>'-'</code></td>
            <td>The glue go join modifiers to modules/components/sub-components</td>
        </tr>
    </tbody>
</table>

###### Example to Work With BEM Syntax

```js
polymorph.init({ componentGlue: '__', modifierGlue: '--' })
```

###### Equivalent To

> Assuming `window.Synergy` did not previously exist

```js
window.Synergy = { componentGlue: '__', modifierGlue: '--' };
```

#### Use with BEM

Setup Polymorph to work with DOM elements that use BEM syntax by calling the `init` method and passing 'BEM' as the value for the `preset` option:

> In BEM, a `module` would be a `block` and a `component` would be an `element`

```js
polymorph.init({ preset: 'BEM' })
```

###### Alternatively

```js
polymorph.init({ componentGlue: '__', modifierGlue: '--' })
```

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

* [`styles` as Object](#styles-as-object)
* [`styles` as Function](#styles-as-function)
* [Style Root Module](#style-root-module)
* [Style Components](#style-components)
* [Style Sub-Components](#style-sub-components)
* [Style Elements with Applied Modifiers](#style-elements-with-applied-modifiers)
* [Style Keywords](#style-keywords)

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

#### `styles` as Function

You can pass the `styles` parameter as a Function that follows a specific signature, allowing you to pass configuration and add more flexibility.

###### Expected Signature

> [`config`](#config) and [`globals`](#globals) refer to the optional parameters passed to the `polymorph()` call

```jsx
styles(element, config, globals)
```

```jsx
Function (HTMLElement, Object, Object) => (Array.<Object>|Object)
```

###### Example

```jsx
const config = {
    colorPrimary: 'red',
    sizePrimary: '24px',
    sizeSecondary: '12px'
}

polymorph(element, (element, config, globals) => ({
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

###### Returning an Array

You can return an array of style objects and sequentially apply each ruleset in the array:

```jsx
polymorph(element, element => ([
    {
        // some style rules...
    },
    someOtherRulesetUtility(element),
    {
        'color': 'red' // will take priority as it is last to be applied 
    }
]);
```

#### Style Root Module

To style the root module (the DOM element matched by `element`), pass any valid CSS property and value to an Object:

```html
<div class="accordion" id="alpha"></div>
```

```jsx
polymorph(document.getElementById('alpha'), {
    'color': 'red'
});
```

###### Result

```html
<div id="alpha" style="color: red;"></div>
```

#### Style Components

> [Learn more](#TODO) about Components

To style a component, pass your desired CSS properties to an Object assigned to a key which corresponds to the Component name:

```html
<div class="accordion" id="alpha">
    <div class="accordion_panel"></div>
    <div class="accordion_panel"></div>
</div>
```

```jsx
polymorph(document.getElementById('alpha'), {
    panel: {
        'color': 'blue'
    }
});
```

###### Result

```html
<div class="accordion" id="alpha">
    <div class="accordion_panel" style="color: blue;"></div>
    <div class="accordion_panel" style="color: blue;"></div>
</div>
```

You can access the Component's DOM node by passing a Function instead of an Object:

```html
<div class="accordion" id="alpha">
    <div class="accordion_panel"></div>
    <div class="accordion_panel-active"></div>
</div>
```

```jsx
polymorph(document.getElementById('alpha'), {
    panel: panel => {
        const color = panel.matches('[class*="-active"]') ? 'red' : 'blue';

        return {
            'color': color
        }
    }
});
```

###### Shorter Syntax + sQuery

```jsx
polymorph(document.getElementById('alpha'), {
    panel: panel => ({
        'color': panel.modifier('active') ? 'red' : 'blue'
    })
});
```

###### Result

```html
<div class="accordion" id="alpha">
    <div class="accordion_panel" style="color: blue;"></div>
    <div class="accordion_panel-active" style="color: red;"></div>
</div>
```

#### Style Sub-Components

> Where possible, it is recommended to avoid using Sub-Components and stick to regular Components

```html
<div class="header" id="alpha">
    <ul class="header_navigation">
        <li class="header_navigation_item">...</li>
        <li class="header_navigation_item">...</li>
    </ul>
</div>
```

```jsx
polymorph(document.getElementById('alpha'), {
    navigation: {
        'sub-component(item)': {
            'color': 'blue'
        }
    }
});
```

...or if you are confident about not having naming conflicts:

```jsx
polymorph(document.getElementById('alpha'), {
    navigation: {
        item: {
            'color': 'blue'
        }
    }
});
```

###### Result

```html
<div class="header" id="alpha">
    <ul class="header_navigation">
        <li class="header_navigation_item" style="color: blue;">...</li>
        <li class="header_navigation_item" style="color: blue;">...</li>
    </ul>
</div>
```

An alternative approach using [sQuery](#use-with-squery) could be:

```jsx
polymorph(document.getElementById('alpha'), {
    navigation: navigation => {
        navigation.getSubComponents('item').forEach(item => polymorph(item, {
            'color': 'blue'
        }));

        return {
            // navigation component styles
        }
    }
});
```

#### Style Elements with Applied Modifiers

* [Style a Module with Applied Modifiers](#style-a-module-with-applied-modifiers)
* [Style a Component with Applied Modifiers](#style-a-component-with-applied-modifiers)

##### Style a Module with Applied Modifiers

```html
<div class="button-large-round-active" id="alpha"></div>
```

```jsx
polymorph(document.getElementById('alpha'), {
    'background': 'grey',
    'font-size': '14px',

    'modifier(large)': {
        'font-size': '24px'
    },
    'modifier(round)': {
        'border-radius': '4px'
    },
    'modifier(active)': {
        'background-color': 'green'
    },
});
```

###### Alternatively 

```jsx
polymorph(document.getElementById('alpha'), element => ({
    'background': element.matches('[class*="-active"]') ? 'green' : 'grey',
    'font-size': element.matches('[class*="-large"]') ? '24px' : '14px',
    'border-radius': element.matches('[class*="-round"]') ? '4px' : null
}));
```

###### Using sQuery

> [Learn more about sQuery](https://github.com/One-Nexus/sQuery/wiki)

```jsx
polymorph(document.getElementById('alpha'), element => ({
    'background': element.modifier('active') ? 'green' : 'grey',
    'font-size': element.modifier('large') ? '24px' : '14px',
    'border-radius': element.modifier('round') ? '4px' : null
}));
```

###### Result

```html
<div class="button-large-round-active" id="alpha" style="background-color: green; font-size: 24px; border-radius: 4px;"></div>
```

###### Targeting All Buttons

```html
<div class="button"></div>
<div class="button-large-round-active"></div>
<div class="button-active"></div>
```

```jsx
sQuery('button', button => {
    polymorph(button, element => ({
        'background': element.modifier('active') ? 'green' : 'grey',
        'font-size': element.modifier('large') ? '24px' : '14px',
        'border-radius': element.modifier('round') ? '4px' : null
    }));
});
```

###### Result

```html
<div class="button" style="background: grey; font-size: 14px;"></div>
<div class="button-large-round-active" id="alpha" style="background: green; font-size: 24px; border-radius: 4px;"></div>
<div class="button-active" style="background: green; font-size: 14px;"></div>
```

##### Style a Component with Applied Modifiers

###### Example

```html
<div class="accordion" id="alpha">
    <div class="accordion_panel"></div>
    <div class="accordion_panel-active"></div>
</div>
```

```jsx
polymorph(document.getElementById('alpha'), {
    panel: {
        'color': 'blue',

        'modifier(active)': {
            'color': 'red
        }
    }
});
```

###### Alternatively

```jsx
polymorph(document.getElementById('alpha'), {
    panel: panel => ({
        'color': panel.matches('[class*="-active"]') ? 'red' : 'blue'
    })
});
```

###### Using sQuery

> [Learn More about sQuery](https://github.com/One-Nexus/sQuery/wiki)

```jsx
polymorph(document.getElementById('alpha'), {
    panel: panel => ({
        'color': panel.modifier('active') ? 'red' : 'blue'
    })
});
```

#### Style Keywords

* [Component/Sub-Component name](#componentsub-component-name)
* [`modifier(${modifierName})`](#modifiermodifiername)
* [`:hover`](#hover)

##### Component/Sub-Component Name

...as documented by the [Style Components](#style-components) and [Style Sub-Components](#style-sub-components) sections.

##### `modifier(${modifierName})`

...as document by the [Style Elements With Applied Modifiers](#style-elements-with-applied-modifiers) section.

##### `:hover`

> Apply style properties when the element or a child component/sub-component is hovered

```jsx
polymorph(element, {
    someComponent: {
        'color': 'red',
        
        ':hover': {
            'color': 'blue'
        }
    }
});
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

polymorph(element, (element, config) => ({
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

polymorph(element, (element, config, globals) => ({
    'display': element.matches('[class*="-hidden"]') ? 'none' : 'block',
    'position': 'relative',

    someComponent: component => ({
        'color': globals.someUtility(component) ? 'blue' : 'black',
        'font-size': '12px'
    })
}), {}, window.UI);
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
polymorph(document.getElementById('beta'), styles, config, globals, document.getElementById('alpha'))
```

## API

* [.modifier()](#modifier)
* [.repaint()](#repaint)

### .modifier()

> Determine if an HTML element has the specified modifier

```jsx
polymorph.modifier(options = { element, modifier, modifierGlue, namespace })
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
            <td><code>options.element</code></td>
            <td><code><a href="https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement">HTMLElement</a></code></td>
            <td>The HTML element of interest</td>
        </tr>
        <tr>
            <td><code>options.modifier</code></td>
            <td><code>String</code></td>
            <td>The modifier of interest</td>
        </tr>
        <tr>
            <td><code>[options.modifierGlue]</code></td>
            <td><code>String</code></td>
            <td>The glue used to hold modifiers to modules/components (will override default)</td>
        </tr>
        <tr>
            <td><code>[options.namespace]</code></td>
            <td><code>String</code></td>
            <td>The module namespace of the HTML element (will override default)</td>
        </tr>
    </tbody>
</table>

##### Example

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

```jsx
document.querySelectorAll('.accordion').forEach(element => {
    polymorph(element, {
        panel: panel => ({
            'color': polymorph.modifier(panel, 'active') ? 'blue' : 'white'
        })
    }
});
```

###### Result

```html
<div class="accordion">
    <div class="accordion_panel" style="color: white;">
        ...
    </div>
    <div class="accordion_panel-active" style="color: blue;">
        ...
    </div>
</div>
```

### .repaint()

> Repaint the module by re-applying the style rules

```jsx
element.repaint()
```

> This method is attached directly to the DOM element

This is useful for updating the styles after an event that modifiers the DOM, such as a click event which adds an `active` modifier to an element. In order to repaint the element, you should call the `repaint()` method in the same place you call the event handler.

###### Example

```html
<div class="accordion" id="alpha">
    <div class="accordion_panel">
        <div class="accordion_title">foo</div>
        <div class="accordion_content">bar</div>
    </div>
    <div class="accordion_panel">
        <div class="accordion_title">fizz</div>
        <div class="accordion_content">buzz</div>
    </div>
</div>
```

```jsx
polymorph(document.getElementById('alpha'), {
    panel: {
        'background': 'red';

        'modifier(active)': {
            'background': 'blue'
        }
    }
});

// `#alpha` element now has a `repaint()` method
```

```jsx
document.querySelectorAll('.accordion_title').forEach(title => {
    title.addEventListener('click', event => {
        // do event handling...
        event.target.closest('.accordion_panel').classList.add('.accordion_panel-active');
        ...

        // repaint the element
        document.getElementById('alpha').repaint();
        // or: event.target.closest('.accordion').repaint();
    });
});
```

## Events

* [stylesdidmount](#stylesdidmount)
* [elementdidrepaint](#elementdidrepaint)

### stylesdidmount

```js
element.addEventListener('stylesdidmount', event => {
    // do something after element's styles are initially painted
});
```

### elementdidrepaint

```js
element.addEventListener('elementdidrepaint', event => {
    // do something after element has repainted
});
```

## Use With sQuery

> [sQuery](https://github.com/One-Nexus/sQuery) is a JavaScript library for interacting with DOM elements that follow the Synergy naming convention

sQuery is perfect for interacting with `Polymorph`, and isn't included by default to keep bundle size down (as it isn't strictly required for functionality).

Once installed, you can use sQuery to style your modules and components much more easily using the [provided API](https://github.com/One-Nexus/sQuery/wiki#api).

###### Without sQuery

```jsx
document.querySelectorAll('.accordion').forEach(element => {
    polymorph(element, {
        title: title => ({
            'color': title.closest('.accordion_panel-active') ? 'red' : 'blue'
        })
    }
});
```

###### With sQuery

```jsx
sQuery('accordion', element => polymorph(element, {
    title: title => ({
        'color': title.parent('panel').is('active') ? 'red' : 'blue'
    })
}));
```
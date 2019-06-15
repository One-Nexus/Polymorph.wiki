```jsx
polymorph(element, styles, config, globals)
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
            <td><code>(Object|Function|Array)</code></td>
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
    </tbody>
</table>

## Styles

* [`styles` as Object](#styles-as-object)
* [`styles` as Function](#styles-as-function)
* [`styles` as Array](#styles-as-array)
* [Style Root Module](#style-root-module)
* [Style Components](#style-components)
* [Style Sub-Components](#style-sub-components)
* [Style Elements with Applied Modifiers](#style-elements-with-applied-modifiers)
* [Style Elements when Condition is Met](#style-elements-when-condition-is-met)
* [Style Reference Element](#style-reference-element)
* [Style Keywords](#style-keywords)

### `styles` as Object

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

### `styles` as Function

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


### `styles` as Array

You can pass an array of Objects/Functions/Arrys that Polymorph will sequentially execute.

###### Example

> You can also pass an array of properties for components/sub-components

```jsx
polymorph(element, [
    {
        ...
    },

    element => ([
        {
            ...
        },
        {
            ...
        }
    ]),

    [
        {...},
        element => ({...})
    ]
});
```

### Style Root Module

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

### Style Components

> [Learn more](https://github.com/One-Nexus/Synergy/wiki/Modules,-Components-and-Modifiers#components) about Components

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

### Style Sub-Components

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

### Style Elements with Applied Modifiers

* [Style a Module with Applied Modifiers](#style-a-module-with-applied-modifiers)
* [Style a Component with Applied Modifiers](#style-a-component-with-applied-modifiers)

#### Style a Module with Applied Modifiers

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
        'background': 'green'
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

#### Style a Component with Applied Modifiers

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
            'color': 'red'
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
        'color': panel.is('active') ? 'red' : 'blue'
    })
});
```

###### Alternatively

```jsx
polymorph(document.getElementById('alpha'), {
    panel: panel => ([
        {
            styles: {
                'color': 'blue'
            }
        },
        {
            condition: () => panel.is('active'),
            styles: {
                'color': 'red'
            }
        }
    ])
});
```

### Style Elements when Condition is Met

It's possible to apply styles to an element when a certain condition is met (if you only need to apply styles when an element has an applied modifier, see the [Style Elements with Applied Modifiers](#style-elements-with-applied-modifiers) section).

* The condition should be a function that returns a boolean (unless the function returns a `truthy` value, the styles will not be applied) and assigned to the `condition` key
* Styles should be assigned to the `styles` key

```js
const styles = {
    someComponent: {
        condition: () => window.someGlobalCondition,
        styles: {
            // some styles
        }
    }
}
```

The above styles will only be applied if `window.someGlobalCondition` is a `truthy` value.

#### Shorthand Syntax

```js
const styles = {
    someComponent: [() => window.someGlobalCondition, {
        // some styles
    }]
}
```

### Style Reference Element

It's possible to apply styles to a reference element:

* Reference element should be assigned to the `element` key
* Styles should be assigned to the `styles` key

```js
const someReferenceElement = document.getElementById('someElement');

const styles = {
    someIdentifier: {
        element: someReferenceElement,
        styles: {
            // some styles
        }
    }
}
```

#### Shorthand Syntax

```js
const someReferenceElement = document.getElementById('someElement');

const styles = {
    someIdentifier: [someReferenceElement, {
        // some styles
    }]
}
```

### Style Keywords

* [Component/Sub-Component name](#componentsub-component-name)
* [`:hover`](#hover)
* [`:focus`](#focus)
* [`group`](#group)
* [`wrapper`](#wrapper)

#### Component/Sub-Component Name

...as documented by the [Style Components](#style-components) and [Style Sub-Components](#style-sub-components) sections.

#### `:hover`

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

#### `:focus`

> Apply style properties when the element or a child component/sub-component is focused

```js
polymorph(element, {
    someComponent: {
        'outline': 'none',
        
        ':focus': {
            'outline': '2px solid blue'
        }
    }
});
```

#### `group`

> Style a parent `group` element

```html
<div class="group-button">
    <div class="button">Button</div>
    <div class="button">Button</div>
    <div class="button">Button</div>
</div>
```

```js
document.querySelectorAll('.button').forEach(button => {
    polymorph(button, {
        group: {
            'display': 'flex'
        }
    });
});
```

> [This is useful when working with Lucid](https://github.com/One-Nexus/Lucid/wiki/Group)

###### Output

```html
<div class="group-button" style="display: flex;">
    <div class="button">Button</div>
    <div class="button">Button</div>
    <div class="button">Button</div>
</div>
```

#### `wrapper`

> Style a parent `wrapper` element

```html
<div class="wrapper-header">
    <div class="header>...</div>
</div>
```

```js
polymorph(document.querySelector('.header'), {
    wrapper: {
        'position': 'absolute'
    }
});
```

> [This is useful when working with Lucid](https://github.com/One-Nexus/Lucid/wiki/Wrapper)

###### Output

```html
<div class="wrapper-header" style="position: absolute;">
    <div class="header>...</div>
</div>
```

## Config

[Pass a configuration Object to your styles](#expected-signature), allowing you to separate potentially configurable properties from your source code.

###### Example

```js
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

### Module/Component Glue

> [Learn more about modules/components](https://github.com/One-Nexus/Synergy/wiki/Modules,-Components-and-Modifiers)

Polymorph requires a value for `modfierGlue` and `componentGlue`; these values can be set manually via configuration or retrieved dynamically (otherwise they will fallback to `-` and `_` respectively).

#### Via Configuration

```js
polymorph(element, styles, { componentGlue: '__', modifierGlue: '--' }); 
```

#### Dynamically

By assigning the values to a global `window.Synergy` object, they will be picked up automatically by Polymorph.

```js
window.Synergy = {
    componentGlue: '__',
    modifierGlue: '--'
}
```

## Globals

[Pass a global Object to your styles](#expected-signature), allowing you to share common tools and utilities.

###### Example

```js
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
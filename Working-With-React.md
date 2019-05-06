Polymorph is essentially a JavaScript tool for styling DOM elements, and React is essentially a JavaScript tool for rendering DOM elements. Thus, Polymorph can be used to style React components so long as your React components render markup that follows the [Synergy naming convention (including BEM)](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/Synergy-Values#synergy-naming-convention).

The most simple way to conceptualise the Polymorph API is:

```js
polymorph(Element, styles);
```

...where `Element` is the parent DOM node rendered by the React component, and `styles` is the [styles object/function](https://github.com/One-Nexus/Polymorph/wiki/Polymorph()#styles) to apply. The way to do this with React is by using [refs](https://reactjs.org/docs/refs-and-the-dom.html).

Examples:

* [Class Component with ComponentDidMount](#class-component-with-componentdidmount)
* [Function Component with UseEffect Hook](#function-component-with-useeffect-hook)
* [Function Component Using `ref` Attribute](#function-component-using-ref-attribute)

#### Class Component with ComponentDidMount

```jsx
const styles = {...};

class MyComponent extends React.Component {
  constructor(props) {
    super(props);
    this.myRef = React.createRef();
  }

  componentDidMount() {
    polymorph(this.myRef.current, styles);
  }

  render() {
    return (
      <div className='accordion' ref={this.myRef}>
        ...
      </div>
    );
  }
}
```

#### Function Component with UseEffect Hook

```jsx
const styles = {...};

const MyComponent = () => {
  const myRef = React.createRef();

  useEffect(() => polymorph(myRef.current, styles));

  return (
    <div className='accordion' ref={myRef}>
      ...
    </div>
  );
}
```

#### Function Component Using `ref` Attribute

```jsx
const styles = {...};

const MyComponent = () => (
  <div className='accordion' ref={node => polymorph(node, styles)}>
    ...
  </div>
)
```

## Using Lucid To Render BEM DOM Elements

> [Lucid](https://github.com/One-Nexus/Lucid) is a set of higher-order React components for rendering Synergy modules/BEM DOM Elements

Lucid and Polymorph were built in tandem as part of the [`Synergy` framework](https://github.com/One-Nexus/Synergy), so go hand-in-hand together.

###### Example

> This example is adapted from the [Lucid wiki](https://github.com/One-Nexus/Lucid/wiki#example) and shows a complete accordion using Lucid for rendering, Polymorph for styling and React Hooks for functionality

```jsx
const styles = {...};

const Accordion = ({ name = 'accordion', panels, modifiers }) => {
  const [activePanel, setActivePanel] = useState(0);

  return (
    <Module name={name} modifiers={modifiers} styles={styles}>
      {panels.map(({ title, content }, index) => {
        const isActive = (activePanel === index);

        return (
          <Component name='panel' modifiers={[isActive ? 'active' : '']}>
            <Component name='title' onClick={() => setActivePanel(index)}>
              {title}
            </Component>

            <Component name='content'>
              {content}
            </Component>
          </Component>
        )
      })}
    </Module>
  )
};
```
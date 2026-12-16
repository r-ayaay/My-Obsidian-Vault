#react #javascript #framework 

The heart of all react applications are **components**, which is a part of UI.

React element is a plain JS object that maps with a DOM element
react keeps a lightweight representation of the dom element in memory, which is called the Virtual DOM

thats why the library is called "react" it looks for changes made in the virtual DOM and compares it with the actual DOM and changes it to be the same as the virtual DOM, it reacts to state changes. states being the data within an object. thus it is no longer needed that one write code that queries and manipulates the DOM or attach event handlers.

## Components
### Creating a component

```
import React from 'react'

function Header() {
  return (
    <div>

    </div>
  )
}

  

export default Header
```
shortcut: "rfce"

### Example:
```
import React from 'react'
import "./ComponentName.css"

function ComponentName({ attribute1, attribute2}) {
  return (
    <div>
		{attribute1}
    </div>
  )
}

export default ComponentName
```


### Creating Internal Components
```
import React from 'react'
import "./ComponentName.css"

function ComponentName() {
  
  const component2Name = (var) => (
	<div>
		{var}
	</div>
  )
  
  return (
    <div>
		{component2Name('value')}
    </div>
  )
}

export default ComponentName
```

### Functional vs Class Components

#### Functional:
- Simple Functions
- Use these as much as possible
- Absence of 'this' keyword
- Solution without using state
- Mainly responsible for the UI

#### Class:
- More feature rich
- Maintain their own private data - data
- Complex UI logic




## JSX
JavaScript XML - Extension to the JS Language syntax
Writes XML-like code for elements and components
Transpiles to pure JavaScript which is understood by the browsers
Written in `camelCase`

## React Concepts

### Components
building blocks of every react
every componenet is a javascript function that returns markup, not html markup, but in JSX.
you can display dynamic data within curly braces

```
const planet = 'world'
<div>Hello {planet}</div>

const src = "/react.svg"
<img src={src}/>
```


### Fragments
since javascript functions can only return one thing, in react you can only reaturn 1 parent element from a component
```
function App(){
	return(
	<Header/>
	<Main/>
	)
}
```
this will result in an error
you can try to fix it by wrapping the components in a div
```
function App(){
	return(
	<div>
		<Header/>
		<Main/>
	</div>
	)
}
```
but maybe you dont want to add another element to the page
instead you can use an empty component called a `react fragment`
```
function App(){
	return(
	<>
		<Header/>
		<Main/>
	</>
	)
}
```

### Props
If you want to pass data to another component, you use `props`

1. Make prop, give it a value 
```
<Greeting text={'Yo'}/>
```
2. Use prop value
```
function Greeting(props){
	return <h1>{props.text}</h1> 
	)
}
```
props refers to "**PROP**erties" of an object, which is what you get in the parameters of each component

### Children
you can even pass other components as props using the children prop
example:
```
<Parent>
	<Child/>
</Parent>

(within the Parent component)
Function Parent(props){
return <div>{props.children}</div>
}
```
this is great for something called "composition" (about organizing our react components in the most optimal way)

the children prop is useful for creating layout components when you want you children to have the same common layout

### Key props
the key prop is used so react can tell one component apart from another. like for when you're creating a list with the map function 

if you dont have an unique value for each item, you can always use the current index from the map function
```
{items.map((item,index)=>(
	<div key={index}>{item}</div
))}
```

### Rendering 
react knows how and when to render using the virtual dom, VDOM

steps
1. if the state of the react app changes, then react updates the VDOM which is quicker to update than the real dom
2. react uses a process called "diffing" to compare the updated vdom and a prev version to see whats changed
3. react uses a process called "reconciliation" with the dom to update the real dom with the changes found in the diffing process

### Event Handling
handles user interactions such as clicks, mouse movements, and keyboard events.

react has a lot of built-in events such as onlcick, onchange, and onsubmit

### State 
to manage data in react apps, state is used.

state is like a "snapshot", like a picture of the app at any given time 


to manage sate, we dont use js variables, we used special functions like usestate() and usereducer()
```
function Likes(){
	const [likes, setLikes] = useState(0)
	
	const handleClick = () => {
		setClicks(likes + 1)
	}
	return (
	<button onClick={handleClick}>
		Likes: {likes}
	</button>
	)
}
```
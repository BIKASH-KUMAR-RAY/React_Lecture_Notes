# useContext Hook

## 1. Why do we need the useContext Hook?

-> We want to share our states with other components too.

It's easy to share the state if there is a **parent-child relationship**. We can share the state by sending the variable as a prop.

However, when multiple components need the same state, passing props through multiple intermediate components becomes difficult.

There are two concepts we need to understand before learning `useContext`:

## 2. State Lifting

**State lifting** is the process of creating the variable (state) that needs to be shared inside the body of the nearest common ancestor component.

Then, the state can be shared easily with its child components using props.

### Example

Suppose we have three components:

- Header
- Body
- Footer

And all of them need access to a common state called `count`.

We can create the `count` state inside the `App` component (their common parent) and pass it to the required children.

## 3. Props Drilling

**Props drilling** is the process of passing props from a parent component down to its children through multiple levels of components.

For example:

`App → Header → Display`

Here, `App` passes the `count` variable to `Header`, and `Header` passes it to `Display`.

The problem is that sometimes an intermediate component doesn't need the data itself but still has to receive and pass it to its child.

This makes the code difficult to maintain when the component tree becomes large.

## 4. Code Example: State Lifting and Props Drilling

### App.jsx

```jsx
import { useState } from "react";
import Header from "./Header";
import Body from "./Body";
import Footer from "./Footer";

function App() {
    const [count, setCount] = useState(0);

    return (
        <>
            <Header count={count} />
            <Body count={count} setCount={setCount} />
            <Footer />
        </>
    );
}

export default App;
```

### Header.jsx

```jsx
import Display from "./Display";

function Header({ count }) {
    return (
        <>
            <h1>I am blinkit</h1>
            <Display count={count} />
        </>
    );
}

export default Header;
```

### Display.jsx

```jsx
function Display({ count }) {
    return (
        <>
            <h1>I am displaying Count: {count}</h1>
        </>
    );
}

export default Display;
```

### Body.jsx

```jsx
import Counter from "./Counter";

function Body({ count, setCount }) {
    return (
        <>
            <h1>I am the blinkit body</h1>
            <Counter count={count} setCount={setCount} />
        </>
    );
}

export default Body;
```

### Counter.jsx

```jsx
function Counter({ count, setCount }) {
    return (
        <>
            <h1>Counter is: {count}</h1>

            <button onClick={() => setCount(count => count + 1)}>
                Increment
            </button>

            <button onClick={() => setCount(count => count - 1)}>
                Decrement
            </button>
        </>
    );
}

export default Counter;
```

### Footer.jsx

```jsx
function Footer() {
    return (
        <>
            <h1>I am the footer of Blinkit</h1>
        </>
    );
}

export default Footer;
```

## 5. Disadvantages of State Lifting and Props Drilling

The main disadvantage of solving sharing problems like this is that we first need **State Lifting**, followed by **Props Drilling**.

- We have to create the state in the nearest common ancestor.
- We have to pass props through intermediate components.
- Some components don't even need the variables but still have to receive and forward them.
- This makes the code difficult to manage when the component tree becomes large.

Another important point:

When the state changes, React re-renders components that use that state or receive changed props. Intermediate components may also re-render as part of the normal rendering process.

For solving these problems, we use the **useContext Hook**.

---

# useContext Hook

## 6. What is useContext?

The `useContext` Hook allows us to share data between components without manually passing props through every intermediate component.

It works on the principle of **Producer and Consumer**.

- **Producer (Provider):** The component that provides the data.
- **Consumer:** The component that consumes or uses the provided data.

Koi bhi ek component jo data produce karega, woh provide karega, aur jisko zarurat hai woh directly consume kar sakta hai.

We don't need to pass the values again and again through their parent or intermediate components.

### Important concepts

1. `createContext()` – Creates a context.
2. `Provider` – Provides the context value to the components inside it.
3. `useContext()` – Allows a component to consume the context value.

## 7. Creating a Context

First, we need to create a context using `createContext()`.

```jsx
import { createContext } from "react";

export const CounterContext = createContext();
```

Here:

- `createContext()` creates a context object.
- `CounterContext` is the context that will hold the shared data.
- Any component inside its Provider can access the provided value.

## 8. Providing the Context Value

### App.jsx

```jsx
import { createContext, useState } from "react";

import Header from "./Header";
import Body from "./Body";
import Footer from "./Footer";

export const CounterContext = createContext();

function App() {

    const [count, setCount] = useState(0);

    return (
        <>
            <CounterContext.Provider value={{ count, setCount }}>
                <Header />
                <Body />
                <Footer />
            </CounterContext.Provider>
        </>
    );
}

export default App;
```

### Explanation

```jsx
export const CounterContext = createContext();
```

We create a context named `CounterContext`.

```jsx
<CounterContext.Provider value={{ count, setCount }}>
```

Here, we are providing the `count` and `setCount` values to all the components inside the Provider.

**value={{ count, setCount }}**

- `value` is the prop used to provide data.
- `{ count, setCount }` is an object containing the state and its setter function.

By creating this `CounterContext`, anyone among Header, Body, or Footer can use the values sent by the producer.

**Note:** In React 19, you can also use the context object directly as a provider:

```jsx
<CounterContext value={{ count, setCount }}>
    <Header />
    <Body />
    <Footer />
</CounterContext>
```

In earlier React versions, use `CounterContext.Provider`.

## 9. Consuming the Context Value

For consumption, we use the `useContext()` Hook.

### Display.jsx

```jsx
import { useContext } from "react";
import { CounterContext } from "../App";

// values: { count, setCount }

function Display() {

    const { count } = useContext(CounterContext);

    return (
        <>
            <h1>I am displaying Count: {count}</h1>
        </>
    );
}

export default Display;
```

### Explanation

```jsx
const { count } = useContext(CounterContext);
```

- `useContext(CounterContext)` accesses the value provided by the nearest matching Provider.
- We use destructuring to extract `count` from the object.
- We don't need to receive `count` as a prop anymore.

Similarly, we can access `setCount` wherever required.

### Counter.jsx

```jsx
import { useContext } from "react";
import { CounterContext } from "../App";

function Counter() {

    const { count, setCount } = useContext(CounterContext);

    return (
        <>
            <h1>Counter is: {count}</h1>

            <button onClick={() => setCount(count => count + 1)}>
                Increment
            </button>

            <button onClick={() => setCount(count => count - 1)}>
                Decrement
            </button>
        </>
    );
}

export default Counter;
```

Now, `Counter` can directly access both `count` and `setCount` without receiving them through props.

## 10. Understanding the Flow of useContext

The flow works like this:

1. First, we create a context using `createContext()`.
2. We wrap the components that need access to the context inside its Provider.
3. We pass the required data using the `value` prop.
4. The child components can access the data using `useContext()`.
5. Whenever the context value changes, the components consuming that context are updated.

### Example of the component tree

```text
                 App
                  |
          CounterContext.Provider
                  |
          -------------------
          |        |        |
        Header    Body    Footer
          |        |
        Display  Counter
          |        |
       useContext useContext
```

Notice that `Display` and `Counter` can directly access the context value.

We don't have to pass props through `Header` or `Body`.

## 11. Important Points to Remember

1. `createContext()` is used to create a context.
2. The Provider is used to provide data to child components.
3. `useContext()` is used to consume the context value.
4. Components must be inside the corresponding Provider to access its provided value.
5. We can share multiple values together by passing an object through the `value` prop.
6. We can share states, functions, objects, themes, authentication information, etc.
7. If the context value changes, components consuming that context re-render to receive the updated value.

### Does useContext prevent re-rendering?

No!

This is a very important point.

`useContext` solves the problem of **Props Drilling**, but it does not prevent unnecessary re-renders automatically.

Whenever the value provided by a Context changes, the components consuming that Context are notified and re-render.

For example:

```jsx
<CounterContext.Provider value={{ count, setCount }}>
```

Whenever `count` changes, a new object is created:

```jsx
{ count, setCount }
```

Therefore, components consuming this context receive the updated value.

---

## 12. State Lifting vs Props Drilling vs useContext

| Concept | Meaning |
|---|---|
| State Lifting | Moving state to the nearest common parent component. |
| Props Drilling | Passing props through multiple component levels. |
| useContext | Sharing values without manually passing props through intermediate components. |

## 13. Real-Life Use Cases of useContext

Some common use cases are:

- **Theme:** Sharing dark/light mode across components.
- **Authentication:** Sharing logged-in user information.
- **Language:** Sharing the selected language across the application.
- **Shopping Cart:** Sharing cart information between different components.
- **User Settings:** Sharing common application settings.

## 14. When should we use useContext?

Use `useContext` when multiple components at different levels of the component tree need access to the same data.

However, for simple parent-child communication, passing props is perfectly fine.

Don't use Context for every state. Use it when sharing data across multiple components makes the code simpler.

---

**Quick Revision:**

- `createContext()` → Creates a context.
- `Provider` → Provides data.
- `value` → Contains the data to be shared.
- `useContext()` → Consumes the data.
- State Lifting → Moves state to the nearest common ancestor.
- Props Drilling → Passes props through intermediate components.
- useContext → Avoids manually passing props through every intermediate component.
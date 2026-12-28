# React Router

## 1. What is React Router?

When we make different pages using the anchor (`<a>`) tag in HTML, it loads the page again and again. It has to remove the existing HTML first and then load it again.

This just ruins the user experience. So instead of using it, we use React in order to create React components using JS for a better user experience.

When JS runs, only the React DOM changes the required parts of the page. The whole content isn't changed; only the necessary changes in the DOM are made, which leads to a smoother user experience.

**React Router** is a library used for navigation between different components or pages in a React application without performing a full-page reload.

### Why Do We Need React Router?

- It allows us to navigate between different pages.
- It prevents unnecessary full-page reloads.
- It provides a smoother user experience.
- It allows us to create nested routes.
- It helps us manage navigation in single-page applications (SPAs).

**Note:** React Router does not mean that React never updates the DOM. It updates the required parts of the DOM when the route changes.

---

## 2. Installing React Router

Install it first using:

```bash
npm i react-router
```

This installs React Router in our project.

---

## 3. Creating Different Pages

Create different components for different pages.

### Home.js

```jsx
export default function Home() {
    return (
        <h1>Welcome to Home Page</h1>
    )
}
```

### Contact.js

```jsx
export default function Contact() {
    return (
        <h1>Welcome to Contact Page</h1>
    )
}
```

### Dashboard.js

```jsx
export default function Dashboard() {
    return (
        <h1>Welcome to our Dashboard</h1>
    )
}
```

We want that whenever we write Dashboard in our browser after:

```text
localhost:2000/Dashboard
```

Or:

```text
localhost:2000/Contact
```

That particular page should be loaded.

This is achievable using React Router.

---

## 4. Setting Up BrowserRouter, Routes and Route

Starting with the import:

```jsx
import { BrowserRouter, Routes, Route } from "react-router";
```

Now we start with App.

```jsx
function App() {

    return (
        <BrowserRouter>
            <Routes>
                <Route path="/" element={<Home></Home>}></Route>

                <Route path="/Contact" element={<Contact></Contact>}></Route>

                <Route path="/Dashboard" element={<Dashboard></Dashboard>}></Route>
            </Routes>
        </BrowserRouter>
    )
}
```

### Understanding the Components

**1. BrowserRouter**

`BrowserRouter` marks the starting of the routing and provides routing functionality to the application.

It uses the browser's History API to manage navigation.

**2. Routes**

`Routes` acts as a container for all the routes that we want to define.

**3. Route**

`Route` defines which component should be displayed when a particular URL path is visited.

Example:

```jsx
<Route path="/Dashboard" element={<Dashboard></Dashboard>}></Route>
```

This means that whenever `/Dashboard` is written in the browser URL, just take it or route me to that particular page.

It renders the Dashboard component when the URL matches `/Dashboard`.

### Understanding the Route Syntax

```jsx
<Route path="/Contact" element={<Contact />} />
```

- `path`: Defines the URL.
- `element`: Defines which component should be displayed.

### Important Point

`BrowserRouter` marks the starting of routing, and along with it, we need to mark which pages we have to route.

The `Route` component itself does not navigate anywhere. It only defines the mapping between a URL and a component.

---

## 5. New Concept of Link

We can create buttons or links to different pages without refreshing the page.

For this, we use the `Link` component.

Import:

```jsx
import { BrowserRouter, Routes, Route, Link } from "react-router";
```

Example:

```jsx
<BrowserRouter>

    <nav>
        <Link to="/">Home</Link>
        <Link to="/Contact">Contact</Link>
        <Link to="/Dashboard">Dashboard</Link>
    </nav>

</BrowserRouter>
```

### What is Link?

The `Link` component is used for navigation between different routes without performing a full-page reload.

Example:

```jsx
<Link to="/Contact">Contact</Link>
```

- `to`: Specifies the path where we want to navigate.
- `Contact`: Text displayed on the screen.

### Difference Between Anchor Tag and Link

| Anchor (`<a>`) | Link |
|---|---|
| Used for normal HTML navigation. | Used for React Router navigation. |
| Usually performs a full-page navigation. | Performs client-side navigation. |
| Reloads the document for a different page. | Does not perform a full-page reload for internal routes. |
| Uses `href`. | Uses `to`. |

Example:

```html
<a href="/Contact">Contact</a>
```

```jsx
<Link to="/Contact">Contact</Link>
```

**Remember:** Use `Link` for navigation between pages inside your React application.

---

# 6. How to Do Nested Routing?

Nested routing means creating routes inside another route.

For example, suppose we have a Details page, and inside that page, we want to navigate to:

- Hello
- Hi
- Zero

These pages will be displayed inside the Details page.

### Step 1: Create Details.jsx

```jsx
export default function Details() {

    return (
        <h1>Welcome to the details page</h1>
    )
}
```

Import this in first.js:

```jsx
import Details from "./src/Details";
```

### Step 2: Add the Details Route

In `first.js`:

```jsx
<Route path="/Details" element={<Details />} />
```

Now whenever we visit `/Details`, the Details component will be displayed.

### Step 3: Create Two More Files: Hello and Hi

**Hello.jsx**

```jsx
export default function Hello() {

    return (
        <h1>I am hello</h1>
    )
}
```

**Hi.jsx**

```jsx
export default function Hi() {

    return (
        <h1>I am Hi</h1>
    )
}
```

### Step 4: Create One More File: Zero.jsx

```jsx
export default function Zero() {

    return (
        <h1>I am Zero</h1>
    )
}
```

### Step 5: Create Nested Routes

After creating all these files, move to `first.js` and start creating nested routes.

```jsx
<Route path="/Details" element={<Details />}>
    <Route index element={<Zero></Zero>}></Route>

    <Route path="Hello" element={<Hello></Hello>}></Route>

    <Route path="Hi" element={<Hi></Hi>}></Route>
</Route>
```

### Understanding Nested Routes

Here, we have created three child routes inside the Details route.

| Route | Component | URL |
|---|---|---|
| Parent route | Details | `/Details` |
| Index route | Zero | `/Details` |
| Child route | Hello | `/Details/Hello` |
| Child route | Hi | `/Details/Hi` |

**For the initial page, use `index`** so that whenever we open the parent page, that page is shown as the initial page (by default).

Example:

```jsx
<Route index element={<Zero />} />
```

This means that whenever we open `/Details`, the Zero component will be displayed inside the Details page.

### Important: Nested Navigation Paths

For nested navigation, use this without `/` at the beginning.

```jsx
<Route path="Hi" element={<Hi></Hi>}></Route>
```

Instead of:

```jsx
<Route path="/Hi" element={<Hi></Hi>}></Route>
```

A relative child path is automatically appended to its parent route.

For example:

```text
Parent route: /Details
Child route:  Hi

Final URL: /Details/Hi
```

---

## 7. What is Outlet?

Now come back to `Details.jsx`, the main page from where our nested routing started.

We need to display the child components inside the Details component.

For this, we use the `Outlet` component.

### Details.jsx

```jsx
import { Outlet } from "react-router";

export default function Details() {

    return (
        <>
            <h1>Welcome to the details page</h1>

            <Outlet></Outlet>
        </>
    )
}
```

### Understanding Outlet

Import:

```jsx
import { Outlet } from "react-router";
```

This is used for rendering the content of nested routes.

```jsx
<Outlet></Outlet>
```

This helps us in rendering the details in the nested pages and rendering only the matched child page at once.

For example:

When we visit:

```text
/Details/Hello
```

The following will be displayed:

```text
Welcome to the details page

I am hello
```

When we visit:

```text
/Details/Hi
```

The following will be displayed:

```text
Welcome to the details page

I am Hi
```

When we visit:

```text
/Details
```

The following will be displayed:

```text
Welcome to the details page

I am Zero
```

**Important:** The parent component is rendered, and the matched child route is rendered at the position where we place `Outlet`.

If we don't use `Outlet` in the parent component, the child route's content will not appear inside that parent component.

---

## 8. Nested Navigation Using Link

And for the navigation links, changes are made to the code.

### Details.jsx

```jsx
import { Outlet, Link } from "react-router";

export default function Details() {

    return (
        <>
            <nav>
                <Link to="/Details">Details</Link>
                <Link to="Hello">Hello</Link>
                <Link to="Hi">Hi</Link>
            </nav>

            <h1>Welcome to the details page</h1>

            <Outlet></Outlet>
        </>
    )
}
```

### Understanding the Navigation

```jsx
<Link to="/Details">Details</Link>
```

Navigates to the parent Details route.

```jsx
<Link to="Hello">Hello</Link>
```

Navigates to the Hello child route relative to the current route hierarchy.

```jsx
<Link to="Hi">Hi</Link>
```

Navigates to the Hi child route relative to the current route hierarchy.

**Note:** Relative links are resolved according to the current route hierarchy. You can also explicitly write:

```jsx
<Link to="/Details/Hello">Hello</Link>
<Link to="/Details/Hi">Hi</Link>
```

These are absolute paths and always navigate to the specified URLs.

---

# 9. Complete Folder Structure

Our project can look something like this:

```text
src/
│
├── Home.jsx
├── Contact.jsx
├── Dashboard.jsx
├── Details.jsx
├── Hello.jsx
├── Hi.jsx
├── Zero.jsx
│
├── App.jsx
└── main.jsx
```

---

# 10. Important Concepts for Revision

| Concept | Purpose |
|---|---|
| `BrowserRouter` | Enables browser-based routing. |
| `Routes` | Groups route definitions. |
| `Route` | Defines URL-to-component mapping. |
| `Link` | Navigates without a full-page reload. |
| `Outlet` | Displays matched child routes. |
| `index` | Defines the default child route. |
| Nested Routing | Creates child routes inside parent routes. |
| `path` | Specifies the URL path. |
| `element` | Specifies the component to render. |
| `to` | Specifies the navigation destination in Link. |

## Important Imports

```jsx
import {
    BrowserRouter,
    Routes,
    Route,
    Link,
    Outlet
} from "react-router";
```

**Note:** The examples above use the current `react-router` package import style. In many existing React projects and tutorials, you may also see these imports coming from `react-router-dom`. Follow the package and version used in your project.

## Quick Revision of URL Structure

```text
/                       → Home
/Contact                → Contact
/Dashboard              → Dashboard

/Details                → Details + Zero
/Details/Hello          → Details + Hello
/Details/Hi             → Details + Hi
```

**Remember:**

- `BrowserRouter` enables routing.
- `Routes` contains all route definitions.
- `Route` defines which component should be rendered.
- `Link` helps us navigate between routes.
- `Outlet` renders nested child routes.
- `index` specifies the default child route.


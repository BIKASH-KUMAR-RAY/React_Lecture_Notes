# React Hook Form

## 1. What is React Hook Form?

React Hook Form is a library used in React to handle forms efficiently.

It provides us with an easier way to:
- Manage form inputs.
- Handle form submissions.
- Validate user inputs.
- Display error messages.
- Reduce unnecessary re-renders.

## 2. Installation

To install React Hook Form, use the following command:

```bash
npm install react-hook-form
```

Then visit the [React Hook Form website](https://react-hook-form.com/) to explore its documentation and examples.

## 3. Basic Syntax

```jsx
import { useForm } from "react-hook-form";

function Form() {
    const { register, handleSubmit } = useForm();

    function submitForm(data) {
        console.log(data);
    }

    console.log("render");

    return (
        <>
            <form onSubmit={handleSubmit(submitForm)}>
                <div>
                    <label htmlFor="first">Name: </label>
                    <input id="first" {...register('name')} />
                </div>

                <div>
                    <label htmlFor="second">Age: </label>
                    <input id="second" {...register('age')} />
                </div>

                <div>
                    <label htmlFor="third">Password: </label>
                    <input id="third" {...register('password')} />
                </div>

                <button>Submit</button>
            </form>
        </>
    );
}

export default Form;
```

### Understanding the code

**1. `useForm()`**

```jsx
const { register, handleSubmit } = useForm();
```

`useForm()` is a hook provided by React Hook Form.

It gives us different methods to manage our forms.

- `register`: Registers an input field with React Hook Form.
- `handleSubmit`: Handles form submission and validates the form before calling our submit function.

**2. Understanding register**

```jsx
<input id="first" {...register('name')} />
```

Here, we register `name` as a parameter or as an input field.

- `register('name')` connects the input field with React Hook Form.
- It returns properties such as `name`, `onChange`, `onBlur`, and `ref`.
- The spread operator (`...`) passes these properties to the input element.

When the form is submitted, the entered values are collected into an object.

For example, if we enter:

```text
Name: Rohit
Age: 20
Password: 12345
```

The output will be:

```javascript
{
    name: "Rohit",
    age: "20",
    password: "12345"
}
```

**3. Understanding handleSubmit**

```jsx
<form onSubmit={handleSubmit(submitForm)}>
```

`handleSubmit()` handles the form submission.

It performs the following operations:

1. Prevents the browser's default form submission behaviour.
2. Collects the registered input values.
3. Performs validation if validation rules are provided.
4. Calls `submitForm(data)` if validation is successful.

```jsx
function submitForm(data) {
    console.log(data);
}
```

Here, `data` contains all the registered input values.

## 4. How does React Hook Form reduce re-renders?

Here we can see that with React Hook Form, the component does not get re-rendered again and again whenever we type something into an input field.

This is because React Hook Form uses an efficient form management approach.

It primarily uses:
- Uncontrolled components.
- DOM references.
- Internal form state management.

Unlike the usual controlled component approach, where every input change can update React state using `useState`, React Hook Form can read input values directly from the DOM.

### Connection with useRef

It also follows a similar principle to the `useRef` hook because it uses references to interact with DOM elements.

In `useRef`, we create a reference that points to a DOM element or stores a mutable value.

React Hook Form also uses references internally to access and manage input elements.

However, they are not exactly the same:

- `useRef` is a React hook used to store mutable values or access DOM elements.
- React Hook Form is a complete form management library that internally uses references and other techniques to manage form data.

**Important:** React Hook Form does not guarantee that the entire component will never re-render. It minimizes unnecessary re-renders, and its behaviour depends on what form state and values we subscribe to.

## 5. Form Validation and Error Handling

React Hook Form gives us an efficient way to handle errors too.

We can directly provide validation rules inside the `register()` function.

### Example 1: Required Validation

```jsx
const {
    register,
    handleSubmit,
    formState: { errors }
} = useForm();

<div>
    <input
        id="first"
        {...register('name', {
            required: "Name can't be empty"
        })}
    />

    {errors.name && <span>{errors.name.message}</span>}
</div>
```

### Explanation

- `formState` contains information about the current form state.
- `errors` stores validation errors.
- `required` makes the input field compulsory.
- If the user leaves the name field empty, the error message will be displayed.

```jsx
{errors.name && <span>{errors.name.message}</span>}
```

This is conditional rendering.

It means that if `errors.name` exists, the error message will be displayed.

### Example 2: Min and Max Validation

We can also specify minimum and maximum values for an input.

```jsx
<div>
    <input
        id="second"
        {...register('age', {
            min: {
                value: 10,
                message: "Minimum age should be 10"
            },
            max: {
                value: 80,
                message: "Maximum age should be 80"
            }
        })}
    />

    {errors.age && <span>{errors.age.message}</span>}
</div>
```

**Note:** `min` and `max` are separate validation rules. We should not write `min` twice.

For numeric validation, use `type="number"`:

```jsx
<input
    type="number"
    {...register('age', {
        valueAsNumber: true,
        min: {
            value: 10,
            message: "Minimum age should be 10"
        },
        max: {
            value: 80,
            message: "Maximum age should be 80"
        }
    })}
/>
```

Here:
- `valueAsNumber: true` converts the input value into a number.
- `min` checks the minimum allowed value.
- `max` checks the maximum allowed value.

## 6. What is Zod?

If we keep writing error messages and validation rules near the input fields, the code gets quite messy.

So instead, we use **Zod**.

Zod is a TypeScript-first schema validation library that helps us create validation rules and error messages separately.

It helps us:
- Validate input fields.
- Create error messages.
- Define the structure of our form data.
- Keep validation logic separate from our React components.

### Installation

First, install Zod:

```bash
npm install zod
```

## 7. Creating a Schema Using Zod

A schema is basically a structure that defines what type of data we expect and what validation rules should be applied to it.

```jsx
import { z } from "zod";

const formSchema = z.object({
    name: z.string()
        .min(3, "Minimum length should be 3")
        .max(20, "Maximum length should be 20"),

    age: z.coerce.number()
        .min(10, "Minimum age should be 10")
        .max(80, "Maximum age should be 80")
});
```

### Explanation

**1. `z.object()`**

```jsx
z.object({
    // properties
});
```

It defines an object schema containing different properties.

**2. `z.string()`**

```jsx
name: z.string()
```

It specifies that the name should be a string.

**3. `.min()` and `.max()`**

```jsx
.min(3, "Minimum length should be 3")
.max(20, "Maximum length should be 20")
```

These methods specify the minimum and maximum length of the string.

**4. `z.coerce.number()`**

```jsx
age: z.coerce.number()
```

HTML input values are generally received as strings.

For example, if the user enters `20`, the input value may be `"20"`.

`z.coerce.number()` converts the value into a number before validating it.

**5. `.min()` and `.max()` for numbers**

```jsx
age: z.coerce.number()
    .min(10)
    .max(80)
```

This ensures that the age must be between 10 and 80.

## 8. Connecting Zod with React Hook Form

For attaching the Zod schema to React Hook Form, we use a resolver.

A resolver acts as a bridge between React Hook Form and an external validation library such as Zod.

### Installation

Install the resolver package:

```bash
npm install @hookform/resolvers
```

### Importing Zod Resolver

```jsx
import { zodResolver } from "@hookform/resolvers/zod";
```

### Connecting the Schema

```jsx
const {
    register,
    handleSubmit,
    formState: { errors }
} = useForm({
    resolver: zodResolver(formSchema)
});
```

### Explanation

```jsx
resolver: zodResolver(formSchema)
```

Here, we attach our Zod schema to React Hook Form.

Now, whenever the form is submitted:

1. React Hook Form collects the input values.
2. The resolver passes the values to Zod.
3. Zod checks the values against the schema.
4. If validation fails, the errors are stored in `formState.errors`.
5. If validation succeeds, the `submitForm()` function gets called with the validated data.

## 9. Complete Example: React Hook Form + Zod

```jsx
import { useForm } from "react-hook-form";
import { z } from "zod";
import { zodResolver } from "@hookform/resolvers/zod";

// Creating the schema
const formSchema = z.object({
    name: z.string()
        .min(3, "Minimum length should be 3")
        .max(20, "Maximum length should be 20"),

    age: z.coerce.number()
        .min(10, "Minimum age should be 10")
        .max(80, "Maximum age should be 80"),

    password: z.string()
        .min(6, "Password must contain at least 6 characters")
});

function Form() {

    const {
        register,
        handleSubmit,
        formState: { errors }
    } = useForm({
        resolver: zodResolver(formSchema)
    });

    function submitForm(data) {
        console.log(data);
    }

    return (
        <>
            <form onSubmit={handleSubmit(submitForm)}>

                <div>
                    <label htmlFor="first">Name: </label>
                    <input id="first" {...register('name')} />
                    {errors.name && <span>{errors.name.message}</span>}
                </div>

                <div>
                    <label htmlFor="second">Age: </label>
                    <input id="second" {...register('age')} />
                    {errors.age && <span>{errors.age.message}</span>}
                </div>

                <div>
                    <label htmlFor="third">Password: </label>
                    <input
                        id="third"
                        type="password"
                        {...register('password')}
                    />
                    {errors.password && <span>{errors.password.message}</span>}
                </div>

                <button type="submit">Submit</button>

            </form>
        </>
    );
}

export default Form;
```

## 10. Important Things to Remember

| Concept | Purpose |
|---|---|
| `useForm()` | Initializes React Hook Form |
| `register()` | Registers input fields |
| `handleSubmit()` | Handles form submission |
| `formState` | Provides information about form state |
| `errors` | Stores validation errors |
| `z.object()` | Creates an object schema |
| `z.string()` | Validates string values |
| `z.number()` | Validates number values |
| `z.coerce.number()` | Converts values into numbers before validation |
| `zodResolver()` | Connects Zod with React Hook Form |

### Overall Flow

```text
User enters data
       |
       v
React Hook Form (register)
       |
       v
User submits the form
       |
       v
handleSubmit()
       |
       v
Zod Resolver
       |
       v
Zod Schema Validation
       |
       v
  Is data valid?
     /      \
   Yes       No
    |         |
    v         v
submitForm   errors
    |         |
    v         v
Process     Display
data        error messages
```

**Remember:** React Hook Form handles form management, whereas Zod handles schema-based validation. The resolver connects both libraries.
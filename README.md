# React-HandlingSideEffectswith-useEffect

# React useEffect Assignment

## Q1. Fetch and Display User Data
A `UserData` component fetches user information from an API using `useEffect`.
- Displays "Loading..." while fetching data
- Shows user name, email, and phone after data loads

## Q2. Counter Application With Alert
A `Counter` component:
- Uses `useState` to manage count
- Increments count on button click
- Uses `useEffect` with dependency array
- Shows an alert when count is divisible by 3

---

## Q3. Component Lifecycle & Cleanup Function

### a) Component Lifecycle in Functional Components

React functional components use the `useEffect` hook to manage lifecycle behavior:

- **Mount Phase**
```js
useEffect(() => {}, []);
Update Phase

useEffect(() => {}, [dependencies]);


Runs whenever the specified dependencies change.

Unmount Phase

useEffect(() => {
  return () => {
    // cleanup code
  };
}, []);


Runs when the component unmounts.

b) Cleanup Function

A cleanup function is a function returned from useEffect.

Why it is needed:

Prevents memory leaks

Clears timers, subscriptions, or event listeners

Keeps the application efficient and bug-free
# Short Response: useEffect, Fetching, and the Vite Proxy

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1 — useEffect and the Dependency Array

Explain what `useEffect` does and the role of the dependency array. In your answer, describe the difference in behavior between these three calls:

```js
useEffect(sideEffect);
useEffect(sideEffect, []);
useEffect(sideEffect, [currentUser]);
```

**Your answer:**

`useEffect` is a React Hook used to run side effects in a component, such as fetching data, updating the DOM, or setting up timers. The dependency array controls when the effect should run.

`useEffect(sideEffect)`: runs after every render of the component.

`useEffect(sideEffect, [])`: runs only once after the initial render because the dependency array is empty.

`useEffect(sideEffect, [currentUser])`: runs after the first render and again whenever currentUser changes. This allows React to re-run effects only when specific data changes, improving performance and preventing unnecessary side effects.

## Question 2 — Why Not `async` Directly?

The code below throws an error. Explain why and what the correct workaround is?

```jsx
// This throws an error — why?
const loadData = async () => {
  const { data } = await loadData();
  setData(data);
};

useEffect(loadData, []);
```

**Your answer:**

The code throws an error because `useEffect` expects its callback to either return nothing or return a cleanup function, but an `async` function always returns a `Promise`. `React` does not know how to handle a `Promise` as a cleanup function, so using an `async` function directly in `useEffect` causes problems.

The correct workaround is to define an async function inside the effect and then call it

```js
useEffect(() => {
  const loadData = async () => {
    const { data } = await loadData();
    setData(data);
  };

  loadData();
} []);

useEffect(loadData, []);
```

## Question 3 — Refetch After Write

Describe the **refetch-after-write** pattern. Why do we re-fetch the full list from the server after a POST, PATCH, or DELETE, rather than just updating the state array directly in the frontend?

**Your answer:**

The refetch-after-write pattern means re-fetching data from the server after creating, updating, or deleting data with `POST`, `PATCH`, or `DELETE` requests. Instead of manually updating the frontend state array, the frontend requests the updated data from the server again.

This is important because the server is the source of truth. The server may modify the data before returning it, like generating IDs, timestamps, or applying validation rules. Re-fetching also prevents the frontend from becoming out of sync with the database and ensures all users see the most accurate and updated information.

## Question 4 — Same-Origin vs. Cross-Origin and the Vite Proxy

In development, the React app runs on `http://localhost:5173` and the Express server runs on `http://localhost:8080`.

(a) If you write `fetch('/api/entries')` in your React code, what origin does the request go to (without a proxy)?

(b) What does the Vite proxy do, and how does it solve that problem?

(c) Why don't we need the proxy in production?

**Your answer:**

Without a proxy, `fetch('/api/entries')` sends the request to the same origin as the React app, which is `http://localhost:5173/api/entries` because relative paths always use the current origin.

The Vite proxy intercepts requests like `/api/entries` and forwards them to the Express server running on `http://localhost:8080`. This allows the frontend to make requests using relative paths while avoiding cross-origin issues during development.

We do not need the proxy in production because the frontend and backend are usually served from the same deployed origin or domain. Since both resources come from the same origin, the browser does not block the requests with `CORS` restrictions.

## Question 5 — Bug Fix

The component below is supposed to fetch a list of posts when the user types a search query and hits Search. But it has a bug: every time any state in `App` updates (for any reason), the fetch fires again — even when the search query hasn't changed.

Identify the bug and explain why the original code causes this behavior. Then explain how you would fix it.

```jsx
const App = () => {
  const [query, setQuery] = useState("");
  const [posts, setPosts] = useState([]);
  const [count, setCount] = useState(0);

  // Bug is here
  useEffect(() => {
    const load = async () => {
      if (!query) return;
      const { data } = await searchPosts(query);
      setPosts(data);
    };
    load();
  });

  return (
    <>
      <button onClick={() => setCount((c) => c + 1)}>
        Clicked {count} times
      </button>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <button onClick={() => {}}>Search</button>
      <PostList posts={posts} />
    </>
  );
};
```

**Your answer:**

The bug is that the `useEffect` call is missing a dependency array. Without one, the effect runs after every render of the component. Since updating unrelated state like count causes a re-render, the fetch runs again even though the search query has not changed.

Add query as a dependency:

```js
useEffect(() => {
  const load = async () => {
    if (!query) return;

    const { data } = await searchPosts(query);
    setPosts(data);
  };

  load();
}, [query]);
```

Now the effect only runs when query changes. This prevents unnecessary API requests and improves performance by avoiding repeated fetches caused by unrelated state updates.

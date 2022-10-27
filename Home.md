# React Router
- Package that helps with navigation between components in a SPA
- Example:
```js
function App() {
  return (
    <BrowserRouter>
      <nav>Navigation Bar</nav>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/another" element={<AnotherPage />} />
        <Route path="*" element={<ErrorPage />} />
      </Routes>
      <footer>This is a Footer</footer>
    </BrowserRouter>
  );
}
```

## Link to another page from one component
- Example:
```js
const Home = () => {
  return (
    <div>
      <h2>Home Page</h2>
      <Link to="/about">About</Link>
    </div>
  );
};
```

## Build Shared Components
- Define App.js with definition of all the routes. In this example `SharedLayout` has the components that will repeat in every page
```js
function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<SharedLayout />}>
          <Route index element={<Home />} />
          <Route path="*" element={<Error />} />
        </Route>
      </Routes>
    </BrowserRouter>
  );
}
```

- Define the contents of the `SharedLayout` as follows:
```js
const SharedLayout = () => {
  return (
    <>
      <Navbar />
      <Outlet />
    </>
  );
};

```
- The index page is the one that gets loaded with no page request in the browser


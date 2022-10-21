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

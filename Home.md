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

## Access Request Param via Link
- using relative path in the path variable of a route, request parameter can be accessed in the target page. Example:
  [App.js](#):
  ```js
  function App() {
    return (
      <BrowserRouter>
        <Routes>
          <Route>
            <Route index element={<Home />} />
            <Route path="member" element={<MembersDisplay />} />
            <Route path="member/:memId" element={<MemberDetails />} />
          </Route>
        </Routes>
      </BrowserRouter>
    );
  }
  ```

  [MemberDisplay.js](#)
  ```js
  const MembersDisplay = () => {
    return (
      <section className="secton">
        <h2>Products</h2>
        <div className="products">
          {memberData.map((member) => {
            return (
              <article key={member.memId}>
                <h4>{member.memName}</h4>
                <Link to={`/member/${member.memId}`}>Member Details</Link>
              </article>
            );
          })}
        </div>
      </section>
    );
  };
  ```

  [MemberDetails.js](#)
  ```js
  const MemberDetails = () => {
    const { memId } = useParams();
    const memberObj = memberData.find((member) => member.memId === Number(memId));
    const { memName } = memberObj;
    return (
      <section className="section product">
        <h4>{memName}</h4>
      </section>
    );
  };
  ```

## useNavigate to navigate to another page as alternative to Link
```js
const Login = ({ setUser }) => {
  const navigate = useNavigate();

  const handleSubmit = async (e) => {
    e.preventDefault();
    if (!name || !email) return;
    setUser({ name: name, email: email });
    navigate("/userinfo");
  };
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");

  return (
    <section>
      <form className="form" onSubmit={handleSubmit}>
        <h5>Login</h5>
        <div className="form-row">
          <label htmlFor="username" className="form-label">
            User Name
          </label>
          <input
            type="text"
            className="form-input"
            id="username"
            value={name}
            onChange={(e) => setName(e.target.value)}
          />
        </div>
        <div className="form-row">
          <label htmlFor="email" className="form-label">
            Email
          </label>
          <input
            type="text"
            id="email"
            value={email}
            onChange={(e) => setEmail(e.target.value)}
          />
        </div>
        <div className="form-row">
          <button type="submit" className="btn">
            Submit
          </button>
        </div>
      </form>
    </section>
  );
};
```
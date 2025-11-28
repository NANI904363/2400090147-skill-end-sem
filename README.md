<!DOCTYPE html>
<html>
<head>
  <title>Dynamic Website</title>
  <script src="https://unpkg.com/react@18/umd/react.development.js"></script>
  <script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

  <style>
    body { font-family: Arial; padding: 20px; }
    input { margin: 5px; padding: 6px; width: 200px; }
    button { padding: 6px 12px; margin-top: 10px; }
    .box { border: 1px solid #ccc; padding: 20px; width: 260px; }
  </style>
</head>
<body>

<div id="root"></div>

<script type="text/babel">

function useForm(initial, callback) {
  const [v, setV] = React.useState(initial);

  const change = (e) => {
    setV({ ...v, [e.target.name]: e.target.value });
  };

  const submit = (e) => {
    e.preventDefault();
    callback(v);
  };

  return { v, change, submit };
}

function Register({ goLogin }) {
  const { v, change, submit } = useForm(
    { name: "", email: "", pass: "" },
    (data) => {
      localStorage.setItem("user", JSON.stringify(data));
      alert("Registration Successful!");
      goLogin();
    }
  );

  return (
    <div className="box">
      <h3>Register</h3>
      <form onSubmit={submit}>
        <input name="name" placeholder="Name" value={v.name} onChange={change} /><br/>
        <input name="email" placeholder="Email" value={v.email} onChange={change} /><br/>
        <input name="pass" placeholder="Password" type="password" value={v.pass} onChange={change} /><br/>
        <button>Register</button>
      </form>
    </div>
  );
}

function Login({ goHome }) {
  const { v, change, submit } = useForm(
    { email: "", pass: "" },
    (data) => {
      const user = JSON.parse(localStorage.getItem("user"));
      if (!user) return alert("No user found. Register first.");

      if (data.email === user.email && data.pass === user.pass) {
        localStorage.setItem("loggedIn", "true");
        goHome(user);
      } else {
        alert("Incorrect email or password!");
      }
    }
  );

  return (
    <div className="box">
      <h3>Login</h3>
      <form onSubmit={submit}>
        <input name="email" placeholder="Email" value={v.email} onChange={change} /><br/>
        <input name="pass" placeholder="Password" type="password" value={v.pass} onChange={change} /><br/>
        <button>Login</button>
      </form>
    </div>
  );
}

function Home({ user, logout }) {
  return (
    <div className="box">
      <h3>Welcome, {user.name}</h3>
      <p>Email: {user.email}</p>
      <button onClick={logout}>Logout</button>
    </div>
  );
}

function App() {
  const [page, setPage] = React.useState("login");
  const [user, setUser] = React.useState(null);

  const goHome = (u) => { setUser(u); setPage("home"); };
  const logout = () => { localStorage.removeItem("loggedIn"); setPage("login"); };

  return (
    <div>
      {page === "login" && <Login goHome={goHome} />}
      {page === "register" && <Register goLogin={() => setPage("login")} />}
      {page === "home" && <Home user={user} logout={logout} />}

      <br/>
      {page !== "register" && (
        <button onClick={() => setPage("register")}>Go to Register</button>
      )}
      {page !== "login" && (
        <button onClick={() => setPage("login")}>Go to Login</button>
      )}
    </div>
  );
}

ReactDOM.createRoot(document.getElementById("root")).render(<App />);

</script>

</body>
</html>

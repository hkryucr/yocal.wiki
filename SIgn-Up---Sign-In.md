Yelp's Sign up/ Sign in and homepage don't share its same nav bar, but use the same footer. So the route should look like this

```
<Route YocalMain>
<Route SignUp>
<Footer>
```

```
in SignUp

<div className="signup-header">
  <div className="signup-content">
    <div className="signup-content-container">
      // 2 divs - signup form and picture- here <div className=""></div>   
    </div>
  </div>
</div>

```

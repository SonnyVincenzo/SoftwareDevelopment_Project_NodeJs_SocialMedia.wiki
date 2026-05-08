**# Overview**

The Signup page allows the user to create accounts on the Social Media App. The page is very straightforward and designed to be easy to use but also functional.

**# Features**

For the navigation, the page has a simple Home button to cancel the signup and just go back to the Home Page. It uses a <nav> (Navigation) attribute to reference the home page.

```suggestion
    <nav>
        <button class="standardButton">Home</button>
    </nav>
```

**# Logic**

The logic behind the inputs is setup with a POST method. This is important for security since we are dealing with passwords. This points directly to /auth/signup which is where our backend handles the data for the created account. 




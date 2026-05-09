# **Overview**

The Signup page allows the user to create accounts on the Social Media App. The page is very straightforward and designed to be easy to use but also functional.

<img width="800" height="500" alt="Skärmbild 2026-05-09 152914" src="https://github.com/user-attachments/assets/172601ab-d61f-437a-aba8-795b79384e78" />


# **Features**

For the navigation, the page has a simple Home button to cancel the signup and just go back to the Home Page. It uses a <nav> (Navigation) attribute to reference the home page.

```suggestion
    <nav>
        <button class="standardButton">Home</button>
    </nav>
```

# **Logic**

The logic behind the inputs is setup with a POST method. This is important for security since we are dealing with passwords. This points directly to /auth/signup which is where our backend handles the data for the created account. 

```suggestion
        <form method="post" action="/auth/signup">
```

Following this line of code there is four inputs the user has to enter. This is done by the "required" tag. There is also a backup handler in place called signupHandler that is gonna deal with the more technical details about the inputs. For example if you enter the same username as another user. 

```suggestion
            <div class="username">
                <label for="username">Username</label>
                <input type="text" id="username" name="username" required>
            </div>

            <div class="password">
                <label for="password">Password</label>
                <input type="text" id="password" name="password" required>
            </div>

            <div class="dob">
                <label for="dob">Enter your Date of Birth</label>
                <input type="date" id="dob" name="dob" required>
            </div>

            <div class="tos">
                <label for="tos">Do you agree to the terms of service?</label>
                <input type="checkbox" id="tos" name="tos" required>
            </div>
```

There is four different inputs available, Username, Password, Date of Birth and the Terms of Service checkbox. The Username and Password are both defined by the input type "text". While Date of birth uses "date" to make it easier to enter the wanted date. Finally the terms of service uses a "checkbox". 

As you also can see, they are all divided by the "<div>" element with their respective class aatributes to define each single one of them. 

Finally we have have a simple "Submit" button with the class standardButton. 

```suggestion
            <button class="standardButton">Signup</button>
```







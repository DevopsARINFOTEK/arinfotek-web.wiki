## Code Documentation: Account Login Page

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Login - AR INFOTEK</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;800;900&display=swap" rel="stylesheet"/>
  <script>
    tailwind.config = {
      theme: { extend: { colors: { primary: '#1e5aa8', accent: '#ff891c' } } }
    }
  </script>
  <style>
    body { font-family: 'Inter', sans-serif; }
    .hero-bg { background: linear-gradient(to bottom right, #1e5aa8, #103466, #0f172a); }
    .form-card { background: rgba(255,255,255,0.95); backdrop-filter: blur(16px); }
    input { outline: none; transition: border-color 0.2s, box-shadow 0.2s; }
    input:focus { border-color: #1e5aa8; box-shadow: 0 0 0 3px rgba(30,90,168,0.1); }
    input.valid { border-color: #16a34a !important; box-shadow: 0 0 0 3px rgba(22,163,74,0.1) !important; }
    input.invalid { border-color: #dc2626 !important; box-shadow: 0 0 0 3px rgba(220,38,38,0.1) !important; }
    .field-error { color: #dc2626; font-size: 0.78rem; margin-top: 5px; display: none; align-items: center; gap: 4px; }
    .field-error.show { display: flex; }
    .input-wrapper { position: relative; }
    .input-wrapper .tick { position: absolute; right: 14px; top: 50%; transform: translateY(-50%); color: #16a34a; font-size: 1rem; display: none; pointer-events: none; }
    .input-wrapper input.valid ~ .tick { display: block; }
    .spinner { border: 3px solid rgba(255,255,255,0.3); border-top: 3px solid white; border-radius: 50%; width: 20px; height: 20px; animation: spin 0.8s linear infinite; display: inline-block; vertical-align: middle; }
    @keyframes spin { to { transform: rotate(360deg); } }
    @media (max-width: 640px) {
      input { font-size: 0.95rem !important; }
      .form-card { padding: 1.25rem !important; border-radius: 1.25rem !important; }
      label { font-size: 0.8rem !important; }
    }
  </style>
</head>

<body class="hero-bg min-h-screen flex flex-col">

  <header class="bg-white shadow-sm border-b border-slate-200">
    <div class="hidden md:flex items-center relative w-full max-w-screen-2xl mx-auto px-8 py-6">
      <img src="arinfotek_logo.png" alt="AR INFOTEK" class="h-14 w-auto flex-shrink-0 z-10">
      <h1 class="absolute left-1/2 -translate-x-1/2 text-[2.15rem] lg:text-[2.75rem] font-black tracking-[0.03em] text-primary whitespace-nowrap">
        Account Login
      </h1>
    </div>
    <div class="flex md:hidden items-center gap-3 px-4 py-3">
      <img src="arinfotek_logo.png" alt="AR INFOTEK" class="h-8 w-auto flex-shrink-0">
      <span class="text-lg font-bold text-primary leading-tight">Account Login</span>
    </div>
  </header>

  <div class="flex-grow flex items-center justify-center px-3 sm:px-6 py-6 sm:py-12">
    <div class="w-full max-w-md form-card rounded-2xl sm:rounded-3xl p-5 sm:p-10 shadow-2xl border border-white/20" id="formWrapper">

      <form id="loginForm" class="space-y-5 sm:space-y-7" onsubmit="handleLogin(event)">

        <div class="text-center mb-2 sm:mb-4">
          <h2 class="text-2xl font-bold text-slate-800">Welcome Back</h2>
          <p class="text-slate-500 text-sm mt-1">Please enter your credentials to login.</p>
        </div>

        <div>
          <label class="block text-sm font-semibold text-slate-700 mb-1.5">Username <span class="text-red-500">*</span></label>
          <div class="input-wrapper">
            <input type="text" id="username" required
              placeholder="Enter your username"
              class="w-full px-4 sm:px-6 py-3 sm:py-4 pr-10 rounded-xl sm:rounded-2xl border border-slate-300 text-base sm:text-lg">
            <span class="tick">✓</span>
          </div>
          <p class="field-error" id="usernameErr">⚠ Please enter a valid username</p>
        </div>

        <div>
          <label class="block text-sm font-semibold text-slate-700 mb-1.5">Password <span class="text-red-500">*</span></label>
          <div class="input-wrapper">
            <input type="password" id="password" required
              placeholder="Enter your password"
              class="w-full px-4 sm:px-6 py-3 sm:py-4 pr-10 rounded-xl sm:rounded-2xl border border-slate-300 text-base sm:text-lg">
            <span class="tick">✓</span>
          </div>
          <p class="field-error" id="passwordErr">⚠ Password must be at least 6 characters</p>
        </div>

        <button type="submit" id="submitBtn"
          class="w-full py-4 sm:py-5 bg-gradient-to-r from-accent to-orange-600 text-white font-bold text-base sm:text-lg rounded-xl sm:rounded-2xl hover:shadow-xl hover:-translate-y-0.5 transition-all duration-300 mt-2">
          Login
        </button>

      </form>
    </div>
  </div>

  <script>
    function setValid(id) {
      var el = document.getElementById(id);
      el.classList.remove('invalid'); el.classList.add('valid');
      hideErr(id + 'Err');
    }
    function setInvalid(id) {
      var el = document.getElementById(id);
      el.classList.remove('valid'); el.classList.add('invalid');
      showErr(id + 'Err');
    }
    function clearState(id) {
      var el = document.getElementById(id);
      el.classList.remove('valid', 'invalid');
      hideErr(id + 'Err');
    }
    function showErr(id) { var e = document.getElementById(id); if (e) e.classList.add('show'); }
    function hideErr(id) { var e = document.getElementById(id); if (e) e.classList.remove('show'); }

    // Validation Events
    document.getElementById('username').addEventListener('input', function() {
      if (this.value.trim().length >= 3) setValid('username');
      else if (this.value.length > 0) setInvalid('username');
      else clearState('username');
    });

    document.getElementById('password').addEventListener('input', function() {
      if (this.value.length >= 6) setValid('password');
      else if (this.value.length > 0) setInvalid('password');
      else clearState('password');
    });

    // Handle Form Submit
    function handleLogin(e) {
      e.preventDefault();
      var valid = true;

      var userVal = document.getElementById('username').value.trim();
      var passVal = document.getElementById('password').value;

      if (userVal.length < 3) { setInvalid('username'); valid = false; }
      if (passVal.length < 6) { setInvalid('password'); valid = false; }

      if (!valid) return;

      var btn = document.getElementById('submitBtn');
      btn.innerHTML = '<span class="spinner"></span>  Logging in...';
      btn.disabled = true;

      // Simulate a network request delay
      setTimeout(function() {
        document.getElementById('formWrapper').innerHTML =
          '<div class="text-center py-8 sm:py-10 px-4 sm:px-6">' +
            '<div class="text-6xl sm:text-7xl mb-5">✅</div>' +
            '<h2 class="text-2xl sm:text-3xl font-bold text-green-600 mb-3">Login Successful!</h2>' +
            '<p class="text-slate-600 text-base sm:text-lg mb-8">Redirecting to your dashboard...</p>' +
          '</div>';
      }, 1500);
    }
  </script>

</body>
</html>
```

### 1. Document Setup and Metadata
This section establishes the HTML structure and loads external resources.

*   `<!DOCTYPE html>`: Declares the document type as HTML5[cite: 1].
*   `<html lang="en">`: Sets the primary language of the document to English[cite: 1].
*   `<meta charset="UTF-8" />`: Sets the character encoding to UTF-8 to support all standard characters[cite: 1].
*   `<meta name="viewport" content="width=device-width, initial-scale=1.0"/>`: Forces the page width to match the device screen for mobile responsiveness[cite: 1].
*   `<title>Login - AR INFOTEK</title>`: Defines the text shown in your browser tab.
*   `<script src="https://cdn.tailwindcss.com"></script>`: Loads the Tailwind CSS framework directly from a CDN[cite: 1].
*   `<link href="..." rel="stylesheet"/>`: Loads the "Inter" font family from Google Fonts with specific font weights[cite: 1].

### 2. Tailwind Configuration and Custom CSS
This section defines the visual design system.

**Tailwind Config**
*   `tailwind.config = { theme: { extend: { colors: { primary: '#1e5aa8', accent: '#ff891c' } } } }`: Customizes Tailwind's default theme[cite: 1]. It adds specific brand colors: a primary blue (`#1e5aa8`) and an accent orange (`#ff891c`)[cite: 1].

**Custom CSS Variables**
*   `body { font-family: 'Inter', sans-serif; }`: Applies the imported Inter font to the entire document[cite: 1].
*   `.hero-bg`: Creates a diagonal color gradient background transitioning through dark blues[cite: 1].
*   `.form-card`: Applies a glassmorphism effect to the form container using semi-transparent white and a background blur[cite: 1].
*   `input`: Removes the default focus outline[cite: 1]. It adds smooth transitions for input state changes[cite: 1].
*   `input.valid` / `input.invalid`: Sets the border and glow color to green when input validation passes[cite: 1]. It sets the color to red when validation fails[cite: 1].
*   `.field-error`: Hides error messages by default[cite: 1].
*   `.field-error.show`: Reveals error messages[cite: 1].
*   `.input-wrapper .tick`: Positions a green checkmark icon inside the input field[cite: 1]. The CSS displays it only when the input has the `.valid` class[cite: 1].
*   `.spinner` and `@keyframes spin`: Creates a circular CSS loading animation used on the submit button[cite: 1].
*   `@media (max-width: 640px)`: Reduces text size and padding for form elements on mobile screens[cite: 1].

### 3. Page Layout
This section defines the visible container elements.

*   `<body class="hero-bg min-h-screen flex flex-col">`: Starts the visible page content. It applies the gradient background and sets it to fill the full height of the viewport.
*   `<header class="...">`: Creates a white top navigation bar with a subtle shadow and bottom border[cite: 1].
*   `<div class="hidden md:flex ...">`: Defines the desktop layout for the header[cite: 1]. It hides this section on smaller screens[cite: 1].
*   `<img src="..." alt="AR INFOTEK">`: Displays the company logo[cite: 1].
*   `<h1 class="...">Account Login</h1>`: Displays the page title centered in the desktop header.
*   `<div class="flex md:hidden ...">`: Defines the mobile layout for the header[cite: 1]. It displays the logo and title side by side[cite: 1].
*   `<div class="flex-grow flex items-center justify-center ...">`: Creates a container that pushes the footer down. It centers the login card vertically and horizontally.
*   `<div class="w-full max-w-md form-card ..." id="formWrapper">`: Sets the maximum width of the form container and applies the custom `.form-card` styling[cite: 1].

### 4. Form Inputs
This section builds the interactive elements you use to log in.

*   `<form id="loginForm" class="..." onsubmit="handleLogin(event)">`: Starts the form, adds vertical spacing between fields, and intercepts the submit action to run the custom `handleLogin` JavaScript function.
*   `<div class="input-wrapper">`: Wraps the input and its corresponding success checkmark to position them together[cite: 1].
*   `<input type="text" id="username" required ...>`: Defines the text field for your username. It marks the field as mandatory.
*   `<span class="tick">✓</span>`: Contains the success checkmark icon[cite: 1]. CSS hides it by default[cite: 1].
*   `<p class="field-error" id="usernameErr">...`: Contains the error message for the username field.
*   `<input type="password" id="password" required ...>`: Defines the masked text field for your password. It marks the field as mandatory.
*   `<button type="submit" id="submitBtn" class="...">Login</button>`: Defines the submit button with a gradient background.

### 5. JavaScript Logic
This section controls user interaction, form validation, and submission state.

**Validation Helpers**
*   `setValid(id)`: Removes the `invalid` class, adds the `valid` class, and hides error messages for a specific element ID[cite: 1].
*   `setInvalid(id)`: Removes the `valid` class, adds the `invalid` class, and shows error messages for a specific element ID[cite: 1].
*   `clearState(id)`: Removes both validation classes and hides error messages when an input is cleared[cite: 1].
*   `showErr(id)` and `hideErr(id)`: Toggles the `show` class on error message elements[cite: 1].

**Event Listeners**
*   `username.addEventListener('input', ...)`: Listens for typing in the username field. If your text has 3 or more characters, it calls `setValid`. If shorter but not empty, it calls `setInvalid`. If empty, it calls `clearState`.
*   `password.addEventListener('input', ...)`: Listens for typing in the password field. Requires a minimum length of 6 characters to call `setValid`.

**Submission Handling (`handleLogin`)**
*   `e.preventDefault()`: Stops the browser from reloading the page immediately.
*   `var valid = true;`: Initializes a variable to track if the entire form meets all requirements[cite: 1].
*   `if (userVal.length < 3)`: Checks your username length upon submission. If invalid, it marks the field red and sets `valid` to false.
*   `if (passVal.length < 6)`: Checks your password length upon submission. If invalid, it marks the field red and sets `valid` to false.
*   `if (!valid) return;`: Stops the submission process if any validation check failed[cite: 1].
*   `btn.innerHTML = ...`: Changes the button text, adds the spinning CSS animation, and disables the button to prevent duplicate clicks[cite: 1].
*   `setTimeout(..., 1500)`: Simulates a network delay of 1.5 seconds. After the delay, it replaces the form's HTML content inside `formWrapper` with a success message.
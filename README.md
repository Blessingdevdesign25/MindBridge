# Mini Component Library

A modern, pure CSS component library designed for reusability and ease of use.

## Features
-   **Pure CSS**: No JavaScript dependencies required for styling or core functionality.
-   **Modern Design**: Uses Inter font, refined color palette, and subtle interactions.
-   **Responsive**: Components adapt to different screen sizes.
-   **Variables**: Easily customizable via CSS variables.

## Usage

1.  Include the `style.css` file in your project.
2.  Add the Google Fonts link for 'Inter' (optional but recommended).
3.  Use the BEM-style classes as demonstrated below.

## Components

### Buttons
```html
<button class="btn btn--primary">Primary</button>
<button class="btn btn--secondary">Secondary</button>
```

### Inputs
```html
<input class="input" placeholder="Type here...">
<input class="input input--error" placeholder="Error state...">
```

### Cards
```html
<div class="card">
  <div class="card__content">...</div>
</div>
```

### Badges
```html
<span class="badge badge--success">Success</span>
```

### Alerts
```html
<div class="alert alert--info">
  <div class="alert__title">Info</div>
</div>
```

### Navbar
```html
<nav class="navbar">
  <div class="navbar__logo">Logo</div>
  <ul class="navbar__links">...</ul>
</nav>
```

### Modal (Pure CSS)
The modal works using the `:target` CSS pseudo-class.
1.  Create a link with `href="#modal-id"`.
2.  Create a modal container with `id="modal-id"`.
3.  Add a close link inside with `href="#"`.

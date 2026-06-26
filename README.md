# Web Development Mini Projects

A collection of static frontend web projects built using HTML, CSS, and JavaScript.

## 📝 Description
This repository contains interactive web projects that demonstrate DOM manipulation, styling, and basic frontend logic. These projects do not require a backend server and run entirely within the user's browser.

### Projects Included:
1. **To-Do List (`todolist.html`)**: A simple, interactive task tracker that allows users to type tasks, add them to a list, and cross them off when completed.
2. **Digital Clock (`digitalclock.html`)**: A web-based clock that displays the current time and updates itself every second dynamically.
3. **General Web Project (`project.html`)**: A demonstration of basic HTML/CSS structuring and layout.

## 🛠️ Tools & Technologies Used
* **HTML5**: Used for structuring the layout and elements of the pages.
* **CSS3**: Used for styling, colors, layout (Flexbox/Grid), and animations.
* **JavaScript (Vanilla)**: Used for adding interactivity, handling button clicks, and updating the screen in real-time.

## ⚙️ How it Works
* **Digital Clock:** Uses the JavaScript `setInterval()` function to fetch the system's `new Date()` every 1000 milliseconds (1 second). It then updates the text inside the HTML clock element to match the current time.
* **To-Do List:** Uses JavaScript Event Listeners to wait for the user to click "Add". When clicked, it creates a new `<li>` (list item) element in the DOM and appends it to the list. 

## 🚀 How to Run the Projects
Because these are static frontend files, **there is no installation or server required!**

1. Navigate to this folder on your computer.
2. Double-click on any `.html` file (e.g., `todolist.html`).
3. It will automatically open and run in your default web browser (Chrome, Edge, Firefox, etc.).

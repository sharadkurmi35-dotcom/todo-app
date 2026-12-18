# TaskFlow — Interactive To-Do & Sprint Task Manager

A modern, responsive, zero-dependency **To-Do Web Application** built with semantic **HTML5**, **CSS3** (Grid, Flexbox & custom properties), and **ES6+ JavaScript** with persistent browser `localStorage`.

**Live Website:** [https://sharadkurmi35-dotcom.github.io/todo-app/](https://sharadkurmi35-dotcom.github.io/todo-app/)

![TaskFlow UI Preview](preview.png)

## Features
- **Real-Time KPI Dashboard:** Displays Total Tasks, Completed, Pending, and live Completion Rate percentage with a smooth animated progress bar.
- **Structured Task Composer:** Add tasks with functional categories (`Frontend`, `Backend`, `Testing`, `Docs`), priority tags (`High`, `Medium`, `Low`), and target due dates.
- **Filtering & Live Search:** Switch seamlessly between `All Tasks`, `Active`, and `Completed`, bulk-clear finished tasks, or search in real time.
- **Persistent LocalStorage:** Saves and restores tasks across browser refreshes cleanly (`techone_taskflow_v1`) with HTML escaping (`esc()`) against XSS.
- **Responsive Design:** Adapts cleanly across desktop and mobile viewports.

## Run Locally
Open `index.html` directly in any web browser, or serve locally with Python:

```bash
python -m http.server 8000
```

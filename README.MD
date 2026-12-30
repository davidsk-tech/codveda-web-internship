# Codveda Web Development Internship Projects

A collection of practical web development tasks completed by **David Samba Kambinda** during the Codveda Technologies internship.

[Portfolio (alternate host)](https://david-kambinda-portfolio.david-durkio-6420.chatgpt.site) · [GitHub Pages](https://davidsk-tech.github.io/codveda-web-internship/) · [Live To-Do app](https://davidsk-tech.github.io/codveda-web-internship/todo/) · [GitHub profile](https://github.com/davidsk-tech)

## Project 1 — Personal portfolio

A responsive, multi-page website for showcasing projects, technical skills and experience.

**Highlights**
- Home, About and Contact pages with shared navigation and styling.
- Responsive layout using HTML and CSS.
- The original project includes client-side form validation; the published portfolio uses a direct LinkedIn contact link rather than a nonfunctional messaging form.
- Direct links to the project source and task manager.

## Project 2 — To-Do List application

A browser-based task manager built with vanilla JavaScript.

**Highlights**
- Add, complete and delete tasks.
- Filter all, active and completed tasks; clear completed items.
- Automatically persist tasks in browser localStorage.
- Validate blank input, render user-entered text using textContent, and handle malformed stored JSON.

## Additional featured projects

The current portfolio also showcases [FixTrack](https://fixtrack-api-5091.onrender.com) (a team repair and inventory web application; [team source](https://github.com/chahilapaulus1111-blip/FIXTRACK_PUBLIC_URL-)), a local copy of the NovaWatch design demonstration, and the DecodeLabs Python practice projects.

## Run locally

No package manager or build tooling is required. Clone the repository and serve the published folder:

```bash
git clone https://github.com/davidsk-tech/codveda-web-internship.git
cd codveda-web-internship
python -m http.server 8000 --directory docs
```

Open `http://localhost:8000/` for the portfolio or `http://localhost:8000/todo/` for the task manager. Python 3 is only needed for the optional local server.

## Repository structure

```text
david-portfolio/          Original portfolio project
david-todo-app-level2/    Original JavaScript task manager
docs/                    GitHub Pages deployment
  todo/                  Published task manager
  novawatch/             Published front-end demo
  fixtrack.html          FixTrack team project case study
```

## Try it

For the task manager, add a sample task, mark it completed, select the Active and Done filters, then reload. The task should remain saved in the same browser. The application stores tasks locally, not in a remote database.

## Technologies

HTML5 · CSS3 · JavaScript · DOM · localStorage · Git · GitHub Pages

## Next steps

Further accessibility improvements and automated browser tests.

**Author:** [David Samba Kambinda](https://github.com/davidsk-tech)

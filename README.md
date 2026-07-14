# Artstation

An online art education platform built as a multi-page web application. Artstation provides structured course content across disciplines such as sketching, dance, and music, with separate access flows for students and instructors.

## Overview

Artstation is a full-stack web application consisting of a static HTML/CSS front end and a lightweight Node.js/Express back end. The platform is designed to deliver course-based educational content, manage user registration, and provide distinct portals for students and teachers.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Available Scripts](#available-scripts)
- [Authentication](#authentication)
- [Known Limitations](#known-limitations)
- [Roadmap](#roadmap)
- [License](#license)
- [Author](#author)

## Features

- **Course Catalog** — Browse all available courses via a dedicated listing page
- **Structured Lessons** — Each course is broken into multiple sequential lesson pages
- **Category Pages** — Dedicated pages for Sketch, Dance, and Music disciplines
- **Student Portal** — Account registration and login
- **Instructor Portal** — Separate login and dashboard for teachers
- **Informational Pages** — Home, About, Blog, and Contact pages

## Tech Stack

| Layer            | Technology                          |
|-------------------|--------------------------------------|
| Front End          | HTML5, CSS3 (Sass source included)  |
| Client-Side Logic  | Vanilla JavaScript                  |
| Server             | Node.js, Express.js                 |
| Dev Tooling        | Nodemon                             |
| Data Storage       | Flat-file storage (`users.txt`)     |

## Project Structure

```
artstation/
├── index.js                  # Express application entry point
├── package.json               # Project metadata and dependencies
├── users.txt                  # Registered user credentials
│
├── css/
│   ├── style.css              # Compiled stylesheet
│   └── style.scss             # Sass source
│
├── js/
│   ├── auth.js                # Session/route guard
│   ├── loginout.js            # Login and logout handlers
│   └── script.js              # General front-end behavior
│
├── images/                    # Static image assets
│
├── home.html
├── about.html
├── contact.html
├── blog.html
├── all-course.html
├── login.html
├── new_user.html
├── teacherlogin.html
├── teachers.html
├── conclusion.html
├── sketch.html
├── dance.html
├── music.html
│
├── course-1.html              # Course 1 overview
├── course-1-1.html … course-1-4.html   # Course 1 lessons
├── course-2.html              # Course 2 overview
├── course-2-1.html … course-2-4.html   # Course 2 lessons
├── course-3.html              # Course 3 overview
└── course-3.1.html … course-3.4.html   # Course 3 lessons
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 16 or later (includes npm)

### Installation

```bash
git clone <repository-url>
cd artstation
npm install
```

### Running the Application

```bash
npm start
```

The server starts on `http://localhost:3200` by default. The port can be overridden with the `PORT` environment variable:

```bash
PORT=4000 npm start
```

## Available Scripts

| Command       | Description                                  |
|----------------|-----------------------------------------------|
| `npm start`    | Starts the server with Nodemon (auto-reload)  |
| `npm test`     | Placeholder — no test suite configured yet    |

## Authentication

- **Registration** — `POST /signup` accepts an email and password, checks for an existing match, and appends the new credentials to `users.txt`.
- **Login** — Handled client-side: `js/loginout.js` retrieves `users.txt` in the browser, validates the submitted credentials, and stores a `login` flag in `localStorage` on success.
- **Session Guard** — `js/auth.js` checks for the `login` flag on protected pages and redirects unauthenticated users to `login.html`.

## Known Limitations

This project is a prototype and has a few limitations that should be addressed before any production use:

- **Plaintext credential storage** — Passwords are stored and compared as plain text in `users.txt`.
- **Client-side credential validation** — Login checks occur in the browser rather than on the server, which is not secure for a real deployment.
- **No session management** — Authentication state relies solely on `localStorage`, with no server-side sessions or tokens.

## Roadmap

- [ ] Move authentication logic fully server-side
- [ ] Hash and salt stored passwords
- [ ] Replace flat-file storage with a proper database
- [ ] Add server-side session or token-based auth
- [ ] Add automated test coverage

## License

Distributed under the ISC License. See `package.json` for details.

## Author

**Roshan Yadav**

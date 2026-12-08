# MSRUAS Academic Resource Portal – Express & EJS

A student-focused web portal for **M.S. Ramaiah University of Applied Sciences (MSRUAS)** that organises study material by branch, semester, and subject. Built with **Node.js, Express, and EJS**, it links students to curated Google Drive note folders, lets them upload their own notes, points them to free online courses for each discipline, and includes a simple to-do list.

## Features

- **Branch → Semester → Subject navigation** – browse notes for 12 programmes/cycles: Physics Cycle, Chemistry Cycle, Aerospace, AIML, Automotive, Computer Science, Electrical, Electronics, Information Science, Mathematics & Computing, Mechanical, and Robotics (3rd–8th semester for each branch). Selecting a subject redirects to its Google Drive notes folder.
- **Search** – search across branch, semester, and subject names from the semester page (`/search?query=...`).
- **Notes upload** – upload PDF, DOC/DOCX, or PPT/PPTX files (validated by extension and MIME type via Multer). Files are stored under `uploads/<semester>/<branch>/<subject>/` and served back with a direct link.
- **Free courses directory** – curated links to free learning platforms (Coursera, edX, MIT OCW, Udemy, Infosys Springboard, Cisco, Google, Microsoft, and more), grouped by discipline: Computer Science, Programming, Aerospace, Automobile, Electrical, Electronics, Mechanical, and Robotics.
- **To-do list** – add, edit, complete, and delete tasks, persisted in the browser's `localStorage`.
- **Responsive UI** – shared header/footer partials, mobile menu toggle, and Swiper.js sliders on the home page.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Backend | Node.js, Express 4 |
| Templating | EJS (with partials) |
| File uploads | Multer |
| Frontend | HTML, CSS, vanilla JavaScript |
| UI libraries | Swiper.js, Font Awesome (CDN) |

## Project Structure

```
msruas_notes_portal/
├── app.js                  # Express server, routes, subject/notes data, upload handling
├── package.json
├── views/
│   ├── partials/           # header.ejs, footer.ejs
│   ├── main.ejs            # Home page
│   ├── semester.ejs        # Branch selection + search form
│   ├── index.ejs           # Semester selection for a branch
│   ├── subjects.ejs        # Subject list for a semester
│   ├── search_results.ejs  # Search results
│   ├── upload.ejs          # Notes upload form
│   ├── todo.ejs            # To-do list
│   ├── courses.ejs         # Free courses landing page
│   └── comp.ejs, code.ejs, aero.ejs, auto.ejs, electrical.ejs,
│       electronics.ejs, mechanical.ejs, robotics.ejs   # Course pages per discipline
└── public/
    ├── css/styles.css
    ├── js/script.js        # Menu toggle, sliders, upload form dropdowns, to-do logic
    └── images/             # Logos, banners, and icons
```

## Routes

| Method | Path | Description |
| --- | --- | --- |
| GET | `/` | Home page |
| GET | `/semester` | List of branches with search |
| GET | `/branch/:branch` | Semesters for a branch |
| GET | `/semester/:branch/:sem` | Subjects for a semester |
| GET | `/subject/:branch/:sem/:subject` | Redirects to the subject's notes folder |
| GET | `/search?query=` | Search branches, semesters, and subjects |
| GET / POST | `/upload` | Upload form / handle note upload (`note` field) |
| GET | `/todo` | To-do list |
| GET | `/courses` | Free courses overview |
| GET | `/comp`, `/code`, `/aero`, `/auto`, `/electrical`, `/electronics`, `/mechanical`, `/robotics` | Discipline-specific course pages |

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or later recommended) and npm

### Installation

```bash
git clone https://github.com/keerthibm007/msruas_notes_portal.git
cd msruas_notes_portal
npm install
```

### Run

```bash
npm start
```

The server listens on port `3000` by default (override with the `PORT` environment variable). Open <http://localhost:3000>.

No database or API keys are required — subject data is defined in `app.js`, and uploaded files are written to the local `uploads/` folder (git-ignored).

## Updating Notes Links

Notes are mapped in the `data` object in `app.js` as `branch → semester → subject → Google Drive URL`. Subjects with an empty link appear in listings but return "Subject notes not found" until a URL is added.

## Future Improvements

- Move subject data from `app.js` into a database or JSON file, and remove currently unused dependencies (`mongoose`, `mysql2`, `passport`, `express-session`, `bcryptjs`).
- Add user authentication and moderation for uploaded notes.
- List uploaded notes alongside the Drive links on each subject page.
- Fill in the remaining empty subject links.

# Eldeeb Client (Construction Management Dashboard)

> [!NOTE]
> This is an older personal project, shared publicly as-is and free for anyone to use or learn from. It is no longer updated or maintained, and it does not reflect my current skills or the standard of my professional work, so please do not use it to evaluate me.

The web front-end of a construction company management system. It is a set of static Arabic (RTL) HTML pages with jQuery scripts that call the REST API of the companion `eldeeb-system` back-end.

## Tech stack
- HTML, CSS (SCSS sources), JavaScript with jQuery
- Bootstrap 4 based admin template
- SweetAlert2, Perfect Scrollbar, a calendar plugin, jsPDF AutoTable / pdfmake for table export, PDFObject

## Features
- Login with a token stored in cookies, and role-based pages
- Projects: list, add and delete projects; per-project pages for manager, employees, drawings, extracts, photos, other files, problems, progress and daily workers count
- Employees: list, details, roles, and attendance per project with a calendar view
- Contractors and suppliers lists
- Notifications (sent and received) and a to-do list
- Reports, including an attendance report
- Personal profile page with the user's project attendance

## Getting started
There is no build step. Serve the folder with any static web server and open `/ar/`. The API address is set in `dist/js/const.js` and must point to a running `eldeeb-system` instance.

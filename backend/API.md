# APIs of this project

Base address: https://zealous-scorpion-137.convex.site

- `GET /api/office-run-1-837575/options` list (public)
- `POST /api/office-run-1-837575/bookings` send, fields: name*, phone*, option*, date*, time*, email
- `POST /apimanage/office-run-1-837575` admin: list, add, edit, delete, status (needs the admin password)

The database and the code that serves these APIs are the office's API engine (Convex).

# Hostel Maintenance Ticketing System (HostelCare)

A web app for reporting and tracking repairs in a hostel. A resident reports a fault, an administrator assigns a technician, the technician fixes it, and the resident confirms the repair.

This was a group project. It is built by our group, not by one person.

## What it does

- Three workspaces: resident, technician and administrator.
- Residents report an issue with up to three photos, follow its timeline, and confirm a finished repair with an optional 1 to 5 rating. They can reject a repair with a reason, which reopens the ticket.
- Administrators assign technicians with a target date, search and filter tickets, export CSV, add technicians, edit roles, deactivate accounts and reset passwords.
- Technicians see their assigned jobs, start or hold work, add work logs and photos, and mark a job resolved.
- Notifications and a timeline entry for each workflow action.
- Reports: tickets by status, category, severity and block, weekly tickets, resolution time and technician ratings.
- Light and dark themes, phone and desktop layouts, and offline use after the first load through a service worker.

Ticket lifecycle: reported, assigned, in progress (or on hold), resolved, then closed or reopened. The allowed changes for each role are enforced in `js/api.js`.

## Tech stack

<table>
  <tr>
    <td align="center"><img src="docs/icons/javascript.svg" width="36" height="36" alt=""><br>JavaScript</td>
    <td align="center"><img src="docs/icons/html5.svg" width="36" height="36" alt=""><br>HTML</td>
    <td align="center"><img src="docs/icons/css.svg" width="36" height="36" alt=""><br>CSS</td>
  </tr>
</table>

- Plain JavaScript (ES modules), HTML and CSS. No framework, no build step and no package install.
- Chart.js for the report charts (bundled in `vendor/`, MIT licence file included).
- Browser localStorage for tickets and accounts, IndexedDB for photos.
- Passwords stored as salted PBKDF2 hashes.

## How to run it

From the project folder:

```sh
python3 -m http.server 8080 --bind 127.0.0.1
```

Open http://localhost:8080. Use localhost or HTTPS, because opening `index.html` from a `file://` address does not work.

The app starts with sample accounts (one administrator, residents and technicians) and 15 sample tickets. The sample emails and password hashes are in `js/accounts.js`. The passwords are not written in this README. Other residents can use **Create a resident account** on the login page.

## Folder layout

```text
js/accounts.js     Sample accounts with salted password hashes
js/localData.js    Saving data, account upgrades and change notifications
js/auth.js         Login, registration, passwords, technician creation
js/api.js          Ticket workflow, users, reports, photo storage
js/pages/          Resident, technician, administrator and account screens
js/components/     Shared forms, modals, timeline and photo controls
vendor/            Chart.js
tests/             Checks for modules, assets, accounts and the ticket lifecycle
archive/supabase/  Original backend version, not used by the app
```

## Tests

You need Node 20 or newer. The app itself does not need Node.

```sh
node --experimental-vm-modules tests/check.cjs
node --experimental-vm-modules tests/local.cjs
```

I ran both for this README. `check.cjs` linked 42 modules and verified the service worker, 54 cached assets and the manifest. `local.cjs` passed 50 checks covering login, the ticket lifecycle, roles and saved data.

## Known limits

- Everything is saved in the browser. There is no shared server, so different browsers or devices do not share tickets or accounts, and clearing site storage restores the sample data.
- Because there is no server, the login is not real security. Someone with developer tools can read or change the stored data.
- Passwords need only six characters.
- There is no email recovery. An administrator sets a new password from the People page.

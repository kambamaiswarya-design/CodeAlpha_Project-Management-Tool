# Project Board

A simple project management website in the style of Trello. You organize work into projects, and each task is a card that moves across the columns **To do**, **In progress** and **Done**.

This is a working first version (a prototype). It runs in the browser with no installation.

## Features

* **Sign up and log in** with name, email and password
* **Private projects for each account**
* **Kanban board** with three columns
* **Tasks with details:** title, notes, owner, due date, priority and status
* **Move tasks** by dragging, or with the arrow buttons (works on phones too)
* **Overdue warnings** for tasks past their due date
* **Progress bar** showing how many tasks are done
* **Search** across task titles, notes and owners
* Light and dark mode, following your device setting

## How to run it

1. Download `index.html`.
2. Double-click the file. It opens in your web browser.
3. Choose **Sign up**, create an account, and start adding tasks.

To edit the code, open the file in a text editor such as VS Code or Notepad.

## Files

|File|What it is|
|-|-|
|`index.html`|The app, with login and sign-up. Open this one.|
|`README.md`|This file.|

Each file is self-contained. The page layout, styling and logic are all in one HTML file.

## How your data is saved

Everything is saved in your own browser (using `localStorage`). This means:

* Your tasks stay after you close the page.
* Data on one device or browser is not visible on another.
* Clearing your browser data deletes your accounts and tasks.

## Important limitations

**The login is a demo, not a secure system.** Accounts live in the browser on one computer, not on a server. Passwords are scrambled (hashed) before saving, but this is not enough to protect real customer data.

Because of this, the app currently has **no**:

* Accounts that work across devices
* Sharing a board with teammates
* Password reset or email verification

## Next steps

To make it a real, multi-user product, the project needs a **backend**: an online service that stores users and data safely. Free options to start with are Supabase and Firebase. The screens can stay almost the same, and only the code behind the login button and the saving of tasks changes.

Suggested order of work:

1. Move accounts and tasks to a backend (real login, data on any device)
2. Add team sharing and invitations
3. Add a **List view** with owners and due dates in one table
4. Add a **Timeline view** for planning dates
5. Put the site online on a free host such as Netlify or GitHub Pages

## Built with

Plain HTML, CSS and JavaScript. No frameworks and nothing to install.


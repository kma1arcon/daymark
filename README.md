# Daymark
Daymark by TekPreneur is a small, offline-first project and task tracker. It has no backend, account, external font, or third-party service. Project and task data is stored in the browser's local storage on the device where you use it.

# Run it
1. Open a terminal in this outputs folder.
2. Start a local web server with python3 -m http.server 8000.
3. Open http://localhost:8000 in a current browser.
The app also works when you open index.html directly. Use the local server for offline app caching and the most reliable clipboard access. After the first visit through the local server, the app shell can load offline; data remains local in either mode.

# Use it
- Create a project, then add tasks to it. Each task can have a status, priority, due date, notes, progress percentage, and an editable impact statement for performance review. Daymark drafts impacts locally for new and existing tasks; use Generate draft to refresh one after changing task details.
- Use Overview and All tasks to search and filter. Select a project in the sidebar to see its tasks.
- Open Weekly report, choose the Friday date, and copy the email draft addressed to Ms. Thess. Add your name before sending.
- Use Export backup to download a JSON copy of the workspace, and Import backup to restore one. Restoring replaces the current workspace in that browser. Browser data is not synced across devices; keep the backup somewhere safe if you need to move or restore it.

# Report assumptions
- A selected Friday covers Monday through Friday. “Coming up next week” includes incomplete tasks due in the following seven calendar days.
- Completed items are tasks with a saved completion date in that Monday-to-Friday window. A task can retain its last completion date if later reopened.
- The email is addressed to Ms. Thess and signed KM Alarcon, Analyst. No email address was provided, so the app prepares text only and does not send email.
- Impact drafts use task title, project, status, and progress as context. They avoid inventing measured outcomes; edit them with your contribution, actual result, and supporting evidence before using them in a performance review. The exact PAR 5 fields or criteria were not supplied.

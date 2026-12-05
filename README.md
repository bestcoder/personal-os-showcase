# Personal OS and Mission Control

This is a public description of two private projects I direct: Personal OS (bestcoder/personal-os), a notes and knowledge app for Mac, and Mission Control (bestcoder/bot-office), the dashboard for the AI team that builds it. I'm sharing it for [Grok for Builders](https://grok.com/builders). The source stays private. This page is only a description, plus screenshots from test fixtures and simulated demos.

## About me

I'm Danny Joe, a developer with more than 20 years of experience. I now work AI-first: I set the direction and review the product, and I no longer write the code myself. My GitHub username is bestcoder.

## Personal OS

Personal OS is a local-first Mac app. Notes live in a database on the Mac. You can create and edit notes, search and filter them, group them by area, author or source, and recover them from Recently Deleted or from verified local backups.

Capture lets you paste a public web link and save it as a note. AI processing can be on or off. When it's on, you can choose Claude Code, Grok Build or Cursor agent as the processor. Notion is optional and read-only: it can be an archive or a source for an import you save locally, and the app does not write back to Notion.

Each local note can have a chat thread. The assistant for chat is chosen in Settings, separately from Capture.

The app also includes:

- Appearance settings, including themes and text size
- Logs, a read-only diagnostics page for this Mac, with health cards, filters and local times
- Run History, which shows Mission Control's history of finished runs
- An About window with the version, a release count and the release notes
- Web Notes and Web Logs, served from a background service on the Mac

The current version is 0.9.270. The changelog records 224 releases from 0.9.46 through 0.9.270. Version 0.9.75 is not in that list.

## Mission Control

Mission Control is the live dashboard for the bot fleet that builds Personal OS. The Office view is a 3D virtual office, and each agent's avatar shows what they're doing. Other views cover activity, finished run history and logs, including Personal OS Logs and Notes inside the dashboard. The current version is 39.0.143.

## How it's built

I direct an AI-first team and don't write the code. Grok Bot agents do most of the coordination and product work: Chief coordinates; Builder, Planner, Intake, Watcher and others take their roles; Mission Control is the dashboard. Coding, reviews, tests, release gates and installs are done by those agents together with Grok Build, Cursor and Claude Code on my Mac Studio.

For Personal OS, each feature pull request gets checks and an independent review at its exact head. Reviewed pull requests are stacked onto one batch branch, and a single official full test gate runs on that batch. After the gate passes, each pull request is merged as one commit at the reviewed head, and `main` is checked against the tested tree. New flows also get automated click-through tests that save screenshots. As of December 4, 2026, GitHub showed 621 merged pull requests in Personal OS and 145 in Mission Control.

## Screenshots

These shots come from the projects' test fixtures and simulated demo views, not from my live notes or a live office session. Some of the chrome has changed since they were taken. The Notes sidebar now also includes Logs and Run History, and the About window no longer has GitHub, License, Details or What's new controls.

### Personal OS Notes (desktop)

Sample notes in the desktop app, with search, filters and an assistant reply pill. The footer on the shot marks this as sample data.

![Personal OS Notes in the desktop app, showing sample notes](screenshots/personal-os-notes-desktop.png)

### Personal OS Notes reader (web)

A fixture note open in the web reader. The sample source link is example.com.

![Web Notes with a sample note open in the reader](screenshots/personal-os-notes-reader.png)

### Settings, Assistant

The Assistant section of Settings, with a sample assistant name and an empty "your name in chat" field.

![Settings showing the Assistant section with sample values](screenshots/personal-os-settings-assistant.png)

### Mission Control Office

The 3D office in a labeled simulation, with the team sidebar open.

![The Mission Control 3D office in a simulated demo](screenshots/mission-control-office.png)

### Mission Control Activity

The Activity log in the same simulated demo, listing bot events with filters.

![The Mission Control Activity log in a simulated demo](screenshots/mission-control-activity.png)

### Mission Control Runs

The office with the Runs panel open, still in a simulated demo.

![The Mission Control office with the Runs panel open, in a simulated demo](screenshots/mission-control-runs.png)

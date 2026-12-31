# Daily calendar

A simple month calendar for planning your day. Add tasks with a start and end time, tick them off, and share the list by file or text message. No account needed.

**About this project:** a personal side project I built for fun. It's free and isn't monetized.

**[Open the live app](https://jhyunpark05.github.io/dailycalendar/)**

![December calendar with a few tasks, and the selected day's task list below it](docs/calendar.png)

*Tasks shown are made up.*

## How to use it

1. Click a day.
2. Pick a start and end time, type the task and press **Add**.
3. Click the box to mark it done, or the pencil to edit it.
4. Under **Share your calendar**, export everything to a text file, or press **Text upcoming events** to open your messaging app with the list filled in.

**Run your own copy:** download `index.html` and open it in a browser. There is nothing to install.

## Privacy

- Tasks are saved in your own browser. The app has no server, account or analytics.
- The phone number you type is only used to open your messaging app. It isn't saved.
- The page loads two fonts from Google Fonts, so Google sees that request. It never sees your tasks.
- Clearing your browser data deletes your tasks. The text export is for reading and sharing, and can't be loaded back in.

## Product notes

**Problem:** A to-do list says what to do but not when. A full calendar app can be more than you need for one person's day.

**Who it's for:** Someone planning their own day who wants to start in seconds.

**Goals:** see the month at a glance, give each task a time, and share the plan without the other person needing the app.

**Not goals:** syncing, invites, reminders or repeating events.

### Key decisions

| Decision | Why | What it costs |
|---|---|---|
| Every new task needs a start and end time | Makes you decide when it will happen | Slower than jotting a quick note |
| Quarter-hour times from dropdowns | Quick to pick and hard to mistype | No 10:10 meetings |
| Past days can't get new tasks | Keeps it for planning, not record-keeping | You can't log something you forgot |
| Tasks stay in the browser | Private, with no sign-up | No syncing between devices |
| Text sharing uses your own messaging app | You see the message and press send | It can't send automatically |
| One HTML file | Easy to host, copy and read | Harder to test and grow |
| Jokey error messages | Gives a plain tool some personality | Not to everyone's taste |

### Background research

- **Deciding when and where helps people follow through.** A [review of 94 tests](https://kops.uni-konstanz.de/entities/publication/2e749bfb-8533-437c-8203-7e788c910c5f) by Gollwitzer and Sheeran (2006) found that specific "when this happens, I'll do that" plans had a medium-to-large effect on reaching goals (d = 0.65). Asking for a time is a lighter version of that idea, and this app hasn't been tested for the same effect.

### What I'd measure

- Tasks ticked off out of tasks planned
- People who come back to plan a second week
- How often someone starts a task and gives up at the time fields

### What's next

1. Backup and restore, so clearing the browser doesn't lose everything
2. Calendar file (`.ics`) export for other calendar apps
3. Bundled fonts, so the page makes no outside requests

## Built with

Plain HTML, CSS and JavaScript, with no framework or build step.

## License

[MIT](LICENSE). You're welcome to use it, change it and share it.

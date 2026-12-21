<picture>
  <source media="(prefers-color-scheme: dark)" srcset="readme-banner-dark.png" />
  <img src="readme-banner.png" alt="OpenProjects: projects on a Gantt timeline, with the phases a crew is double booked on marked" width="100%" />
</picture>

# OpenProjects

Plan projects that run for weeks on a Gantt timeline, and keep each project's
drawings, quotes and site photos in one place.

An open-source app template provided by [Clawnify.com](https://clawnify.com).

[![Deploy with Clawnify](https://app.clawnify.com/deploy-button.svg)](https://app.clawnify.com/deploy?repo=clawnify/OpenProjects)

Part of the [Clawnify v1 library](https://www.clawnify.com/v1/gantt-project-planning?utm_source=github&utm_medium=readme&utm_campaign=OpenProjects): working internal apps you add to your workspace and adapt to your business.

## See it in action

Conceptual UI illustrations of the app's main capabilities, with fictional example data. Open an image to see the details.

| Drag to replan | Double bookings, flagged |
|---|---|
| [![A phase lifted and moved two days later on the timeline, with its new dates shown above it](previews/drag.png)](previews/drag.png) | [![Two phases from different projects with the same crew, both marked, and a tooltip naming the other phase](previews/double-booking.png)](previews/double-booking.png) |
| **Who does each phase** | **Every file in its project** |
| [![A phase form with the assignee picker open, suggesting crews already in the plan with how many phases each has](previews/assign.png)](previews/assign.png) | [![A project's Files tab with a site photo, drawings and a quote, and the photo opened in place](previews/files.png)](previews/files.png) |

## What it does

- **A timeline of every project.** Each project is a plan of phases, each with a
  start, an end and who does it. They show as bars by day, week or month, with
  today's line and weekends shaded.
- **Change the plan by dragging.** Drag a bar to move a phase, drag its edge to
  change its length, drag a project's bar to move its whole plan. Arrow keys do
  the same for keyboard users.
- **Double bookings are flagged, not blocked.** When the same person, crew or
  subcontractor is on two phases on the same days, in any open project, both bars
  are marked and the timeline says how many. The plan may still be right; the
  person deciding knows.
- **One place for a project's files.** Drop drawings, the quote, permits and site
  photos on the project. Photos and PDFs open in place; anything else downloads.
- **Your agent can plan for you.** The API describes itself, so an agent can
  draft a project with its whole plan from a sentence, report what runs this
  week, or push a project back two weeks in one call.

A project has no dates of its own: it runs from its first phase to its last, so
the plan and the project can never disagree.

## Stack

| Part | What |
|---|---|
| Interface | React, Tailwind, shadcn/ui |
| API | Hono, OpenAPI described |
| Database | SQLite |
| Files | Object storage |

## Run it locally

```bash
pnpm install
pnpm dev        # creates the local database, then serves the app and the API
```

Open the address `vite` prints. The dev server stands in for the platform and
puts every request in one local workspace.

```bash
pnpm test       # date arithmetic: weeks, ISO week numbers, inclusive spans
pnpm typecheck
```

<!-- clawnify:access:start -->
## Sign-in and access

On [Clawnify](https://clawnify.com), sign-in, access and roles are run by the platform, not written into this app: they are the code where one mistake exposes your data.

- **One sign-in for every app.** Your team signs in to Clawnify once. This app has no login page, password reset or user table of its own.
- **Private by default.** Only your workspace's members and agents can open it. Every other request is refused before it reaches the app's code. Owners can require two-factor sign-in.
- **People and roles.** Each request carries the verified person (`user(c)` from `@clawnify/app`), and `members(env)` (0.4.20 and later) lists the workspace with names, photos and roles. `hasRole(c, "admin")` keeps an action to admins on Team plans and above.
- **Public only where declared.** As shipped, every path is private. To open one to anyone, such as a form or a webhook, list it under `api.public_routes` in `clawnify.json`.

Running this app outside Clawnify? There is no sign-in in the code, so put your own in front of it. [How access works](https://docs.clawnify.com/concepts/apps/#who-can-open-your-app)
<!-- clawnify:access:end -->

## License

MIT

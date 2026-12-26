# Publish: Testing My AI Planning Workflow on a Real App

## User prompt

````text
@task su blog postu paylasir misin

# Testing My AI Planning Workflow on a Real App

_Five and a half months of building Dumper across desktop, Android, and iOS with AI agents, 976 plan documents, and a lot of deleted features._

A couple of months ago I wrote about [how documentation helps when building with AI](https://ibrahimturan.com/blog/documentation-first-ai-development/) on a simple website. After that I wanted to try the same approach on a real project. I've been developing **[Dumper](https://dumperapp.com)** (`dumperapp.com`) for 5.5 months now, and I've been using my planning method on it for the last 3 months. It runs on all major operating systems, and I haven't written the code by hand. From development to deployment, AI agents did it under my supervision.

### Why I Built It

I have ADHD and I forget details easily. In a retro meeting, not remembering what you worked on looks a bit suspicious. So I started logging what I did next to my tasks: things I researched, presentations I prepped, what we talked about in meetings, what I needed to do after. The problem was keeping up with it. Every tool I tried felt messy. I just wanted something simple and fast where I could write something down, decide what it is later, open it anywhere, and have it synced.

I found HabitNow for habits and daily tasks. It was detailed and smooth. The only things missing were other platforms (it's Android-only) and journaling. So I built my own version, **Dumper: Habits & Journal**. It combines tasks, detailed habits, daily journaling, and a quick capture flow (with widgets and a macOS tray app) so you can dump a note in seconds and sort it later.

### How I Started

I opened an empty folder in OpenCode (the tool I use to run my AI coding agents) and started writing. I know web development well, so I picked a stack where I already have my own taste and AI works best: TypeScript, TanStack Router, Tailwind CSS, `shadcn/ui`, strict ESLint with custom rules, and a `pnpm` workspace.

At first I didn't have a good system for planning docs. I tried wikis and a few libraries, none of them felt right. Later I saw [Fatih Arslan's blog post](https://arslan.io/2026/09/11/how-i-manage-my-agents/) and adapted his approach into my own version. Every task gets a dated folder with short markdown files (problem, investigation, solution, retro) before code changes happen.

Here is where the project stands right now:

- 255 plans
- 976 plan documents, totaling ~62,009 lines
- 4 main stacks and tooling: Kotlin (Android and KMP shared core), TypeScript (desktop, Cloudflare Worker, admin, web), Swift (iOS), Astro (marketing site), plus SQL and shell scripts
- 800 commits

### Two Things That Mattered Most: Monorepo and Modular Structure

Looking back, two decisions carried most of the weight: keeping everything in a **monorepo** and keeping the code **modular**.

The Cloudflare backend, the static Astro website, desktop, Android, iOS, and the admin app all live in the same repo. That's what actually makes the plans work well. When an agent looks at a task, it can see the real API and every client in one place instead of guessing.

Keeping things modular paid off just as much. Separating features cleanly, and putting shared mobile logic into a Kotlin Multiplatform (KMP) core, made big changes and porting features way easier. For example, I started the desktop app on Electron, then realized it was too big for a small capture app and moved to `tinyjs`. It was still painful, but because the structure was modular and documented in the plans, the agent already knew every feature we used in Electron and how it was built.

### Skills Instead of `AGENTS.md`

Once the planning approach settled, I turned it into two custom skills: `@create-task` and `@task`. `@create-task` lets me talk through technical details without writing any code. `@task` explains how plans work and guides the agent through them.

I deleted `AGENTS.md` completely. Agents ignored generic text sitting in one big file, and keeping it updated was hard to follow. Focused skills (like `impeccable` and my own two) worked much better.

### Features I Killed

With AI, adding a feature feels almost free. I thought more features meant people would buy the app, so instead of releasing and polishing it, I kept adding things.

The hard part isn't building features, it's refining them across multiple clients. You end up thinking about every detail three times. Once I decided to go free first and actually use the Android and desktop apps every day, I realized how much bloat I had added and started cutting:

- AI chat screens: too slow, typing a task directly was faster.
- Attachments and images: never used them once. This isn't Jira. If you need a file, paste a link.
- Markdown notes: never worked smoothly, and I already have a good note app.
- Calendar: messy, never used it once, tasks with reminders were enough.
- Workspaces: I got annoyed because every time I switched I forgot the tasks in the other one.
- Cross-device notification suppression: hiding desktop notifications when mobile already showed them was too hard to be worth it.

Plans helped a lot when removing things too. Since every feature had a record of how and when we built it, deleting them was easy. The AI also warned me whenever a new idea was close to something we had already built or cut.

### Things That Went Wrong

It wasn't all smooth. A few things hurt badly.

The most frustrating one started when I saw dependency warnings on Twitter and updated packages to the latest versions. After that, the desktop app would start fine, then stop syncing with the backend after a while. The AI looked into it, decided it was a socket bug in the app, and tried fixing it over and over without luck. I said it might be related to `tinyjs` since it started right after the upgrade. It checked, found a bug inside `tinyjs`, and opened an issue about it. I didn't believe it was a library bug, so I told it to delete the issue and look deeper. It downgraded the version and the problem went away. That took the whole day and a lot of tokens. Right now if I try to upgrade that package again, I'm 100% sure the plans will warn me.

Backend encryption was also painful. I almost lost all of my data, and my first design didn't work well with multiple clients, so I had to change it. Sync was another rough spot. I had no experience with sync before this, so every edge case took a lot of work.

### iOS in 3 Days

Early on I tried building all clients at once, including iOS, even though I had no mobile experience. It was too much, so I paused iOS until I figured out how I wanted to build it. Because that was in the plans, I didn't have to keep reminding the AI that iOS was paused.

I focused on desktop and Android first, using our modular Kotlin core. When both of them were solid, building the iOS app took **3 days**. The shared core was already there, and we had plans for every Android feature, so we basically copied them over.

### What I Learned

I'm using this same approach on my other projects now and it helps a lot. AI makes it much easier to explore new areas, test things, polish, migrate, or copy working patterns across platforms.

Still, details take time. Creativity takes time. It's easy to get lost in options when building is this fast, and using AI on a live app when you don't even have customers complaining when something breaks is even harder. Development isn't solved, and maintenance is still a real thing. What changed is how fast we can try things, drop what doesn't work, and improve.

If you want to try it, Dumper is free at [dumperapp.com](https://dumperapp.com).

* * *

Before publishing, just drop in the link to Fatih Arslan's blog post (and remove the subtitle line if you prefer going straight into the intro).
````

## Lean issue explanation

Publish the provided English blog post on ibrahimturan.com through the local EmDash CMS pipeline: add a cover image, seed a published English post, add an unpublished Turkish draft, export the static snapshot, validate/build, then commit and push to `master` so Cloudflare Pages deploys it.

Scope decisions from the post's editorial note:

- Remove the closing instruction paragraph (`Before publishing...`).
- The Fatih Arslan link is already inline in the body and resolves (HTTP 200).
- Remove the italic subtitle line and use its text as the post excerpt.

## Q&A

**Q: Cover image (required by CMS/content validation)?**
A: Generate one in the existing top-down desk/notebook cover style.

**Q: Keep the italic subtitle line under the title?**
A: Remove it; go straight into the intro. Use the subtitle text as the excerpt.

**Q: Turkish version?**
A: Yes, add a natural, context-aware Turkish draft translation; keep it lean and do not bloat it. It stays a draft, so `/tr/blog` remains empty.

**Q: Deploy?**
A: Commit and push to `master` so Cloudflare Pages deploys.

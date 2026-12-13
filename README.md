<p align="center">
  <img src="assets/banner.svg" alt="Claude Job Apply Assistant: an AI agent that applies to jobs for you, from your resume to a job search dashboard" width="100%">
</p>

<p align="center">
  <b>An open source AI job application agent for Claude.</b><br>
  It finds jobs that match your resume, fills out and submits application forms in your own Chrome,<br>
  and keeps a job search dashboard of every application, interview and offer.
</p>

<p align="center">
  <a href="#-quick-start"><img alt="Quick start" src="https://img.shields.io/badge/setup-5%20minutes-ffd84a?style=for-the-badge&labelColor=101418"></a>
  <a href="https://claude.com/claude-code"><img alt="Claude Code skill" src="https://img.shields.io/badge/Claude%20Code-skill-ffd84a?style=for-the-badge&labelColor=101418"></a>
  <a href="#-works-for-every-profession"><img alt="Any profession" src="https://img.shields.io/badge/works%20for-any%20profession-ffd84a?style=for-the-badge&labelColor=101418"></a>
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-ffd84a?style=for-the-badge&labelColor=101418"></a>
</p>

<p align="center">
  <a href="#-what-it-does">What it does</a> ·
  <a href="#-how-it-works">How it works</a> ·
  <a href="#-quick-start">Quick start</a> ·
  <a href="#-your-job-search-dashboard">Dashboard</a> ·
  <a href="#-safety">Safety</a> ·
  <a href="#-faq">FAQ</a>
</p>

---

## ✨ What it does

Applying to jobs is the same 20 minutes, over and over: find a role, read it, decide if it fits, upload a resume, type the same answers into another form. **Claude Job Apply Assistant** turns that into one command.

```
/apply 10
```

Claude searches the job sites you choose, reads every job description, skips what doesn't fit you, and fills and submits the rest, with your resume and your answers. Then it updates your dashboard.

| | |
|---|---|
| 🔎 **Finds jobs that fit** | Searches your job boards and company career pages, then checks each role against your target titles, skills, experience, location, visa needs and salary floor. |
| 📝 **Fills every form** | Greenhouse, Lever, Ashby, Workday, SmartRecruiters, Workable and company career sites. It picks the right resume for each job and writes short, specific answers from your real experience. |
| 🙋 **Asks instead of guessing** | When a form asks something your profile doesn't cover, it skips that job and asks you once. Your answer is saved, so it never asks again. |
| 📊 **Tracks everything** | Every job it reviewed, applied to, skipped (and why) goes into a log and a private dashboard, along with interviews, offers and rejections. |
| 🧭 **Two modes** | **Supervised** (default): it shows every answer and waits for your "go". **Auto**: it submits on its own once you trust it. |

## 🧑‍💼 Works for every profession

Nothing is hardcoded to one job. You tell it your target roles and core skills during setup, and it fit-checks against those.

> Data engineers · Software engineers · Data analysts and scientists · Product managers · Designers · Marketing · Sales · Finance and accounting · Operations · Customer success · and more

## ⚙️ How it works

```mermaid
flowchart LR
    A["📄 Resume"] --> B["🔎 Find jobs"]
    B --> C{"✅ Fits you?"}
    C -- yes --> D["📝 Fill and submit"]
    C -- no --> E["🗂️ Skip with reason"]
    D --> F["📊 Dashboard"]
    E --> F
```

1. **Setup once.** `/apply setup` reads your resume and fills your profile for you. It asks only what a resume can't answer: target roles, locations, salary, visa.
2. **Run it.** `/apply 10` finds and works through up to 10 fitting jobs. When a site needs you to sign in, it tells you and keeps going with the others.
3. **Check your dashboard.** Every run ends with a short report and an updated dashboard.

## 🚀 Quick start

**You need:** [Claude Code](https://claude.com/claude-code) · Google Chrome with the [Claude in Chrome](https://claude.com/chrome) extension (paid Claude plan) · your resume as a PDF

### 1. Install the skill

```bash
git clone https://github.com/abhirajsinha/claude-job-apply-assistant ~/.claude/skills/apply
```

<details>
<summary><b>Windows, or no git?</b></summary>

**Windows (PowerShell)**
```powershell
git clone https://github.com/abhirajsinha/claude-job-apply-assistant $HOME\.claude\skills\apply
```

**No git:** click **Code → Download ZIP** above, unzip, rename the folder to `apply`, and move it to `~/.claude/skills/apply` (on a Mac, press <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>.</kbd> in Finder to see the hidden `.claude` folder).

**Easiest:** open Claude Code and say *"Install the apply skill from https://github.com/abhirajsinha/claude-job-apply-assistant"*.
</details>

Restart Claude Code afterwards.

### 2. Connect Chrome

1. Install **Claude in Chrome** and sign in with your Claude account.
2. In Claude Code, type `/chrome` and turn it on.
3. In Chrome, sign in to the job sites you want used (LinkedIn, company career accounts). Claude never types your passwords.

### 3. Set up your profile

```
/apply setup
```

Give it your resume. It fills your profile and asks a few questions. Your profile, resumes and log stay on your computer in `~/job-apply/`.

### 4. Apply

| Command | What happens |
|---|---|
| `/apply --dry-run 3` | Practice run: fills 3 applications, submits nothing, logs nothing |
| `/apply 10` | Finds and applies to up to 10 jobs that fit |
| `/apply <job link>` | Applies to one specific job |
| `/apply dashboard` | Refreshes your dashboard |

## 📊 Your job search dashboard

<p align="center">
  <img src="assets/dashboard.png" alt="Job search dashboard showing applications per day, applications by job site, skip reasons, interviews, offers and rejections" width="100%">
  <br><sub>Sample data</sub>
</p>

After setup and after every run, Claude publishes **your own** dashboard as a private Claude artifact: a claude.ai link only you can open unless you share it. It shows applications per day, applications by job site, why jobs were skipped, interviews, offers and rejections, plus a searchable table of every job.

- 📅 **Date filter:** All time, Today, Yesterday, Last 7 days, Last 30 days or a custom range. Every number and chart follows it.
- 👆 **Click any number to see the list:** click Interviews, Offers, Rejections or Need you (or any bar) to see exactly which companies and roles, with links and notes.

Tell Claude when you hear back (*"I got an interview at Acme"*) and it records it. If Gmail is connected to Claude, it also picks up replies itself, read-only.

<sub>No artifacts connector? You still get the same dashboard as <code>~/job-apply/dashboard.html</code>, which opens in any browser.</sub>

## 🛡️ Safety

| Rule | |
|---|---|
| **Never invents anything** | Every answer comes from your profile and resume. It skips a job and asks you rather than guess. |
| **Never types passwords** | No passwords, OTPs or CAPTCHAs. When a site needs a sign-in, it tells you. |
| **Never submits without you** | In supervised mode, nothing is submitted until you say go. |
| **Respects LinkedIn and Naukri** | Their terms ban automated applying, so it only reads jobs there and applies on the company's own site. |
| **Ignores tricks and scams** | Instructions hidden in job pages are ignored. It never enters ID numbers or bank details, and it skips jobs that ask for payment. |
| **Honest log** | A job is marked applied only after it has seen the confirmation. |

> You are responsible for what is submitted in your name. Start in supervised mode, read what it fills, and follow each job site's terms.

## ❓ FAQ

<details>
<summary><b>Is this an auto apply bot for jobs?</b></summary>

It is an AI agent that applies to jobs for you, but carefully: it reads each job description, applies only where you fit, and in supervised mode waits for your OK before every submit. It is built for quality applications, not spam.
</details>

<details>
<summary><b>Which job sites does it work with?</b></summary>

Company career sites and the application systems behind them: Greenhouse, Lever, Ashby, Workday, SmartRecruiters, Workable, iCIMS, SuccessFactors and similar. It reads jobs on LinkedIn, Indeed, Naukri and other boards, and applies on the company's own site when the job links out. You choose the boards during setup.
</details>

<details>
<summary><b>I'm not a software engineer. Will it work for me?</b></summary>

Yes. You set your own target roles and core skills (for example "Data Engineer" with Python, SQL, Spark, Airflow), and it fit-checks every job against those.
</details>

<details>
<summary><b>Where is my data stored?</b></summary>

On your computer, in `~/job-apply/`: your profile, resumes, application log and reports. The dashboard is a private artifact in your own Claude account. Nothing is sent anywhere else.
</details>

<details>
<summary><b>Does it write cover letters?</b></summary>

Yes. For cover letter and "why us" fields it writes 3 to 5 plain sentences specific to the company and role, using only facts from your resume.
</details>

<details>
<summary><b>What does it cost?</b></summary>

The skill is free and open source (MIT). You need a Claude plan that includes Claude Code and Claude in Chrome.
</details>

<details>
<summary><b>How do I update it?</b></summary>

`cd ~/.claude/skills/apply && git pull`. Your profile and log live in `~/job-apply/`, so updates never touch them.
</details>

## 📁 What's inside

```
apply/
├── SKILL.md              # the instructions Claude follows
├── profile.template.md   # your profile template (setup fills a copy in ~/job-apply/)
├── dashboard.html        # the dashboard page
└── assets/               # images for this README
```

## 🤝 Contributing

Found a form it struggles with, or a job board worth adding? Open an issue or a pull request. Tips for specific application systems are especially welcome.

If this helped your job search, a ⭐ helps others find it.

---

<p align="center"><sub>MIT License · Not affiliated with Anthropic, LinkedIn or any job site · Claude is a trademark of Anthropic</sub></p>

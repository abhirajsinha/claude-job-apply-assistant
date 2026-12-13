# Applicant profile

This is the template. Your own copy lives at ~/job-apply/profile.md (setup creates it), so updating
the skill never touches your answers. The /apply skill answers application forms ONLY from that file
and your resume. Easiest way to fill it: in Claude Code type /apply setup. Claude reads your resume,
fills what it can, and asks you the rest.

Anything left as TODO is treated as unknown: jobs that ask it are skipped and the question comes back to you.

## Run settings
mode: supervised            # supervised = Claude shows every answer and waits for "go" before each Submit. auto = submits on its own.
portals:                    # where to look for jobs, best first. Examples below; keep the ones that fit your field and country.
  - https://www.linkedin.com/jobs/      # find-only: Claude reads jobs here but applies on the company's own site
  - TODO                                # e.g. your country's main job board, field boards (e.g. for data: datajobs boards), Wellfound, Indeed
Target companies:           # optional: companies whose career pages Claude should check every run
  - TODO

## Identity & contact
Full name: TODO
Email: TODO
Phone (with country code): TODO
Current city, country: TODO
Street address (only for forms that require one): TODO
LinkedIn: TODO
GitHub / portfolio / website (optional): TODO
Date of birth (only if a form requires it): TODO
Nationality / citizenship: TODO

## Current job
Current title & company: TODO
Total experience (years, truthful, e.g. 3.5): TODO
Notice period / earliest start date: TODO
Currently employed: TODO

## Compensation
Current salary (with currency; base and total if they differ): TODO
Expected salary (with currency): TODO
Expected salary for other countries / remote (optional, one line per country): TODO
Minimum salary (jobs posting clearly less are skipped): TODO
Salary negotiable: TODO
Quote toward top of posted range: no    # when a job posts a range above your ask, quote near its top
Open to contract / freelance: TODO

## Work authorization & location
Countries where you can already work without a visa: TODO
Need visa sponsorship elsewhere: TODO
Cities OK for on-site / hybrid: TODO
Remote: TODO                    # e.g. yes, for companies anywhere that hire in my country
Relocate to (countries, in preference order, or "none"): TODO
Willing to travel: TODO

## Target roles
Target roles: TODO              # e.g. Data Engineer, Analytics Engineer, Senior Data Engineer
Seniority: TODO                 # e.g. mid level; senior only if the stated years fit
Max years required: TODO        # skip jobs whose overall requirement is above this, e.g. 5
Senior with no stated years: apply   # apply | shortlist | skip
Never apply to (titles / areas): TODO   # e.g. intern, manager, director, sales
Never apply to (companies): TODO        # always include your current employer
Core skills: TODO               # the job's core must use these, e.g. Python, SQL, Spark, Airflow, dbt, AWS

## Resume choice
# Resume PDFs live in ~/job-apply/resumes/. Say which one goes with which kind of job.
main.pdf: default, every role not listed below
# analytics.pdf: analytics / BI roles

## Skills: years (for "how many years of X" questions; only what your resume supports)
TODO: 0

## Education
Degree, field, institution, years: TODO
Grade (GPA / %), only if forms ask: TODO

## Standard questions
Gender: TODO                    # "prefer not to say" is fine
Ethnicity / race: TODO
Veteran status: TODO
Disability: TODO
How did you hear about us: job board (use the site's name)
Criminal record: TODO
Companies you worked at before (for "previously worked here?"): TODO
Are you 18+: TODO
Languages spoken (with level): TODO

## Short pitch (for "tell us about yourself", max 3 sentences, facts from the main resume only)
TODO

## Extra answers
<!-- Claude adds answers you give it here, as "Q: ... / A: ...", so it never asks twice -->

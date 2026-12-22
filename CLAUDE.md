@AGENTS.md

# Notes for Claude

`AGENTS.md` above has the hard rules, the setup playbook and the code map; follow it. This file adds how to run this version, what the user has to supply, and what doesn't work yet. This repo is a modified copy of Maxwell-LuoJY/AutoApply.

## Working with the user

- Reply in the user's language. Explain steps plainly; many users don't write code.
- **Dry runs only, until the user says in this conversation that you may submit.** Don't run `apply --submit`, `daily`, or `run --apply` with `mode: submit`, and don't install the schedule before then.
- For a first real batch, list the jobs, get a yes, and submit at most 3. If a result says 未确认 (unconfirmed), check the inbox. Don't submit it again.
- Let the user type keys and passwords into `.env` and `credentials.txt`. Don't ask for them in chat, and don't `cat` those files; `jobagent check` tells you whether they are filled in.
- If a form gets a wrong value, fix `profile.yaml` or `answers.yaml` first. If the code is wrong, explain the cause and the change before editing it.

## How to use it

```bash
uv sync --extra dev && uv run playwright install chromium
uv run jobagent init                                 # templates → the user's own config files
uv run jobagent check --llm                          # repeat until there is no ❌
uv run jobagent resume parse                         # then have the user confirm config/resumes/*.yaml
uv run jobagent resume parse --kind AIE              # also needed when there is only one resume
uv run jobagent run --limit 10                       # fetch, screen, write shortlists/<date>.md
uv run jobagent apply --dry-run --id <ID>            # fill one form, stop before Submit
uv run jobagent apply --dry-run --allow-accounts --id <ID>   # Workday; see the warning below
```

After each dry run, read `reviews/<date>.md` and the screenshots in `data/screenshots/<date>/` yourself. Then tell the user what was filled, what was left blank and what looks wrong. "Passed the audit" alone isn't enough.

**Before using `--allow-accounts`, ask the user.** It registers a real account on the employer's Workday site, accepts that site's account terms, uploads the resume and leaves a draft there.

## What the user has to supply

Ask for anything missing. Never fill a gap with a guess or with the example applicant's values.

| Item | Where |
|---|---|
| Resume PDF, with start and end months for every job and school | `materials/`, path in `profile.yaml` → `resumes` |
| Contact details, address with unit number, education, GPA, availability | `config/profile.yaml` |
| Work authorization, citizenship, sponsorship now and later, EEO answers | `config/profile.yaml`; ask about each one, and don't leave work authorization blank (a blank counts as No) |
| Phone type, driver's license, relatives at the company, relocation, previous employers | `config/answers.yaml` |
| Term, time zone, daily caps, companies already applied to | `config/settings.yaml` |
| LLM key, URL and model | `.env`, typed by the user |
| Workday email and password; the email must match `contact.email` | `credentials.txt`, typed by the user |
| Gmail app password (optional) | `.env`, typed by the user |

Optional settings added in this version, described in `config/*.example.yaml`:

- `education[].field_alternatives`: substitute majors, in order. Ask for these if the user's major is unusual.
- `defaults.how_did_you_hear_options`: the only sources that may be picked. If a form offers none of them, the job stops for the user.
- `requires_sponsorship_now`, `requires_sponsorship_undated`, `ask_future_sponsorship`: for users whose answers differ for now and later. If the user is unsure, suggest asking their school's international student office. Don't decide for them.
- `applying.workday_skills`: fills Workday's skills box; slower.

`answers.yaml` rules have to agree with these settings, so change both together.

## Known issues

- **Tested only with dry runs on macOS**: two Greenhouse forms and one Workday form. Real submissions, Ashby, Lever, Linux and `daily` are untested in this version. Tell the user this before a first real submission.
- **One resume:** `resume parse` writes only `SDE.yaml`, but data and analyst jobs read `AIE.yaml`. Without it, extra work entries created by Workday stay in the form. Run the `--kind AIE` command above.
- **Resume without dates:** the parse fails and saves nothing. Ask the user for the dates; don't invent them.
- **LLM endpoint:** it must accept `response_format: json_object` and `max_completion_tokens`. Anthropic's OpenAI-compatible endpoint didn't accept `json_object` when tried. Some models return one 400 for `temperature` at the start of a run; the program retries by itself.
- **Workday 429 or unreadable job descriptions:** don't retry in a loop or work around it. Give the user the link to apply by hand.
- **`--id` skips `hold_companies`**, so check for an earlier application first. `hold_companies` matches the start of a name and can catch similarly named companies.
- **The audit ignores "How did you hear about us?"** Check that answer yourself.
- **Workday's Websites, Languages and Certifications** stay blank.
- **Sponsorship wording is matched with English regexes** (`_SPONSOR_*` in `apply/answers.py`). Check this answer on every form; a new wording needs a rule and a test.
- **Some fallbacks assume a computer science applicant**, such as AI → Computer Science for majors. `field_alternatives` overrides them.
- **No Gmail access:** emailed codes and Workday activation links need the user.

When you fix one of these, add a test in `tests/`, and update this list and "Known issues" in both READMEs.

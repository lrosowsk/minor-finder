# Minor Finder

Find the minors and certificates you've already finished, or are one or two classes away from.

Paste a transcript or degree audit, pick your school's catalog (or build one), and see each program's progress, the courses still missing, and what-if scenarios for classes you might take.

**Live version:** https://lrosowsk.github.io/minor-finder/

## What it does

- **Reads courses from any school.** Each line with a code like `MATH 221`, `ECON-2010`, `PSYC 1001` or `COMPSCI 61A` becomes a course, with credits, grade and term when they're on the line. Failing, withdrawn and incomplete grades are skipped. ASU degree audits are read in full, including which courses count toward the major.
- **Matches courses to requirements.** Each program is a list of requirements: take one of, take N courses from a list, take N credits from a list or subject, or checked by a person. Every course counts once per program, and the matcher fills the most specific requirements first.
- **Handles double majors and declared programs.** List every major you're in, plus any minor or certificate you've already declared, with the subjects that count toward each. Programs your majors aren't allowed to take are ruled out, and programs you've declared are labeled.
- **Respects the sharing rules.** Many schools don't let a course count toward both a major and a minor, and some don't allow sharing between minors. The tool keeps those courses out, then shows what an advisor-approved substitution would change. Certificates that allow sharing are left alone.
- **Builds catalogs from catalog text.** Paste a minor's requirements, such as "Choose two of the following" or "6 credits of upper-division STAT electives", and it becomes a program you can review and edit. Programs can be copied as text and imported by classmates.
- **Stays private.** Everything runs in the browser. Courses and programs are saved in `localStorage` on your own device only.

## Catalogs included

- **Example University**: a made-up demo catalog.
- **Arizona State University, 2026–27**: 307 undergraduate minors and certificates, read from ASU's public Degree Search checksheets in December 2026. Unofficial.

## Running it

It's a single static page with no build step or dependencies. Open `index.html` through any static server (the ASU catalog is loaded with `fetch`, which browsers block for `file://` pages):

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Catalog format

`asu-2026.json` shows the format. A program looks like this:

```json
{
  "id": "ex-math",
  "name": "Mathematics",
  "type": "Minor",
  "total": 18,
  "upper": { "cr": 9, "level": 3 },
  "noDouble": 1,
  "blocks": [
    { "label": "Calculus I", "cr": 3, "count": 1, "opts": [["MATH 221"]] },
    { "label": "Linear algebra", "cr": 3, "count": 1, "opts": [["MATH 340", "MATH 341"]] },
    { "label": "Upper-level MATH electives", "cr": 9, "subj": [{ "s": "MATH", "min": 3 }] }
  ]
}
```

- `opts` is a list of option sets. Courses inside one set are alternatives that count once.
- `count` means "take this many courses". Without it, the block is filled by credits.
- `subj` accepts any course in that subject at or above a level (3 = 300/3000 level).
- `manual: 1` marks a requirement a person has to check, such as an internship.

## Limits

This is a planning aid, not an official audit. Grade minimums, residency, campus limits and advisor approvals still need a person. Check with your advisor before declaring anything.

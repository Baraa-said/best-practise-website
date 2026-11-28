# best-practise-website

A Claude skill that plans a website before it builds one.

Most AI-built sites start with pixels: a hero, a gradient, three cards. This skill starts
with the question a studio would ask first, *what is this site for?*, and does not write a
line of page code until you have approved the structure on one page.

![The site map drawn by the skill](docs/blueprint-sitemap.png)

## What it does

1. **Asks the brief.** The site's purpose, then *landing page or full website*, the one
   action a visitor should take, and the languages. A second short round covers what material
   exists, who edits later, the feel, and technical limits. Then it stops asking and decides
   the rest itself, writing each decision down so you can overrule it.
2. **Researches.** Best practice for that kind of site, award-level references (Awwwards and
   similar galleries), and your direct competitors. For each reference it records what to
   take and what to leave. Ideas only; nothing is copied.
3. **Plans the structure.** The site map, the menu, and the sections of each key page. Every
   page has one job. Every section answers one question a visitor has, in the order they ask
   it.
4. **Shows you the blueprint and waits.** One self-contained HTML page with the brief, the
   research, the menu as visitors will see it, the site map as a tree, and each page as
   numbered sections with a small layout drawing. It works offline, on a phone, in light and
   dark, and right-to-left.
5. **Loads the design skills and builds**, section by section, with early screenshots.
6. **Checks** before showing and before launch: AI-slop audit, phone, languages, speed,
   search, and forms that are proven to deliver.

![Section-by-section architecture of a page](docs/blueprint-sections.png)

A full sample page is in the repository:
[`example-blueprint.html`](skills/best-practise-website/assets/example-blueprint.html)
(download it and open it in a browser).

## Install

Inside Claude Code:

```
/plugin install best-practise-website --marketplace Baraa-said/best-practise-website
```

With the skills CLI (works for Claude Code and other agents):

```bash
npx skills add Baraa-said/best-practise-website
```

Or by hand:

```bash
git clone https://github.com/Baraa-said/best-practise-website.git
cp -R best-practise-website/skills/best-practise-website ~/.claude/skills/
```

Then ask Claude for a website ("make a website for my cousin's olive oil brand"), or type
`/best-practise-website`.

The blueprint drawing needs Python 3.9 or newer and nothing else.

## Where the rules come from

The skill was distilled from four shipped sites: an AI product's landing page in three
languages, an academic expert's site with an editor, a developer's portfolio, and a bilingual
agency site. `references/lessons-from-our-sites.md` holds what clients approved and what they
rejected, often in their own words:

- a label pill above the hero headline: "looks AI generated"
- violet-to-cyan gradients with glass cards: "AI slop"
- one focal idea per screen, built from something only that brand has
- real content or none: no invented numbers, logos or quotes
- Arabic is designed, not flipped

## The blueprint tool on its own

The page generator works without Claude. Describe a site in a JSON file and draw it:

```bash
python3 skills/best-practise-website/scripts/build_blueprint.py my-site.json --open
```

It also warns about weak plans: more than six menu items, a page with no job, a first screen
with no action, testimonials or numbers with no real source, a misspelled field. The format
is in [`references/blueprint-spec.md`](skills/best-practise-website/references/blueprint-spec.md)
and a full example is in
[`assets/example-blueprint.json`](skills/best-practise-website/assets/example-blueprint.json).

## Companion skills

For the design and build steps the skill calls on other skills by name (`frontend-design`,
`impeccable`, `design-taste-frontend`, the GSAP skills and more), each loaded at the step it
serves rather than all at once. None is required: if one is missing, the skill says so and
carries on. [`COMPANION-SKILLS.md`](COMPANION-SKILLS.md) lists where each one comes from.

## What is in the box

```
skills/best-practise-website/
├── SKILL.md                        the seven-step flow
├── scripts/build_blueprint.py      draws the blueprint page
├── assets/                         page template and a full example
└── references/
    ├── interview.md                the questions, and what not to ask
    ├── research.md                 where to look, what to record
    ├── architecture.md             site map and section rules, playbooks by purpose
    ├── blueprint-spec.md           the blueprint file format
    ├── skill-stack.md              every companion skill and when to load it
    ├── lessons-from-our-sites.md   approved, rejected, proven
    └── quality-gates.md            checks before showing and before launch
```

## Status

New. The planning half (brief, research, structure, blueprint page) has been run end to end
on a test brief. The build and launch-check steps follow a process used on real sites, but
this skill's version of them has not yet been run on a full project. Issues and pull requests
are welcome.

## Help it reach people

If this skill saves you a day of planning, star the repo. Stars are how the skill
directories and awesome lists decide what to show, so each one helps someone else find it.

## Licence

MIT. Made by [Baraa Said](https://baraa.si).

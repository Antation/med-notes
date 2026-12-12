<p align="center"><img src=".github/assets/banner.png" alt="Antation · Plugin Open Source" width="100%"></p>

<p align="center"><b>English</b> · <a href="README.ko.md">한국어</a></p>

# Study note skills for medical students · med-notes

A collection of Claude skills that turn lecture slides, lecture transcripts and past exam questions into exam-ready study notes for medical school.

This is the first repository of [Antation Plugin OSS](https://github.com/Antation). **If you have your own way of making notes, turn it into a skill and open a pull request.** The Antation team reviews every PR before merging, and merged skills are published for anyone to install.

## Skills

| Skill | What it makes | By |
|---|---|---|
| [table-notes](plugins/table-notes) | Color-coded table notes that separate what was on past exams, what the professor stressed out loud, and what was only on the slides (templates for pathology, pharmacology, microbiology) | Antation |

## Install

**Claude Code**

```
/plugin marketplace add Antation/med-notes
/plugin install table-notes@med-notes
```

Any other skill installs the same way: `/plugin install <skill>@med-notes`.

**Claude app (desktop and web)**: zip the skill's `plugins/<skill>/skills/<skill>` folder and upload it from the Skills menu in Settings.

Skills answer in the language you write in.

## Submit a skill

1. Fork this repository.
2. Copy [`templates/plugin`](templates/plugin) to `plugins/<your-skill>/` and fill it in.
3. Open a pull request. If you already have a skill you use, you can drop its folder in as is.

**Every PR is reviewed by the Antation team before it is merged.** Once merged, the skill is added to the list above and to the marketplace. See [CONTRIBUTING.md](CONTRIBUTING.md) for the full guide.
Improvements to existing skills (new subject templates, rule fixes) are welcome too.

**Do not upload past exams, lecture slides or transcripts.** This repository holds skills and made-up examples only.

## Use with Antation

With [Antation](https://antation.com), Claude reads the lectures you recorded and annotated on iPad directly. Skills pull the slides, transcript and the professor's emphasis from there, so you don't have to attach files.

## License

MIT. Submitted skills are published under MIT as well. Maintained by the Antation team (Redelu).

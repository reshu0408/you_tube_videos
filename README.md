# Viral Stickman Studio

This repository is a workspace for creating short stickman videos using
installable agent skills. The repository root is the studio directory:

```text
.
├── .github/skills/
│   ├── viral-hooks/
│   ├── shorts-scriptwriter/
│   ├── stickman-storyboard/
│   ├── remotion-animation/
│   ├── voiceover/
│   └── shorts-quality-review/
├── src/
├── audio/
├── assets/
└── output/
```

## Install skills

The skill directories are placeholders; the skills and video-generation
software are not included. Obtain each skill from a trusted source, review its
instructions and prerequisites, and copy its files into the matching
directory under `.github/skills/`. Each installed skill should have a
`SKILL.md` directly inside its directory, with the name and description
frontmatter required by your agent. For example:

```sh
cp -R /path/to/viral-hooks/. .github/skills/viral-hooks/
```

Repeat for the other five skills, then reload your agent or editor if needed
and follow the skill's instructions to install its dependencies. Use an agent
that supports repository skills in `.github/skills/`.

The intended workflow is hooks, scriptwriting, storyboarding, animation,
voiceover, and quality review. Keep animation source in `src/`, voiceover and
other sound files in `audio/`, and visual resources in `assets/`.

## Video output

Configure your rendering or export tool to write every finished video to
`output/`, for example `output/my-short.mp4`. Generated files in `output/`
are ignored by Git; copy or upload them separately if you need to share them.

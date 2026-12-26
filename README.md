<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <img src="./assets/header-light.svg" alt="Achmad Fauzan. Web apps, security tooling, and video pipelines. Jakarta, Indonesia." width="100%">
</picture>
</p>

Hi, I'm Fauzan, a developer in Jakarta. I mostly write TypeScript and Python. Lately that means a Next.js security middleware, a Discord bot with its own web dashboard, and a 2.5D animation studio that renders from code.

## Selected projects

### [Hippocrates](https://github.com/achmdfzn/hippocrates)

[![npm version](https://img.shields.io/npm/v/hippocrates-middleware?label=npm&color=0f766e)](https://www.npmjs.com/package/hippocrates-middleware) [![GitHub stars](https://img.shields.io/github/stars/achmdfzn/hippocrates?style=flat&label=stars&color=0f766e)](https://github.com/achmdfzn/hippocrates)

Security middleware for the Next.js App Router. It scores each request in Redis, and instead of blocking a suspicious one, it answers `200 OK` with fake data so the sender can't tell they were caught.

`TypeScript` `Next.js` `Redis` `Zod` `Python`

### [MotionForge Atelier](https://github.com/achmdfzn/motionforge-atelier)

An animation studio in a repo. 2.5D characters stand in 3D sets built with Blender, and Remotion and Three.js render the shots into vertical shorts or widescreen episodes.

`TypeScript` `Remotion` `Three.js` `React` `Python`

### [Finch](https://github.com/achmdfzn/botfinch)

A Discord bot for moderation, leveling, economy, giveaways, and reaction roles, configured per server from a web dashboard. [Visit the site](https://botfinch.vercel.app)

`Python` `discord.py` `Next.js` `PostgreSQL`

### [Karang Taruna](https://github.com/achmdfzn/karangtaruna)

A website for an Indonesian neighborhood youth organization, built with other contributors. [Visit the site](https://karangtaruna-five.vercel.app)

`TypeScript` `Next.js` `Prisma` `PostgreSQL`

## Open source

I contribute to [**Luna**](https://github.com/miqdadbadjuber/luna), a local-first video downloader and AI clipper written in Python.

- **Saved look presets for Studio.** Save a look once and apply it in any project. This was the headline feature of [v3.3.3](https://github.com/miqdadbadjuber/luna/releases/tag/v3.3.3).<br>[![Pull request 82 status](https://img.shields.io/github/pulls/detail/state/miqdadbadjuber/luna/82)](https://github.com/miqdadbadjuber/luna/pull/82)
- **Safer job retries.** Two retries at the same moment no longer start duplicate workers.<br>[![Pull request 69 status](https://img.shields.io/github/pulls/detail/state/miqdadbadjuber/luna/69)](https://github.com/miqdadbadjuber/luna/pull/69)
- **Cleanup after failed exports.** Temporary and placeholder files are removed when an export errors out.<br>[![Pull request 56 status](https://img.shields.io/github/pulls/detail/state/miqdadbadjuber/luna/56)](https://github.com/miqdadbadjuber/luna/pull/56)
- **No lost clips on name clashes.** Keeps both results when two jobs are given the same workspace name.<br>[![Pull request 85 status](https://img.shields.io/github/pulls/detail/state/miqdadbadjuber/luna/85)](https://github.com/miqdadbadjuber/luna/pull/85)

[All my pull requests to Luna](https://github.com/miqdadbadjuber/luna/pulls?q=is%3Apr+author%3Aachmdfzn)

## Tools I work with

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-333333?style=flat-square&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0E7490?style=flat-square&logo=tailwindcss&logoColor=white) ![Three.js](https://img.shields.io/badge/Three.js-333333?style=flat-square&logo=threedotjs&logoColor=white) ![Remotion](https://img.shields.io/badge/Remotion-0B84F3?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-B91C1C?style=flat-square&logo=redis&logoColor=white) ![Vitest](https://img.shields.io/badge/Vitest-4D7C0F?style=flat-square&logo=vitest&logoColor=white)

## Get in touch

Find me on GitHub at [@achmdfzn](https://github.com/achmdfzn). For anything about a project, open an issue in its repository.

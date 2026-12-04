# Lifecycle Roller Coaster

[![CI](https://github.com/UttyWotty/lifecycle-roller-coaster/actions/workflows/ci.yml/badge.svg?branch=develop)](https://github.com/UttyWotty/lifecycle-roller-coaster/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**Your life is a journey. Let's see what the ride looks like.**

Write your life story in your own words, and the AI turns it straight into a roller coaster. The highs climb, the
lows drop, and the quiet years run flat. Adjust anything that does not feel right, then download your ride as an
image.

![An illustrated roller coaster in a sunny city, with loops, a cart, a balloon and a parachute, passing stops for starting university, losing a job, getting married and building a company](docs/images/example-ride.png)

This is a playful, creative picture of a story. It is not a psychological assessment or a measurement of anyone's
life.

## What it does

- **Story to ride in one step:** write freely, with no questionnaire and no account. Claude finds the events,
  dates, categories and feelings, names the chapters of your life and writes a short report. Or skip the AI and add
  events by hand.
- **You have the final say:** change, add, delete and reorder every event, and the track redraws at once.
- **Many looks for one story:** coaster or metro-map styles, art modes, illustrated themes, worlds with their own
  vehicles, and a choice of rider.
- **Ride it:** the cart rides your life stop by stop, with optional sound, music and narration.
- **Share it:** images, a print poster, a ride video, share links, embed code, Guess my ride and Ride together, all
  made on your device.
- **Kept on your device:** up to 12 saved rides in the browser; the story text itself is never saved.
- English and Turkish.

The full feature list, and how the ride's shape is worked out from your events, are in
[docs/features.md](docs/features.md).

## Getting started

You need Node.js 24 or later.

```bash
git clone https://github.com/UttyWotty/lifecycle-roller-coaster.git
cd lifecycle-roller-coaster
npm install
cp .env.example .env
npm run dev
```

Then open http://localhost:3000. Choose **Try a sample life** to see a finished ride straight away, with no key
needed.

Run the checks:

```bash
npm run lint
npm run typecheck
npm test            # unit tests, no network or API key needed
npm run test:e2e    # builds the app and runs the browser tests (npx playwright install chromium once first)
```

All npm scripts are listed in [docs/development.md](docs/development.md).

## Configuration

The app starts in demo mode, so Generate ignores what you wrote and returns the same four sample events, with a clear
notice on the review screen. This costs nothing. To have Claude read real stories, set your own
[Anthropic API key](https://console.anthropic.com/) in `.env`:

```bash
ANTHROPIC_API_KEY=your-key-here
EXTRACTOR_MODE=anthropic
```

| Setting | Default | Purpose |
| --- | --- | --- |
| `EXTRACTOR_MODE` | `anthropic` in code, `fixture` in `.env.example` | `fixture` returns demo events, and `anthropic` calls the API |
| `ANTHROPIC_API_KEY` | none | Your API key, needed only for `anthropic` mode |
| `ANTHROPIC_MODEL` | `claude-sonnet-5-5` | The Claude model to use |

With the default model, a short story of a paragraph or two costs about 1.5 cents, including its chapters and report
(about 2,500 input and 1,000 output tokens). Each extraction logs its token count to the server console.

Keep your key safe: `.env` is git-ignored, so never commit it, and never prefix its values with `NEXT_PUBLIC_`,
because that would send them to the browser.

## How it works

A single Next.js app, with TypeScript, Tailwind CSS, zod and hand-drawn SVG. The AI layer and the rendering engine are
independent: the AI produces structured events, and the track generator reads only those events, so changing the
provider never touches the visuals, and manual events work with no AI at all.

```text
src/app/          routes and the extraction endpoint
src/components/   UI for the story, review and ride stages
src/lib/          pure logic: AI adapters, events, track, ride, share, lenses, saved rides
e2e/              browser tests
docs/             blueprint and guides
```

The flow diagram and the full folder table are in [docs/architecture.md](docs/architecture.md).

## Privacy

Nothing leaves your browser until you press Generate; then, in `anthropic` mode, your story goes to the Anthropic
API. There is no database of stories and no accounts, images are made on your device, and share links carry the ride
after the "#" so no server stores it. The details are in [docs/privacy.md](docs/privacy.md).

## Deploying

The public site runs on Vercel's free Hobby plan with a free Upstash Redis database, and protects the host's API key
with per-visitor limits, a daily budget, bot protection and a fail-closed limit store. The step-by-step guide is in
[docs/deploying.md](docs/deploying.md).

## Status

Version 0.17.0. What has shipped is in the [changelog](CHANGELOG.md), known gaps in
[docs/tech-debt.md](docs/tech-debt.md), and the thinking behind later ideas, such as a local-model option, in the
[product blueprint](docs/lifecycle-roller-coaster-blueprint.md).

## Contributing and security

Contributions are welcome. Branch from `develop`, keep each change focused, and open a pull request into `develop`.
Lint, typecheck, tests and the build must pass, and CI checks them on every pull request. Please use demo mode for
manual testing, and never include real personal stories in issues, tests or examples.

Please report vulnerabilities privately, as described in [SECURITY.md](SECURITY.md), rather than in a public issue.
Every response carries a strict content security policy and refuses framing; the policy lives in
`src/lib/security/securityHeaders.ts`.

## License

[MIT](LICENSE)

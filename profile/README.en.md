# Cofacts

[中文](https://github.com/cofacts/) ・ **English**

Forward a suspicious message to our LINE bot and get fact-checks written by volunteers. Our code, data and meeting notes are all open, and everyone is welcome to join in.

[Website](https://en.cofacts.tw) ・ [LINE bot](https://line.me/R/ti/p/@cofacts) ・ [Cofacts.ai](https://cofacts.ai) ・ hi@cofacts.tw

## Get involved

| I want to… | Start here |
|---|---|
| Fact-check | Pick a message on the [website](https://en.cofacts.tw) and write a reply, or come to a [fact-checking meetup](https://cofacts.kktix.cc) in the Taipei area, held about every two months (in Chinese) |
| Write code | See [Projects](#projects) and [Your first pull request](#your-first-pull-request) below |
| Use the data for research | [Open dataset on Hugging Face](https://huggingface.co/datasets/Cofacts/line-msg-fact-check-tw), updated every week |
| Talk to us | The `#cofacts` channel on the [g0v Slack](https://join.g0v.tw) |

## Projects

**What people use**

| Project | What it does | Built with |
|---|---|---|
| [rumors-site](https://github.com/cofacts/rumors-site) | The Cofacts website, where people browse suspicious messages and write and rate fact-check replies | Next.js |
| [rumors-line-bot](https://github.com/cofacts/rumors-line-bot) | The LINE bot, which answers a forwarded message with the fact-checks that match it | Node.js, Svelte |
| [ai](https://github.com/cofacts/ai) | Cofacts.ai, an AI assistant that helps volunteers research a message and draft a reply. The next version of the website is also being built here | React, Python |

**Behind the scenes**

| Project | What it does | Built with |
|---|---|---|
| [rumors-api](https://github.com/cofacts/rumors-api) | Stores and searches messages and replies. The website and the bot both rely on it | Node.js, Elasticsearch |
| [rumors-db](https://github.com/cofacts/rumors-db) | Database schema and migrations | Elasticsearch |
| [url-resolver](https://github.com/cofacts/url-resolver) | Opens the links in a message and extracts their title and summary | Node.js, Puppeteer |
| [media-manager](https://github.com/cofacts/media-manager) | Stores images and files, and finds similar images | TypeScript |
| [collab-server](https://github.com/cofacts/collab-server) | Lets several people edit the same transcript at once | TypeScript |
| [rumors-deploy](https://github.com/cofacts/rumors-deploy) | A Docker Compose template for running all the services, which also shows how they connect | Docker |

**Data, docs and community**

| Project | What it does |
|---|---|
| [kb](https://github.com/cofacts/kb) | Knowledge base: meeting notes since 2017 and design docs, mostly in Chinese |
| [opendata](https://github.com/cofacts/opendata) | Exports the database as open data every week |
| [takedowns](https://github.com/cofacts/takedowns) | Public record of removed content and blocked accounts |
| [community-builder](https://github.com/cofacts/community-builder) | Tools for community organisers: statistics, messages to check and thank-you lists |

<details>
<summary>Experiments and projects no longer developed</summary>

- Experiments: [beta-ai](https://github.com/cofacts/beta-ai), [worker](https://github.com/cofacts/worker), [dashboard](https://github.com/cofacts/dashboard)
- Old message classifiers and their data: [rumors-ai](https://github.com/cofacts/rumors-ai), [rumors-ai-bert](https://github.com/cofacts/rumors-ai-bert), [rumors-ai-bow](https://github.com/cofacts/rumors-ai-bow), [rumors-ai-template](https://github.com/cofacts/rumors-ai-template), [ground-truth](https://github.com/cofacts/ground-truth)
- Old tools and assets: [rumors-fb-bot](https://github.com/cofacts/rumors-fb-bot), [rumors-crawlers](https://github.com/cofacts/rumors-crawlers), [rumors-line-bot-log-parser](https://github.com/cofacts/rumors-line-bot-log-parser), [need-to-check-list-generator](https://github.com/cofacts/need-to-check-list-generator), [hackmd-sync](https://github.com/cofacts/hackmd-sync), [mongodb-gsutil](https://github.com/cofacts/mongodb-gsutil), [puppeteer](https://github.com/cofacts/puppeteer), [design](https://github.com/cofacts/design), [grants-landing-template](https://github.com/cofacts/grants-landing-template)
- Forks of other projects: [heroku-buildpack-tesseract](https://github.com/cofacts/heroku-buildpack-tesseract), [next-apollo](https://github.com/cofacts/next-apollo)

</details>

## Your first pull request

1. **[rumors-site](https://github.com/cofacts/rumors-site#development) is the easiest place to start.** You only need Node.js 24. Copy `.env.sample` to `.env`, run `npm install` and `npm run dev`, then open http://localhost:3000. The sample settings already point to a test API, so you don't need a database or any keys.
2. **Find something to do.** Look at the `good first issue` list of [rumors-site](https://github.com/cofacts/rumors-site/labels/good%20first%20issue) or [rumors-line-bot](https://github.com/cofacts/rumors-line-bot/labels/good%20first%20issue). Some issues are years old, so leave a comment to ask whether one is still wanted before you start.
3. **Open a pull request.** Say what you changed and how you tested it.

To see what we are working on, read the [weekly meeting notes](https://github.com/cofacts/kb/tree/main/src/meetings) (in Chinese). If you find a security problem, please don't open a public issue. Report it privately as described in the [security policy](https://github.com/cofacts/.github/blob/main/SECURITY.md).

---

Cofacts started in the [g0v](https://g0v.tw) civic tech community in 2016.

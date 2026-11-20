# Loom alternatives

A curated, regularly checked list of Loom alternatives: open-source and commercial screen recorders for async video, bug reports, demos and tutorials. Each entry has its platforms, its pricing from its own website, and what it's good and less good at.

**Last checked: 19 November 2026.** Prices are in US dollars per user per month unless noted. "Yearly" is the monthly price when billed yearly; "monthly" is month to month. Prices change often: follow the source link before you buy, and [tell us](#contributing) when something is out of date.

> **Disclosure:** this list is maintained by the makers of [illuminate](https://illu.mov), which is included below and marked. We've tried to describe every tool, ours included, the way its own users would.

## Contents

- [Quick picks](#quick-picks)
- [Loom, for comparison](#loom-for-comparison)
- [Open source](#open-source)
- [Async video messages](#async-video-messages)
- [Polished demos and tutorials](#polished-demos-and-tutorials)
- [Bug reports and developer hand-off](#bug-reports-and-developer-hand-off)
- [Interactive demos and how-to guides](#interactive-demos-and-how-to-guides)
- [Sales video](#sales-video)
- [Editors with a recorder](#editors-with-a-recorder)
- [Meeting recorders](#meeting-recorders)
- [Discontinued](#discontinued)
- [How this list is made](#how-this-list-is-made)
- [Contributing](#contributing)

## Quick picks

| If you want… | Look at |
|---|---|
| The closest thing to Loom, open source | [Cap](#open-source) |
| Free, self-hosted record-and-link on a Mac | [Screendrop](#open-source) |
| A free recorder in the browser | [Screenity](#open-source) |
| Full control, no sharing needed | [OBS Studio](#open-source) |
| Polished product demos with auto-zoom | [Screen Studio](#polished-demos-and-tutorials), or free: [Recordly](#open-source), [OpenScreen](#open-source) |
| Bug reports with console and network logs | [Jam](#bug-reports-and-developer-hand-off) |
| Recordings turned into bug reports, how-tos or AI-agent prompts | [illuminate](#bug-reports-and-developer-hand-off) *(ours)* |
| Cheap async video for a team | [ScreenPal](#async-video-messages), [Kommodo](#async-video-messages), [Zight](#async-video-messages) |
| Step-by-step guides instead of video | [Scribe](#interactive-demos-and-how-to-guides), [Guidde](#interactive-demos-and-how-to-guides) |
| Turn a recording into a step-by-step guide | [illuminate](#interactive-demos-and-how-to-guides) *(ours)* |
| Personalized sales video | [Vidyard](#sales-video), [Sendspark](#sales-video) |

## Loom, for comparison

| | Platforms | Free plan | Paid | Source |
|---|---|---|---|---|
| [Loom](https://www.loom.com) | macOS, Windows, Chrome, iOS, Android | 25 videos, 5 minutes each, up to 10 people | Business $18 monthly; Business + AI $24 monthly (yearly billing saves up to 17%); Enterprise: ask | [pricing](https://www.atlassian.com/software/loom/pricing) |

The default async recorder, now part of Atlassian: screen and camera, an instant link, comments, transcripts, and Jira and Confluence integration. People usually look elsewhere because of the free plan's 5-minute limit, AI features being on the top plan, no Linux app, or wanting their recordings to stay on their own machine.

## Open source

| Tool | License | Platforms | Camera | Share links | Price | Status |
|---|---|---|---|---|---|---|
| [Cap](https://cap.so) ([repo](https://github.com/CapSoftware/Cap)) | AGPL-3.0 | macOS, Windows, Linux | Yes | Yes, hosted or self-hosted | Free for personal use (25 links a month, 5 min each); Desktop license $29/year or $58 once; Pro $8.16 yearly, $12 monthly ([pricing](https://cap.so/pricing)) | Active |
| [Screenity](https://screenity.io) ([repo](https://github.com/alyssaxuu/screenity)) | GPL-3.0 (recorder) | Chrome extension | Yes | Pro only | Free; Pro $120/year ([pricing](https://screenity.io/pro)) | Active |
| [Screendrop](https://github.com/fayazara/Screendrop) | CC0-1.0 | macOS 26.4+ | Yes | Yes, on your own Cloudflare account | Free | Active, early |
| [OBS Studio](https://obsproject.com) ([repo](https://github.com/obsproject/obs-studio)) | GPL-2.0 | macOS, Windows, Linux | Yes, as a source | No | Free | Active |
| [ShareX](https://getsharex.com) ([repo](https://github.com/ShareX/ShareX)) | GPL-3.0 | Windows | No | Uploads to many hosts | Free | Active |
| [Recordly](https://www.recordly.dev) ([repo](https://github.com/webadderallorg/Recordly)) | AGPL-3.0 | macOS, Windows, Linux | Yes | No | Free | Active |
| [OpenScreen](https://getopenscreen.com) ([repo](https://github.com/getopenscreen/openscreen)) | MIT | macOS, Windows, Linux | Yes | No | Free | Active |
| [Bloom](https://github.com/video-db/bloom) | MIT | macOS, Windows | Yes | Through VideoDB's cloud | App free; VideoDB is pay-as-you-go ($20 free credit) | Active, small |
| [vokoscreenNG](https://github.com/vkohaupt/vokoscreenNG) | GPL-2.0 | Windows, Linux | Yes | No | Free | Active |
| [Kooha](https://github.com/SeaDve/Kooha) | GPL-3.0 | Linux (GNOME) | No | No | Free | Active |
| [SimpleScreenRecorder](https://github.com/MaartenBaert/ssr) | GPL-3.0 | Linux (X11) | No | No | Free | Maintenance only |
| [Spectacle](https://apps.kde.org/spectacle/) | GPL-2.0+ | Linux (KDE Plasma) | No | No | Free, built in | Active |
| [Contrast Recorder](https://recorder.getcontrast.io) ([repo](https://github.com/contrastio/recorder)) | MIT | Chrome (web app) | Yes | No | Free | Quiet |

- **Cap** is the most direct open-source Loom: instant links, comments, analytics, and AI titles, summaries and chapters on Pro. You can self-host the whole backend. The free plan is for personal use; using it for work needs the Desktop license or Pro.
- **Screenity** is a Chrome extension with drawing, blur and click highlights, and recordings stay on your computer. Share links, the editor and transcripts are in the paid Pro, which isn't open source.
- **Screendrop** is a native Mac app with transcript-based editing, captions and a share page with comments, all on your own Cloudflare account. It needs macOS 26.4 or later and is still young.
- **OBS Studio** does almost anything, but it takes setting up, and you share the file yourself.
- **ShareX** records the screen on Windows and uploads to the host of your choice, copying the link. There's no camera overlay.
- **Recordly** and **OpenScreen** are free alternatives to Screen Studio: auto-zoom, smooth cursor, camera bubble, export. They make polished videos rather than links. OpenScreen moved to [getopenscreen/openscreen](https://github.com/getopenscreen/openscreen); the original repository is archived.
- **Bloom**'s app is open source, but transcripts, search and AI run on VideoDB's paid cloud.
- **SimpleScreenRecorder**: its README warns that simplescreenrecorder.com is a fake site that may carry malware. Get it from the GitHub repository or your Linux distribution.

**No longer maintained:** [Kap](https://getkap.co) (macOS, no release since 2022), [Captura](https://github.com/MathewSachin/Captura) (Windows, its README says it's no longer maintained), [Snapify](https://github.com/MarconLP/snapify) (self-hosted web, no commits since 2024), [Peek](https://github.com/phw/peek) (Linux GIFs, archived).

**Also worth knowing:** [ScreenToGif](https://github.com/NickeManarin/ScreenToGif) (Windows, GIF and video, no camera or sharing).

## Async video messages

Record your screen and camera, send a link. The closest to Loom.

| Tool | Platforms | Free plan | Paid | Source |
|---|---|---|---|---|
| [Zight](https://zight.com) (formerly CloudApp) | macOS, Windows, Chrome, iOS, Android | 5 min per video, 720p, last 50 captures | Share $9.95, Create $12, Collaborate $12 (yearly) | [pricing](https://zight.com/pricing/) |
| [ScreenPal](https://screenpal.com) (formerly Screencast-O-Matic) | Windows, macOS, Chromebook, iOS, Android | 15 min per video | Solo Deluxe $3, Solo Max $7.50, Team Business $8 (yearly) | [plans](https://screenpal.com/plans) |
| [Kommodo](https://kommodo.ai) (formerly Komodo Decks) | macOS, Windows, Chrome, iOS, Android, web | Unlimited recordings, each viewable for 60 days | Premium $9 yearly, $15 monthly | [pricing](https://kommodo.ai/pricing) |
| [illuminate](https://illu.mov) *(ours)* | macOS 15+ | No limit on length or count; share links for 90 days | Pro $12 monthly or $120/year | [pricing](https://illu.mov/pricing.html) |
| [Screencastify](https://www.screencastify.com) | Chrome, Edge | 10 videos, 30 min each, watermark | Starter $7 yearly / $18 monthly; Pro $10 / $24 | [pricing](https://www.screencastify.com/pricing) |
| [Droplr](https://www.droplr.com) | macOS, Windows, Chrome, iOS | Trial | Pro Plus $6 yearly / $8 monthly; Team $7 / $9 | [pricing](https://www.droplr.com/pricing) |
| [ScreenRec](https://screenrec.com) | Windows, macOS, Linux | 50 recordings a month, 720p, 2 GB | Check their site | [pricing](https://screenrec.com/pricing/) |
| [Airtime](https://www.airtime.com) (formerly mmhmm) | macOS | 14-day trial | Individual $10 yearly / $12 monthly | [pricing](https://www.airtime.com/pricing) |
| [Bubbles](https://www.usebubbles.com) | macOS 13+ | 30 min per recording | Pro Teams $12 yearly / $15 monthly; Pro Personal $18 / $22 | [pricing](https://www.usebubbles.com/pricing) |
| [Vimeo](https://vimeo.com) screen recorder | Chrome, web | Check their site | Check their site | [plans](https://vimeo.com/upgrade-plan) |

- **Zight** lets your customers record back to you without an account, and has AI summaries and chapters on paid plans. Monthly prices aren't published.
- **ScreenPal** is the cheapest paid option here and leans toward education (quizzes, channels).
- **illuminate** *(ours)*: screen, camera and voice, with a share link that also carries the transcript and a summary. Mac only. More under [Bug reports and developer hand-off](#bug-reports-and-developer-hand-off).
- **Kommodo** has one cheap paid plan and apps for nearly every platform; free recordings expire after 60 days.
- **Screencastify** is browser-only and popular in schools (Google Classroom).
- **ScreenRec** is one of the few commercial recorders with a Linux app. Its pricing page mixes currencies, so check it there.
- **Airtime** is mainly a camera tool for calls (virtual backgrounds), with a recorder. No free plan.
- **Bubbles** has moved toward a Mac app that keeps a rolling replay of your screen and takes AI meeting notes, rather than Loom-style messages.

## Polished demos and tutorials

Recorders that make the video look good: automatic zoom, smooth cursor, backgrounds, editing.

| Tool | Platforms | Free plan | Paid | Source |
|---|---|---|---|---|
| [Screen Studio](https://screen.studio) | macOS | None | $9 yearly, $29 monthly | [pricing](https://screen.studio/pricing) |
| [CleanShot X](https://cleanshot.com) | macOS 13+ | None | Basic $35 once (includes 1 year of updates); Pro $10 yearly | [pricing](https://cleanshot.com/pricing) |
| [Tella](https://www.tella.com) | macOS, Windows, Chrome, web | 7-day trial | Pro from $13 yearly; Premium from $19 yearly | [pricing](https://www.tella.com/pricing) |
| [Camtasia](https://www.techsmith.com/camtasia/) | macOS 14+, Windows, web | Watermarked exports | From $39/year (Starter) to $599/year (Pro), yearly only; includes Snagit | [pricing](https://www.techsmith.com/camtasia-pricing.html) |
| [Snagit](https://www.techsmith.com/snagit/) | macOS 14+, Windows | Trial | $39/year | [pricing](https://www.techsmith.com/snagit-pricing.html) |
| [Trupeer](https://www.trupeer.ai) | Chrome | 5-min recordings, watermark | Pro $40 yearly / $49 monthly | [pricing](https://www.trupeer.ai/pricing) |
| [Movavi Screen Recorder](https://www.movavi.com/screen-recorder-mac/) | Windows, macOS | Trial, watermark | $44.95/year or $89.95 once | [product page](https://www.movavi.com/screen-recorder-mac/) |

- **Screen Studio** is the reference for good-looking Mac demos (auto-zoom from clicks, cursor smoothing), with share links of up to 30 minutes. Mac only, and monthly billing costs three times the yearly price.
- **CleanShot X** is screenshots, recording, annotation and cloud links in one Mac app, with a one-time purchase option.
- **Tella** records screen and camera on separate tracks so you can change the layout afterwards, with AI editing on credits. The prices on its homepage and pricing page differ; we've used the pricing page.
- **Camtasia** is a full timeline editor with quizzes and SCORM for training. Heavy for a quick message.
- **Trupeer** turns a raw recording into an edited video with an AI voice, plus a written guide.

## Bug reports and developer hand-off

Recordings made for whoever fixes the problem: logs, steps and context, not just video.

| Tool | Platforms | Free plan | Paid | Source |
|---|---|---|---|---|
| [Jam](https://jam.dev) | Browser extension, Mac, iOS | 30 Jams a month, 5-min recordings | Team $14 per creator (yearly) | [pricing](https://jam.dev/pricing) |
| [illuminate](https://illu.mov) *(ours)* | macOS 15+ | Recording with no length or count limit, transcribed on your Mac; bug reports, how-tos and AI-agent prompts; share links for 90 days | Pro $12 monthly or $120/year | [pricing](https://illu.mov/pricing.html) |
| [Bird Eats Bug](https://birdeatsbug.com) (BrowserStack) | Browser extension, web SDK | 15 uploads a month | Starter $50/month for 5 members | [pricing](https://birdeatsbug.com/pricing) |
| [Marker.io](https://marker.io) | Website widget, browser extension | 15-day trial | Starter $39 yearly / $59 monthly (3 seats) | [pricing](https://marker.io/pricing) |
| [BugHerd](https://bugherd.com) | Script tag, browser extension | Trial | Standard $42 yearly / $50 monthly (5 members) | [pricing](https://bugherd.com/pricing) |

- **Jam** captures console and network logs with each recording and files the bug in your tracker. Generous free plan for development teams.
- **illuminate** *(ours)* records your screen, voice and every click on a Mac, transcribes on your Mac, then writes a bug report, a how-to or a prompt for an AI coding agent from the recording, with a screenshot at each click. Recordings stay on your Mac. Sharing is free, including to your own Cloudflare R2 or Vimeo. Pro hosts the video, keeps links indefinitely and adds your own domain. Mac only and new (in beta).
- **Bird Eats Bug** is now part of BrowserStack; its pricing page shows two different prices for the Premium plan.
- **Marker.io** and **BugHerd** are for feedback on websites: pin a comment on the page, with a screenshot or video, straight into your issue tracker.

## Interactive demos and how-to guides

Click-through demos and step-by-step guides instead of (or as well as) video.

| Tool | Platforms | Free plan | Paid | Source |
|---|---|---|---|---|
| [Scribe](https://scribe.com) | Chrome, Edge | 10 guides | Pro Personal $25 yearly / $35 monthly; Pro Team $13 per seat (yearly, 5+) | [pricing](https://scribe.com/pricing) |
| [Guidde](https://www.guidde.com) | Chrome, Edge, desktop | Up to 25 how-to videos | Pro $19 yearly / $29 monthly | [pricing](https://www.guidde.com/pricing) |
| [illuminate](https://illu.mov) *(ours)* | macOS 15+ | Walkthroughs and how-tos from a recording | Product tours on Pro, $12 monthly or $120/year | [pricing](https://illu.mov/pricing.html) |
| [Arcade](https://www.arcade.software) | Chrome, web | 250 one-time credits, watermark | Pro $49 yearly / $59 monthly | [pricing](https://www.arcade.software/pricing) |
| [Supademo](https://supademo.com) | Chrome, web | 5 demos | Scale $38 yearly / $50 monthly per creator | [pricing](https://supademo.com/pricing) |
| [Storylane](https://www.storylane.io) | Chrome, Mac, Windows | 1 published demo | Starter $40 yearly / $50 monthly | [pricing](https://www.storylane.io/pricing) |
| [Navattic](https://www.navattic.com) | Web | 1 demo | Not shown; ask | [pricing](https://www.navattic.com/pricing) |
| [iorad](https://www.iorad.com) | Browser extensions, Mac, Windows | Unlimited public tutorials | Check their site | [pricing](https://www.iorad.com/pricing) |

- **Scribe** turns what you click into a written guide with screenshots. No camera.
- **illuminate** *(ours)* turns a narrated screen recording into a step-by-step walkthrough, with a screenshot at each click, and a written how-to. Mac only. More under [Bug reports and developer hand-off](#bug-reports-and-developer-hand-off).
- **Guidde** makes short how-to videos with an AI voiceover in many languages.
- **Arcade**, **Supademo**, **Storylane** and **Navattic** make interactive, click-through product demos for marketing and sales. Team plans get expensive quickly.

## Sales video

Personalized videos for prospects, with CRM and email integrations.

| Tool | Platforms | Free plan | Paid | Source |
|---|---|---|---|---|
| [Vidyard](https://www.vidyard.com) | Chrome, Edge, Mac, Windows | 5 videos a month, 30 min each | Check their site | [pricing](https://www.vidyard.com/pricing/) |
| [Sendspark](https://www.sendspark.com) | Gmail, Outlook, LinkedIn, CRM integrations | 7-day trial | Solo $39 yearly / $49 monthly (per plan, 1 seat) | [pricing](https://www.sendspark.com/pricing) |
| [Hippo Video](https://www.hippovideo.io) | Extension, Mac, Windows, iOS, Android | Limited | Pro $20 yearly / $30 monthly | [pricing](https://www.hippovideo.io/pricing.html) |
| [Dubb](https://dubb.com) | Chrome, desktop, iOS, Android | 25 videos (SD) | Pro $42 yearly / $59 monthly | [pricing](https://dubb.com/pricing/) |
| [BombBomb](https://bombbomb.com) | iOS, Android, Chrome, Edge, Gmail, Outlook | 14-day trial (card required) | Core $36 yearly / $42 monthly | [pricing](https://bombbomb.com/pricing/) |
| [Bonjoro](https://www.bonjoro.com) | Desktop, iOS, Android | Yes | Starter from $15 yearly | [pricing](https://www.bonjoro.com/pricing) |

## Editors with a recorder

Video editors and hosting platforms that also record your screen.

| Tool | Platforms | Free plan | Paid | Source |
|---|---|---|---|---|
| [Descript](https://www.descript.com) | macOS 14+, Windows 11+, web | 1 media hour a month, 720p | Hobbyist $16 yearly / $24 monthly | [pricing](https://www.descript.com/pricing) |
| [Clipchamp](https://clipchamp.com) | Web, Windows | Unlimited 1080p exports, no watermark | With Microsoft 365 | [pricing](https://clipchamp.com/en/pricing/) |
| [Google Vids](https://workspace.google.com/products/vids/) | Web | Limited, with a Google account | With some Google Workspace plans | [product page](https://workspace.google.com/products/vids/) |
| [Riverside](https://riverside.com) | Web, apps | 2 hours (once), 720p, watermark | Pro $24 yearly / $29 monthly | [pricing](https://riverside.com/pricing) |
| [VEED](https://www.veed.io) | Web | Check their site | Check their site | [pricing](https://www.veed.io/pricing) |
| [Vmaker](https://www.vmaker.com) | Web | 1-minute screen recordings | Starter $18 yearly / $24 monthly | [pricing](https://www.vmaker.com/pricing) |
| [Wistia](https://wistia.com) | Web | 25 GB, 1 user, Wistia branding | Business $79 a month (yearly, per account) | [pricing](https://wistia.com/pricing) |

- **Descript** edits video by editing the transcript, and removes filler words and retakes.
- **Clipchamp**'s free plan has no watermark.
- **Riverside** is mainly for podcasts and interviews; async recording is on its Business plan.

## Meeting recorders

Often listed as Loom alternatives, but they record calls rather than send screen recordings. [Claap](https://www.claap.io) (also records screen and camera; free plan, Pro $32 yearly / $40 monthly, [pricing](https://www.claap.io/pricing)), [tl;dv](https://tldv.io) (Pro €18 yearly / €29 monthly, [pricing](https://tldv.io/pricing/)), [Grain](https://grain.com).

## Discontinued

- **Dropbox Capture**: shut down on 24 March 2025 ([Dropbox](https://help.dropbox.com/installs/dropbox-capture-end-of-support)).

## How this list is made

- Each price comes from the tool's own pricing page on the date at the top. Where a page didn't show a price, or showed two different ones, the table says so or says "check their site" rather than guessing.
- Open-source status, licenses and activity come from each project's repository. Projects with no release or commit for about two years are listed as no longer maintained.
- The notes stick to what each product says it does and what its plans include. We haven't run benchmarks.
- We include a tool if people use it in place of Loom: recording the screen, usually with a camera, to share with someone else.

## Contributing

Corrections and additions are welcome, including for illuminate. Open an issue or a pull request with:

- the tool's name and link;
- what's wrong or missing;
- a link to the tool's own page that shows it (its pricing page for prices).

New tools should be actively maintained and used as a Loom alternative. Please don't add affiliate links.

## License

[MIT](LICENSE)

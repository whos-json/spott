# SPOTT

**S**ignals · **P**atterns · **O**pportunities · **T**rends · **T**racking

SPOTT is a live radar for things worth building. It pulls the past week of posts from Reddit, Hacker News and GitHub, picks out the moments where people describe a problem ("is there an app for…", "I wish there was…", "I'd pay for…"), shows what is spiking, and can turn what it finds into 50 concrete product, business and SaaS ideas.

No install, no build step and no API keys for the feed. Open the page and it starts gathering.

![SPOTT showing the Problems tab in light mode: hot terms with spike ratios above a grid of problem cards from GitHub feature requests and Hacker News comments](docs/screenshots/feed-light.png)

## Quick start

Open `index.html` in a browser. That is all.

To serve it locally instead (handy for testing on another device on your network):

```sh
python -m http.server 8000
# then open http://localhost:8000
```

Hacker News and GitHub arrive within a few seconds. Reddit fills in over the next 30 to 50 seconds when it has to go through the mirror (see [Sources](#sources)). Cards appear as each source lands.

## What it does

- **Sorts every post into Problems, Ideas or Trending.** Problems are posts and comments where someone states a need; Ideas are launches, Show HN posts and new repositories; everything else is Trending.
- **Shows what is spiking.** Each card carries a heat bar, its engagement per hour, and a Spiking or Rising badge. A "Hot this week" strip lists the most-mentioned terms with their volume, and highlights terms whose mentions jumped in the last 24 hours (for example `tired 6 ↑2.3×`).
- **Generates 50 ideas.** The yellow button reads the posts you are looking at and returns 50 SaaS, product and business ideas, each with the problem, customer, revenue model, smallest MVP and links to the posts it came from.
- **Lets you narrow and keep.** Filter by tab, source, keyword or hot term; bookmark posts into Saved; edit the Reddit watch list.

<table>
  <tr>
    <td width="68%"><img src="docs/screenshots/feed-dark.png" alt="SPOTT in dark mode on the Ideas tab, showing new GitHub repositories and spiking hot terms"></td>
    <td width="32%"><img src="docs/screenshots/widget-light.png" alt="SPOTT at a 400px widget width in light mode, with the floating tab bar at the bottom"></td>
  </tr>
  <tr>
    <td align="center">Dark mode follows your system setting</td>
    <td align="center">Works down to widget width</td>
  </tr>
</table>

## Sources

| Source | What SPOTT pulls | Needs a key |
| --- | --- | --- |
| **Reddit** | A site-wide search for problem phrases, plus the top posts of a 25-subreddit watch list covering startups and indie makers as well as everyday trades and professions (accounting, teaching, nursing, real estate, construction, restaurants and more). | No |
| **Hacker News** | Front page, Ask HN and Show HN from the past week, plus comments that contain a problem phrase. | No |
| **GitHub** | Repositories created this week, by stars, and the most-reacted open feature requests. | No |

**When Reddit is blocked.** Some networks get a 403 from reddit.com. SPOTT then reads the watch list through the [Arctic Shift](https://arctic-shift.photon-reddit.com) mirror instead. The mirror cannot search all of Reddit and records scores when a post is first archived, so Reddit scores run low; the status line says when this is happening. The site-wide search only runs when Reddit itself is reachable.

**Not yet included.** Lobsters, Product Hunt and Google Trends respond without CORS headers, so a web page is not allowed to read them. They are planned for the desktop build, which is not bound by CORS.

## How the signals are scored

- **Heat.** Each group (Reddit posts, HN stories, HN comments, GitHub repositories, GitHub feature requests) is ranked on its own by age-damped engagement, `(points + 2 × comments) / √(hours + 2)`. A post's heat is its percentile within its group, so a 50-point HN story and a 5,000-upvote Reddit post can sit side by side.
- **Spiking and Rising.** Spiking is the top 3% of its group; Rising is the top 10%.
- **Engagement per hour.** `(points + comments) / hours since posted`, shown on every card that has engagement.
- **Hot terms.** Volume is the number of posts mentioning a word this week. The spike ratio compares that word's share of the last 24 hours of posts with its share of the whole week; terms at 1.5× or more with at least two posts today are highlighted.
- **Problem detection** is phrase matching (`is there a tool`, `I'd pay for`, `alternative to`, `tired of`…), with source hints taking priority: r/SomebodyMakeThis posts and feature requests are always problems, Show HN posts and new repositories are always ideas.

## Generating ideas

Press **50 ideas** and paste an [Anthropic API key](https://console.anthropic.com) when asked. SPOTT sends the top 200 posts currently shown, numbered, to Claude Opus 5.5 with a fixed JSON schema, streams the reply with a live count, and saves the result in the Generated tab. Use the tabs, sources and search box first to steer which posts it reads.

- The key is held in memory and in this window's session storage only. It is sent only to `api.anthropic.com` and is gone when you close the window.
- Usage is billed to your own Anthropic account.
- If a run fails or returns nothing, your previous ideas are kept.

## Privacy

SPOTT has no server and no analytics. The page talks to:

- the three data sources above (and the Arctic Shift mirror when needed),
- `avatars.githubusercontent.com` for GitHub avatars,
- Google Fonts for the Manrope typeface (the page falls back to your system font if it is unreachable),
- and, only when you generate ideas, `cdn.jsdelivr.net` for the Anthropic SDK and `api.anthropic.com`.

Saved posts, generated ideas and your watch list stay in your browser's local storage.

## Project layout

```
index.html     markup and the bottom tab bar
styles.css     design tokens (light and dark), layout and motion
app.js         sources, scoring, rendering and idea generation
docs/          screenshots
```

`app.js` carries assert-based self-checks for the classifier, text cleaning, the hot-term maths, the watch-list parser and the idea prompt. They run on every load; any failure shows in the browser console.

## Roadmap

- Package as a desktop widget that launches at startup.
- Add Lobsters, Product Hunt and Google Trends in the desktop build.
- Keep weekly snapshots so spikes can be compared against earlier weeks, not just the last 24 hours.

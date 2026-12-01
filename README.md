# SPOTT

**S**ignals · **P**atterns · **O**pportunities · **T**rends · **T**racking

A live feed of what people are talking about and the problems they want solved, pulled from Reddit, Hacker News and GitHub. Open `index.html` in a browser: no install, no build, no API keys for the feed.

## What it shows

- **Problems, ideas and trends.** Every post is tagged by its source and wording, ranked by age-damped engagement within its source.
- **Spike indicators.** Per-post heat bar, engagement per hour and Spiking / Rising badges; a hot-terms strip with mention volume this week and a 24-hour spike ratio.
- **Generate 50 ideas.** Turns the posts currently shown into SaaS, product and business ideas, each citing its source posts. Uses the Anthropic API with your own key, kept in the window's session storage and sent only to api.anthropic.com.
- Save posts, filter by type, source, keyword or hot term.

## Where signals come from

| Source | What is pulled |
| --- | --- |
| Reddit | Site-wide search for problem phrases ("is there an app", "I wish there was", "I'd pay for"...) plus a watch list of subreddits. When reddit.com blocks the network, the watch list is read through the Arctic Shift mirror. |
| Hacker News | Front page, Ask HN, Show HN, and comments containing problem phrases. |
| GitHub | New repositories by stars, and the most-reacted open feature requests. |

Lobsters, Product Hunt and Google Trends answer without CORS headers, so a plain browser page cannot read them; they are candidates for the desktop build.

## Files

- `index.html` – markup
- `styles.css` – design tokens (light and dark), layout and motion
- `app.js` – sources, scoring, rendering and idea generation, with assert-based self-checks

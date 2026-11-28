# Daily report job

Every morning a scheduled Claude session researches the day's games and odds, then rewrites
`public/data/daily.json`. Pushing to `claude/project-thread-n3nqo0` makes Vercel redeploy, and the
site shows the report at the top of the Games page. If the file's `date` is more than 2.5 days old
the site hides the report and curated picks, so a missed day fails safe.

The site only helps people pick and track. It never places bets. The goal is honest, realistic
picks that make money over time, not exciting ones.

## Steps

1. `git fetch origin claude/project-thread-n3nqo0 && git checkout claude/project-thread-n3nqo0 && git pull`.
2. Find today's slate (Eastern time) for NFL, college football, NBA and NHL. Use free public pages
   via web search and web fetch: ESPN scoreboards and injury pages, Covers, Action Network, VSiN,
   team beat reporters, and weather for outdoor football games. The ESPN JSON API is blocked from
   the cloud, so read pages instead.
3. Get current lines from at least two books (DraftKings, FanDuel, and a consensus page). Note line
   moves since open when a page shows them.
4. Pick at most 5 bets for `report.picks`. Fewer is fine. If nothing is worth it, leave it empty
   and say so in the summary. Every pick needs real, checkable reasons (`up`) and at least one honest
   risk (`down`).
5. Write `public/data/daily.json` (format below), validate it with
   `node -e "JSON.parse(require('fs').readFileSync('public/data/daily.json'))"`, commit with the
   message `Daily report <date>`, and push with `git push -u origin claude/project-thread-n3nqo0`.

## Honest chances (must follow)

- `est` is the chance the bet wins, in percent. Break-even at -110 is 52.4%.
- Spreads and moneyline sides: at most 57. Totals: at most 56. Player props: at most break-even + 8.
  The site clamps to these anyway, so higher numbers only look wrong.
- Grade = est minus break-even: 5+ is A, 2.5+ is B, 1+ is C, 0+ is D, below 0 is F. Most real edges
  are B or C. An A should be rare, about one a week.
- Do not pick a side just because it is the favorite. Heavy favorites (-250 and shorter) rarely
  have value. Never suggest big parlays; mention in `avoid` when the slate tempts people into them.
- Reasons must be facts from today's research (injuries, rest, weather, matchup numbers, line
  moves, recent form), written in plain words someone new to betting understands.

## Format

```json
{
  "date": "YYYY-MM-DD",
  "updated": "ISO time",
  "label": "Saturday, Nov 28",
  "report": {
    "headline": "Short title, under 45 characters",
    "summary": "Two plain sentences on the slate and where the value is.",
    "slate": ["14 NBA games", "60 college football games"],
    "picks": [
      {
        "game": "NBA:BOS@NY",
        "label": "NBA · Celtics at Knicks",
        "kind": "spread | total | prop",
        "pick": "Knicks -3.5",
        "est": 55,
        "odds": -110,
        "book": "DraftKings",
        "up": ["Reason it could hit", "Another reason"],
        "down": ["Honest risk"]
      }
    ],
    "avoid": ["Things to stay away from today and why"],
    "watch": ["Late news to check before betting"],
    "note": "Optional closing line"
  },
  "games": [{ "key": "NBA:BOS@NY", "id": "bos-ny", "note": "One line of context", "books": [{ "book": "DraftKings", "spread": "NY -3.5", "ml": "NY -160 / BOS +135", "total": "221.5" }] }],
  "picks": [{ "game": "NBA:BOS@NY", "pick": "Knicks -3.5", "est": 55, "odds": -110, "book": "DraftKings", "why": "One or two sentences" }],
  "props": [{ "game": "NBA:BOS@NY", "player": "Jalen Brunson", "lean": "over", "line": 26.5, "stat": "points", "est": 58, "odds": -115, "why": "Short reason" }],
  "news": [{ "league": "NBA", "head": "Headline", "body": "One or two sentences", "url": "https://...", "src": "ESPN", "img": "https://... (the story's main picture, from its og:image tag)" }],
  "players": { "Jalen Brunson": { "why": "One line on form or matchup" } }
}
```

Game keys are `LEAGUE:AWAY@HOME` with ESPN team abbreviations. League is `NFL`, `NBA`, `NHL`, or
`COLLEGE` for college football (for example `COLLEGE:MICH@OSU`, `NFL:KC@BUF`, `NBA:LAL@GS`).
`picks` holds the best side or total per game shown on game pages; `report.picks` is the short list
of the day's best bets. Keep 6 to 10 `news` items with real links. Give each one an `img`: the story page's main picture (its `og:image`). If a story has none, leave `img` empty and the site shows the league logo.

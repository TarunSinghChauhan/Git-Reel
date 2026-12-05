# Git Reel

Your GitHub year as a story, with a soundtrack built from your commit calendar.

Type a username. You get a short story of the year (commits, streak, best month, best day, stars, languages), a track generated from your weekly commits, and a downloadable share card with your real contribution graph.

If you like it, [star the repo](https://github.com/TarunSinghChauhan/Git-Reel).

Built by [Tarun](https://tarunchauhan.vercel.app/) · [GitHub](https://github.com/TarunSinghChauhan) · [LinkedIn](https://www.linkedin.com/in/tarunchauhanml/)

## Run it

It is one static file. Open `index.html` in a browser, or serve the folder:

```
npx serve .
```

Deep link: `index.html?u=username` pre-fills the username.

## Data sources

- Contribution calendar: `github-contributions-api.jogruber.de` (public, no token)
- Profile and repos: GitHub REST API (unauthenticated, 60 requests per hour per IP)

For heavy traffic, move the calendar call to a serverless function using the GitHub GraphQL API with a token.

## Notes

- Public contributions only, unless the profile shows private ones.
- Music is generated in the browser with the Web Audio API. Nothing is uploaded.

# Filipino Institute — Week 4: Facebook Profile–Like Structure

A **classroom demo for students** at Filipino Institute. This Week 4 exercise rebuilds the visual structure of a social-media profile page with semantic HTML and SCSS. It is a teaching example intended for students to inspect, modify and rebuild on their own.

## What's in this repo

- `index.html` — the profile page structure: a top navigation bar, a cover photo, a profile photo/name header, and a two-column body with an `aside` of stacked "Intro" cards and an `article` feed containing a "What's on your mind?" composer and sample posts.
- `css/style.scss` — the SCSS source for the stylesheet.
- `css/style.css` — the compiled CSS that `index.html` actually loads, committed so the page works without a build step.
- `css/style.css.map` — source map connecting the compiled CSS back to the SCSS source.

Images are placeholders served from `via.placeholder.com`, so they need an internet connection to render.

## Run it locally

Open `index.html` in a browser, or serve the folder with a static server:

```
python -m http.server 8000
```

Then visit `http://localhost:8000/`. To change the styles, edit `css/style.scss` and recompile it to `css/style.css` with any Sass compiler, for example `sass css/style.scss css/style.css`.

## Links

- Repository: https://github.com/lazean214/filipino-institute-quiz
- Live demo: https://lazean214.github.io/filipino-institute-quiz/

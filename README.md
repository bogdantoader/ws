# btoader.com

Hugo website, with a customised copy of the [XMin](https://xmin.yihui.org) theme
(in `themes/hugo-xmin`).

## Develop

    hugo server

This starts a local server at http://localhost:1313. Add `-D` to also show
draft pages, which are left out of the published site.

## Publish

Commit and push to `master`. The site is hosted on Cloudflare, and
https://btoader.com updates by itself shortly after a push.

## Where things are

- `content`: the pages. The homepage is `_index.md`, its images are in `img`.
- `static`: files published as they are: CV, papers, and talks.
- `static/talks/26ccpem`: reveal.js slides. Edit `slides.md` and `custom.css`, and see
  `movies_encoding.txt` for how to encode videos.
- `themes/hugo-xmin/static/css/icons.css`: the icons in use, and how to add one.

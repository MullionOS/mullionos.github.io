# mullion.eu

The website of [Mullion](https://github.com/MullionOS/mullion), served by
GitHub Pages at <https://mullion.eu>; `mullionos.github.io` redirects there.
The `CNAME` file is what names the domain, so it has to stay.

It is one static page - `index.html` and `style.css` - with its pictures in
`img/` and one font in `fonts/`. There is no build step, no JavaScript, no
analytics, no cookies, and nothing is loaded from any other site. Keep it
that way: anything the page needs is a file in this repository.

Describes release: v2026.12.8

That line is what the page's text was last checked against. It covers only
what a release contains, not what is still on Mullion's `dev` branch.

To preview it locally:

```sh
python3 -m http.server 8000
```

and open <http://localhost:8000>.

## What is in it

- `img/` - screenshots of Mullion running, from the main repository's
  `docs/screenshots`, some cropped to the program's window, and Mullion's
  emblem. Pictures of other people's programs running on Mullion are
  documentation of compatibility; no Microsoft artwork, icons, fonts or
  binaries are in this repository.
- `fonts/mullion-serif-bold.woff2` - a subset of Liberation Serif Bold,
  renamed as its licence asks; see `fonts/README.txt` and
  `fonts/LICENSE-Liberation.txt`.

The page's text and stylesheet are released under the same
[MIT licence](https://github.com/MullionOS/mullion/blob/main/LICENSE) as
Mullion itself.

Microsoft and Windows are trademarks of Microsoft Corporation. Mullion is an
independent project and is not affiliated with, endorsed by or sponsored by
Microsoft.

# Academic website

A small [Jekyll](https://jekyllrb.com/) site that GitHub Pages builds on its own. The design takes
inspiration from [al-folio](https://github.com/alshedivat/al-folio).

## What to edit

| To change | Edit |
| --- | --- |
| Bio | `index.md` |
| Position, email, photo, profile links | `_config.yml` (restart the preview afterwards) |
| News, education, awards | `_data/news.yml`, `_data/education.yml`, `_data/awards.yml` |
| Research summaries | `research.md` |
| Papers | `_data/publications.yml` |
| Courses, lecture notes | `_data/teaching.yml`, PDFs in `assets/notes/` (see below) |
| Travel, talks, service | `_data/travel.yml`, `_data/talks.yml`, `_data/service.yml` |
| Puzzles | `puzzles.md` |
| Gallery images | `assets/img/gallery/` (see below) |
| Menu | `_data/navigation.yml` |
| Colors and fonts | top of `assets/css/main.css` |

In the `.yml` files, copy an existing entry to add a new one, keep the indentation, and put quotes
around any text that contains a colon followed by a space.

To change your photo, replace `assets/img/profile.jpg`. It is shown as a square.

To change a research image, save the new one in `assets/img/` and, in `research.md`, change the `image` path,
`width`, `height` (in pixels) and `alt` description on the `banner.html` line under that heading. Images fill the text width and are never
cropped, and need their own light background to be readable in dark mode.

## Lecture notes

Save the PDF in `assets/notes/` with a lowercase name and dashes, such as `math-315-spring-2027-notes.pdf`.
Then, in `_data/teaching.yml`, add a link to that course (copy the MATH 221 entry):

```yaml
      links:
        - name: Lecture notes
          file: math-315-spring-2027-notes.pdf
          note: Converted from my handwritten notes with AI assistance; reviewed, but may contain errors.
```

The `note` line is optional: it shows as a tooltip when the mouse rests on the link.

Links appear in the order listed. A link to a web page uses `url:` with the full address instead of `file:`.
GitHub rejects files over 100 MB; a few MB is typical for compiled notes.

## Gallery

The Gallery page shows 4 images, in a 2 × 2 grid, from `assets/img/gallery/`, picked at random on every visit. To change
them, add or delete images in that folder. There is no list to update: every `.jpg`, `.jpeg`, `.png`, `.webp`, `.avif`, `.gif` or `.svg` file in the folder is
included automatically.

- Every image is displayed at the same size (squares about 288 pixels wide on a computer, smaller on a
  phone), whatever its pixel dimensions. Images that aren't square are cropped to a square from the center.
- Images are not shrunk for you: visitors download the file as it is, and clicking an image opens it at
  full size. A photo straight from a phone can be several MB, so resize it to about 1000 × 1000 pixels
  (under 300 KB) first.
- Name files descriptively with dashes, such as `lake-lanier-sunset.jpg`. The name, with dashes turned
  into spaces, is the description read aloud by screen readers.
- To show a different number than 4, change `show = 4` near the top of `gallery.md`. The grid stays 2
  columns wide.

## Math

TeX works on any page with `math: true` between the `---` lines at the top, as in `puzzles.md`. Use
`$$n_1$$` inside a sentence. For a displayed equation, put `$$ ... $$` on its own line with a blank line
above and below. Single dollar signs are not treated as math. Write `{ {` with a
space if your TeX has two opening braces in a row, because Jekyll reserves `{{`.

To add a puzzle, copy an existing one in `puzzles.md` and change the `number` and `difficulty`.

## Preview on Windows

Run once, in PowerShell:

1. `winget install --id RubyInstallerTeam.RubyWithDevKit.3.3 --exact`
2. Close PowerShell, open a new window, and check that `ruby -v` prints 3.3.
3. `gem install bundler`
4. In this folder: `bundle install`

Then, each time you want a preview, run `bundle exec jekyll serve` in this folder and open
<http://localhost:4000>. Saved edits appear when you refresh the page. Press Ctrl+C to stop.

## Publish

1. On GitHub, create an empty public repository named `<your-username>.github.io`.
2. Git needs a name and email, and both are public in the commit history. To keep your address
   private, use the `noreply` address from GitHub > Settings > Emails.
3. In this folder:

   ```powershell
   git init -b main
   git config user.name "Your Name"
   git config user.email "your-noreply-address"
   git add .
   git commit -m "Create academic website"
   git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
   git push -u origin main
   ```

4. Under Settings > Pages, check that the source is "Deploy from a branch", with `main` and `/ (root)`.

The site appears at `https://<your-username>.github.io` after a minute or two. Later pushes to `main`
update it automatically.

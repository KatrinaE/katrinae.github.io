# katrinaeg.com

A plain HTML and CSS website. There is no build step or site generator: edit
the files here directly. Do not regenerate the site from Pelican.

This folder is the published site, so anything in it may be public. Don't put
private notes here.

## Rules

- **Never rename, move or delete a published page, feed or image.** Existing
  URLs must keep working, including old category, tag and month pages that
  nothing links to and images in `theme/`. Some file names don't match their
  post titles (e.g. `lc-7-valid-palindrome.html`). Leave them.
- Don't change the wording of existing posts unless asked.
- Use root-relative links, such as `/images/photo.png`.
- All styles go in `style.css`. Avoid adding JavaScript.
- Only pages with equations load MathJax. Copy the two `<script>` tags from
  the `<head>` of `simulated-annealing.html`. On those pages, write a literal
  dollar sign in text as `\$`.

## Where things are

- Posts: `*.html` in this folder. Other pages: `pages/`.
- `_template.html`: the starting point for new pages. Page content goes between
  `<!-- content starts -->` and `<!-- content ends -->`. Everything outside
  those comments is the shared layout.
- Images: `images/`.
- Site icon: `favicon.svg`, `favicon.ico` and `apple-touch-icon.png`. If you
  change one, update all three to match. Every page links to them, including
  redirects.
- Redirects: `archives.html` and `pages/about-me.html` send visitors to the
  homepage. Keep them so old links still work. They do not use the shared layout.

## Adding a post

Copy the format of the newest entry in each file. Put new entries first.

1. Copy `_template.html` to `/your-post-name.html`. Replace the sample title,
   date and text. Keep the `<title>` the same as other pages unless asked.
   Escape `<`, `>` and `&` in code blocks.
2. Add the post to:
   - `index.html`
   - `author/katrina-ellison-geltman.html` (only its article list
     matches `index.html`)
   - `posts/YYYY/MM/index.html`. For a new month, create it from
     `_template.html` and copy the content format from another month's page.
   - `category/<category>.html`. Use `misc` unless told otherwise. Add any new
     category to `categories.html`.
3. Increase the post count in `authors.html`.
4. If the post has tags, add it to each `tag/<tag>.html`. Add any new tag to
   `tags.html`. Some tag pages also contain a list of tags with post counts.
   Find every copy of a tag's count with
   `grep -rnF '/tag/TAG.html' tag/ tags.html` and update them all.
5. Add the post to **every** feed below. Subscribers may be using any of them.
   - `feeds/all.atom.xml`
   - `feeds/all-en.atom.xml`
   - `feeds/katrina-ellison-geltman.atom.xml`
   - `feeds/katrina-ellison-geltman.rss.xml` (RSS, so its format is different)
   - the category's feed, such as `feeds/misc.atom.xml` or
     `feeds/hacker-school.atom.xml`. For a new category, create
     `feeds/<category>.atom.xml`.

   In each feed:
   - Copy the newest entry's structure, with the new title, link, dates,
     summary, content and categories. Include the category and any tags.
   - Escape the post's HTML the same way existing entries do. Atom entries
     contain a summary and the full post. RSS items contain only a summary.
   - Use `tag:None,YYYY-MM-DD:/your-post-name.html` as the ID. Never change an
     existing ID, or old posts may show up as new for subscribers.
   - Update the date at the top: `<updated>` in Atom, `<lastBuildDate>` in RSS.

   `feeds/review.atom.xml` and `feeds/test.atom.xml` are from old test
   categories. Keep them, but only add posts in those categories.

## Editing a post

If you change a post's title or text, update its feed entries too, but keep
their IDs. If the title changes, also update it everywhere the post is listed:
`grep -rlF '/post-name.html' --include='*.html' .`

## Changing the menu, sidebar or footer

The shared layout is repeated in every HTML file except redirects. Make the
same exact find-and-replace in all of them, including `_template.html` and
`tag/.html.html` (a hidden file). The menu appears twice in each file, as
`wide-nav` and `phone-nav`. Don't change anything between the content comments.
Afterwards, check that every file was updated and review `git diff --stat`.

## Before finishing

1. Run `xmllint --noout feeds/*.xml`.
2. Preview with `python3 -m http.server 8000 --bind 127.0.0.1` at
   http://localhost:8000. Check changed pages at desktop and phone widths, and
   make sure new links and images work.
3. Run `git status` and `git diff --stat` to check for unexpected changes,
   especially deleted or renamed files.

Don't push unless asked: pushing to `master` may publish the site.

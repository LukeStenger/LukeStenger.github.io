# lukestenger.github.io

A Jekyll blog. GitHub Pages builds it on every push to the default branch, so there is no build step to run.

## Publish an essay

Open <https://lukestenger.github.io/write/>, sign in with GitHub, and press New entry. Save puts it on the site in a minute or two. Turn off "Show on the site" to keep it as a draft.

**Footnotes:** type `((note: Smith, p. 12))` in the middle of a sentence. It becomes a numbered note at the end.

The writing page is Pages CMS. `.pages.yml` tells it which boxes to show. Drafts don't appear on the site, but anyone can read them on GitHub while this repo is public.

## Publish by hand

1. Add a file to `_posts/` named `YYYY-MM-DD-the-title.md`. The part after the date becomes the address.
2. Copy the top of `_drafts/template.md` into it and fill it in.
3. Commit and push. Run `git pull` first if you have posted from the writing page.

`topic` is one of `philosophy`, `technology`, `world` or `life`. A new topic also needs adding to `.pages.yml`.

Files in `_drafts/` don't appear on the site, but anyone can read them on GitHub while this repo is public.

## Change things

- Home page picture: the `banner` line in `index.html` (choices are in `_data/banners.yml`)
- Name and tagline: `_config.yml`
- Topics: `_data/topics.yml`, plus one page per topic (copy `life.html`) and two pictures in `assets/paintings/` (`life.jpg` and `life-panel.jpg`, say)
- Colours and type: the top of `assets/style.css`

## Preview locally

    bundle install
    bundle exec jekyll serve --drafts --unpublished --livereload

In VS Code, Cmd+Shift+B does the second one. The page refreshes each time you save.

## Pictures

An essay is headed by its topic's painting. To use a different picture, add `image: /assets/your-picture.jpg` and `image_alt: What it shows` to the top of the post.

All the paintings are public domain, from these Wikimedia Commons files:

- Banner, garden: Bellini,Giovanni - Agony in the Garden - National Gallery.jpg
- Banner, wilderness: Christ in the Wilderness - Ivan Kramskoy - Google Cultural Institute.jpg
- Banner, resurrection: Matthias Grünewald - Resurrection.jpg
- Banner, galilee: Jacopo Tintoretto - Christ at the Sea of Galilee - WGA22616.jpg
- Banner, transfiguration: Giovanni Bellini - Transfiguration of Christ - edited.jpg
- Banner, creation-clean: Giovanni di Paolo (Giovanni di Paolo di Grazia) (Italian, Udine 1487–1564 Rome) - The Creation of the World and the Expulsion from Paradise - Google Art Project digitally repaired.jpg
- Banner, vision: Giovanni di paolo, paradiso 62 visione.jpg
- Banner, sun: Giovanni di paolo, paradiso 19 sfera del sole.jpg
- Banner, eagle: Giovanni di Paolo (1444-50) Paradiso 34, Dante and Beatrice before the eagle of Justice. British Library.jpg
- Banner, heaven: Francesco Botticini - The Assumption of the Virgin.jpg
- Banner, ascent: Hieronymus Bosch 013 (cropped).jpg
- Banner, samaritan: 1895 Redon Christus und Samariterin anagoria.JPG
- Banner, creation: The Creation of the World and the Expulsion from Paradise MET DT707.jpg
- Banner, sunrise: Albrecht Altdorfer - The Resurrection of Christ - Google Art Project.jpg
- Banner, tabor: Raphaël, La Transfiguration, 1518–1520, huile sur bois, 405 × 278 cm, Musées du Vatican, Pinacothèque, inv. 4.jpg
- Philosophy: Jacopo Tintoretto - Christ before Pilate - WGA22514.jpg
- Technology: William Blake Ezekiel's Vision ca 1803-5 Boston Museum.jpg
- The world: Sangelico, cristo deriso 1440-1441.jpg (Fra Angelico)
- Life: Angelico, noli me tangere.jpg (Fra Angelico)

# techne.ncf.edu

The Techne website, published with GitHub Pages (Jekyll). GitHub rebuilds the site on every push to `main`.

## Editing the text

Edit the Markdown file for the page:

| Page | File |
|---|---|
| Overview | `index.md` |
| Philosophy | `philosophy.md` |
| Internships | `internships.md` |
| Final Projects | `projects.md` |
| Demo Day | `demo-day.md` |
| Faculty | `faculty.md` |

The block between the `---` lines at the top of each file sets the page title and the "Continue Exploring" links. Everything below it is the page text.

A line such as `{: .motto}` styles the paragraph or list directly above it. Leave it in place.

A photo is one line:

    {% include photo.html file="demo-day-room.jpg" alt="Description for screen readers" caption="Optional caption" %}

Image files live in `assets/img/`. Photos are assumed to be 1600 by 1066; for any other size add `width=` and `height=`.

An expandable section (a one-line title with a plus sign that opens the text) looks like this. Keep the blank lines:

    <details markdown="1">
    <summary>Title shown on the line</summary>

    Text shown when the line is clicked.

    </details>

## Everything else

- `_layouts/default.html`: the header, title card and footer shared by every page.
- `_config.yml`: the site name and the header links.
- `assets/css/site.css`: the styles.

## Artwork

The Odysseus and the Sirens images are public domain files from Wikimedia Commons:

- [Waterhouse, Ulysses and the Sirens](https://commons.wikimedia.org/wiki/File:John_William_Waterhouse_-_Ulysses_and_the_Sirens_-_Google_Art_Project.jpg)
- [The Siren Vase](https://commons.wikimedia.org/wiki/File:Odysseus_Sirens_BM_E440_n2.jpg)
- [Dougga mosaic](https://commons.wikimedia.org/wiki/File:Mosa%C3%AFque_d%27Ulysse_et_les_sir%C3%A8nes.jpg)

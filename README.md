# How to edit this website

The site is at https://ranjkunn.github.io. Each page is a plain text file here, and the home page is `index.md`.

## Change a page

1. Click the file, for example `publications.md`.
2. Click the pencil icon at the top right.
3. Change the text, then click **Commit changes** twice.

The site updates by itself in a few minutes. If something goes wrong, open the file and click **History**: every earlier version is kept there.

Leave the lines between the two `---` at the top of each file as they are, and the line in `index.md` that starts with `{%` (it shows the animation).

## Add a line

The easiest way is to copy an existing line, paste it, and change the words.

**A paper** (`publications.md`): add it above the newest paper. Start with `1.` every time; the site does the numbering.

    1. A. Author, **K. Ranjith**. [Title of the paper](https://doi.org/10.1000/example). *Journal Name, 12, 345, 2027.*

**A talk** (`presentations.md`): the same, at the top of the list.

    1. **Ranjith Kunnath**, Name of the conference, City, March 2027.

**A student or postdoc** (`index.md`, under "Research group"): start the second line with two spaces.

    - **Name**, Ph.D. candidate since January 2027
      *M.Sc. Mathematics from Some University.*

**A course** (`teaching.md`): the same, or add the semester to an existing course.

**An honour** (`honours.md`) or a degree (`education.md`): leave an empty line before and after it.

    June 2027 to July 2027
    : Visiting Professor, Some University, Country

**A problem set** (`numerical-methods.md` or `pdes-for-engineers.md`): in Google Drive, share the PDF with "Anyone with the link", copy its link and paste it here.

    - [Problem Set 8](paste the link here)

**A project** (`projects.md`): copy a whole block of lines that start with `>`, and leave an empty line between blocks.

## The marks used in the text

| You type | You get |
|---|---|
| `**words**` | bold |
| `*words*` | italic (grey in lists) |
| `[words](address)` | a link |
| `## words` | a section heading |
| `> words` | text in a box |

An empty line starts a new paragraph.

## Change the menu

Open the folder `_data`, then `menu.yml`. Each line is one menu item, in the order shown. Add, remove or move a line, and the menu changes on every page, including the rupture explorer.

## Add a new page

Click **Add file**, then **Create new file**. Name it, for example, `news.md`, and start it like this:

    ---
    title: "News"
    ---

    ## News

    Your text.

Its address will be https://ranjkunn.github.io/news.html. To show it in the menu, add the line `News: news.html` to `menu.yml`.

## Files to leave alone

- `explorer.html` is the rupture explorer, and `embed_test.html` is a test page for its animation.
- `_layouts`, `_includes` and `_config.yml` hold the design. Your name and department at the top of every page are in `_includes/header.html`.

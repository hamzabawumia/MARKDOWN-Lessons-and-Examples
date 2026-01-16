# MkDocs Basics (Developer-Friendly Guide)

## 1. What MkDocs Is (Mental Model)

**MkDocs** is a static site generator for Markdown.

Think of it as:

- Django templates — but already done for you
- `README.md` — but at scale
- Sphinx — but much simpler

You write Markdown → MkDocs builds a static documentation site.

---

## 2. Installation

Create a virtual environment (recommended):

```bash
python -m venv venv
source venv/bin/activate


Install MkDocs:

pip install mkdocs


(Optional but recommended theme):

pip install mkdocs-material


Check installation:

mkdocs --version


3. Create a New MkDocs Project
mkdocs new my-docs
cd my-docs


This creates:

my-docs/
├── docs/
│   └── index.md
└── mkdocs.yml

4. Key Files Explained
4.1 mkdocs.yml (Project Config)

This is similar to:

settings.py in Django

hooks.py in Frappe

Example default configuration:

site_name: My Docs

4.2 docs/ (Your Content)

Everything inside docs/ becomes part of the site.

docs/
├── index.md
├── installation.md
├── usage.md

5. Running the Development Server
mkdocs serve


Output:

Serving on http://127.0.0.1:8000/


Auto-reloads on file change

Exactly like django runserver

6. Writing Pages (Markdown Basics)
Headers
# Page Title
## Section
### Subsection

Links Between Pages
[Installation Guide](installation.md)

Link to a Section
[Jump to Usage](usage.md#basic-usage)


Headers automatically generate anchors.

7. Navigation (Very Important)

By default, MkDocs orders pages alphabetically.
You should explicitly define navigation.

Example mkdocs.yml
site_name: My Docs

nav:
  - Home: index.md
  - Getting Started:
      - Installation: installation.md
      - Usage: usage.md


This creates:

Sidebar navigation

Logical chapter structure

8. Using Material for MkDocs (Highly Recommended)

Update mkdocs.yml:

site_name: My Docs

theme:
  name: material


Run again:

mkdocs serve


You now get:

Search

Responsive layout

Better typography

Optional dark mode

9. Internal Structure for a “Book”

Recommended layout:

docs/
├── index.md
├── part1/
│   ├── introduction.md
│   └── concepts.md
├── part2/
│   ├── setup.md
│   └── advanced.md


Navigation configuration:

nav:
  - Home: index.md
  - Part 1:
      - Introduction: part1/introduction.md
      - Concepts: part1/concepts.md
  - Part 2:
      - Setup: part2/setup.md
      - Advanced: part2/advanced.md

10. Markdown Features You’ll Use Often
Code Blocks
def hello():
    print("Hello MkDocs")

Tables
| Feature  | Supported |
|----------|-----------|
| Markdown | Yes       |
| Search   | Yes       |

Images

Folder structure:

docs/
└── images/
    └── diagram.png


Usage:

![Diagram](images/diagram.png)

11. Build the Static Site
mkdocs build


Creates:

site/
├── index.html
├── installation/
└── usage/


This folder can be:

Hosted on GitHub Pages

Served via Nginx

Embedded in Django or Frappe

12. Deploy to GitHub Pages (Quick)
mkdocs gh-deploy


This:

Builds the site

Pushes to the gh-pages branch

Works instantly if GitHub Pages is enabled

13. How You’d Use MkDocs in Django and Frappe
Django

Keep docs in the repository

Build to /static/docs

Serve via STATICFILES

Frappe

Maintain docs per app

Link the docs site from Desk or Website module

14. Common Developer Mistakes

Not defining nav

Using absolute links

Mixing docs and source code

Over-customizing too early

15. Minimal “Best Practice” Starter Config
site_name: Project Documentation

theme:
  name: material

nav:
  - Home: index.md
  - Guide:
      - Installation: installation.md
      - Usage: usage.md

16. What to Learn Next (Roadmap)

Material theme features (tabs, search, dark mode)

Versioned documentation

Auto-deploy with GitHub Actions

PDF export using Pandoc

API documentation integration

Summary

You now know:

What MkDocs is

How it works

How to structure content

How to navigate pages

How to build and deploy documentation

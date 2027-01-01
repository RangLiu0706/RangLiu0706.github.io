# rangliu0706.github.io

Source of [Rang Liu's academic homepage](https://rangliu0706.github.io), built with Jekyll and GitHub Pages.

## Where things are

| To change | Edit |
|---|---|
| Biography, selected research, news | `_pages/home.md` |
| Publications | `_data/publications.yml` |
| Education, positions, awards | `_pages/profile.md` |
| Service, tutorials, talks | `_pages/service.md` |
| Sidebar details and CV link | `author` in `_config.yml` |
| Top navigation | `_data/navigation.yml` |

## Common tasks

**Add a paper.** Copy an existing entry in `_data/publications.yml`, put it at the top of its group, and change the fields. The page, BibTeX, filters, and homepage counts update on their own. For a preprint, `arxiv: "<id>"` is enough to create the link.

**Update GitHub star counts.** Run `python3 scripts/update_repo_stars.py`, then commit `_data/repo_stars.yml`.

**Change a research figure.** Put `<name>.webp` (full size) and `<name>-thumb.webp` (640 px wide) in `images/research/`, then use `<name>` in `_pages/home.md`.

**Use a new icon.** Only the Font Awesome icons in use are compiled. Add a line for the new one in `_sass/vendor/font-awesome/_icons.scss`.

## Preview locally

```bash
./run_server.sh
```

The site is then at <http://localhost:4000>.

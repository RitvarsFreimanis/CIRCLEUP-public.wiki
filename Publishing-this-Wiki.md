# Publishing and updating this wiki

[Home](Home)

These pages are prepared for the Wiki of
[RitvarsFreimanis/CIRCLEUP-public](https://github.com/RitvarsFreimanis/CIRCLEUP-public).
The wiki uses a separate Git repository ending in `.wiki.git`. Pushing application
source to `CIRCLEUP-public.git` does not publish these wiki pages.

## 1. Enable the right wiki

Open the **CIRCLEUP-public** repository on GitHub, then **Settings → General →
Features** and enable Wikis where available. The private development/production
repository is a different repository; do not change its visibility just to install
this documentation.

GitHub Free supports wikis for public repositories. A private-repository banner
asking for an upgrade or public visibility reflects that plan limitation. Finish
the public source review before changing a repository's visibility.

Keep **Restrict editing to collaborators only** enabled if you want public reading
with controlled editing. Public visibility and public editing are different choices.

## 2. Create the first page

Open the **Wiki** tab, create the initial page named **Home**, and save it. A short
placeholder is sufficient; this pack replaces it with the prepared Home page.
Creating that initial page enables the documented wiki-cloning workflow.

## 3. Clone and install

The commands below assume the ZIP is in Downloads and the workspace parent is
`/Users/ritvarsfreimanis/DEV`. They create a separate local folder, not another
checkout inside the application folder.

```bash
cd /Users/ritvarsfreimanis/DEV
git clone https://github.com/RitvarsFreimanis/CIRCLEUP-public.wiki.git CIRCLEUP-public-wiki
cd CIRCLEUP-public-wiki
unzip -o ~/Downloads/CIRCLEUP-wiki.zip -d .
git status
git diff --stat
```

If `CIRCLEUP-public-wiki` already exists, use that existing wiki checkout and pull
its latest changes first. Commit or back up local wiki edits before extracting an
update: `unzip -o` replaces files with matching names, including Home and sidebar.
The archive does not remove additional pages you have created.

Review `Home.md`, `_Sidebar.md` and the relevant guide pages. The ZIP contains only
Markdown documentation. It does not configure or deploy AWS/Firebase services.

## 4. Publish

From the cloned wiki folder:

```bash
git add -- '*.md'
git diff --cached --stat
git commit -m "Add CIRCLEUP user, admin and SmartBin documentation"
git push origin HEAD
```

Using the cloned wiki's current/default branch avoids assuming it is named `main`
or `master`. If GitHub asks you to authenticate, use your normal GitHub credential
manager or approved token workflow; do not paste a token into a remote URL or page.

Open [the published wiki](https://github.com/RitvarsFreimanis/CIRCLEUP-public/wiki)
and check the Home page, sidebar and links. Wiki changes do not trigger application
backend deployment merely because this separate wiki repository was pushed.

## 5. Link it from the application source repository

In the root README of your separate `CIRCLEUP-public` source checkout, add:

```markdown
## Documentation

Read the [CIRCLEUP user and administrator guide](https://github.com/RitvarsFreimanis/CIRCLEUP-public/wiki).
See also the [SmartBin and architecture documentation](docs/README.md).
```

The second link assumes the separate SmartBin documentation ZIP has been extracted
into that source repository, creating `docs/README.md`. Commit/push the README
change from the **source** checkout using its normal branch workflow. Do not copy
its `.git` folder into the wiki checkout or vice versa.

## Maintain the pages

Edit directly in the GitHub Wiki or pull the wiki checkout, edit Markdown, commit
and push to its default branch. `_Sidebar.md` controls navigation and `_Footer.md`
provides the shared footer. Update the reviewed application version/date when
changing functional descriptions.

Technical pages link back to files in the public source repository. If that repo
is renamed or moved, update those links as well as the publication instructions.
Never add participant exports, passwords, private keys or operational credentials;
wiki revisions have their own Git history.

## GitHub references

- [About wikis](https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis)
- [Adding/editing pages and cloning a wiki](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages)
- [Wiki editing permissions](https://docs.github.com/en/communities/documenting-your-project-with-wikis/changing-access-permissions-for-wikis)

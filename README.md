# Public library technology

Content for the Public library technology website: information on the technology used in UK public libraries. A Jekyll site using the just-the-docs theme, edited through Decap CMS.

## Run locally

Needs Ruby 3 or later.

```
bundle install
bundle exec jekyll serve
```

To use the editor locally, run `npx decap-server` in another terminal and open `/admin/`.

## Deploy to Netlify

1. Connect the `LibrariesHacked/publiclibrarytech` GitHub repository to a Netlify site and set `main` as the production branch.
2. Set the build command to `bundle exec jekyll build` and the publish directory to `_site`. Use Ruby 4.0 and the committed `Gemfile.lock` for the build.
3. Set `site_url` and `display_url` in `admin/config.yml` to the live site URL. Configure the domain and HTTPS in Netlify.
4. Push changes to `main`. Netlify builds and deploys them automatically; check the deploy log and the resulting site.

GitHub Pages is not needed.

### Editor access

The CMS uses Netlify Identity and [Git Gateway](https://docs.netlify.com/visitor-access/git-gateway/), which Netlify has deprecated. In Netlify, enable Identity, set registration to invite-only, enable Git Gateway for the connected repository, and invite the editors. Git Gateway must have permission to write to the repository.

Open `/admin/` on the deployed site and test an invitation, login and saved edit. Check that the edit reaches `main` and triggers a new deployment. The Identity widget is loaded on `/admin/`, so check the invitation link and callback there. This setup has not yet been verified on Netlify.

## Editing content

Existing page text and summaries are drafts, not verified original text. Check and edit them against their sources, then switch on **Editorially reviewed** in the CMS (or set `editorial_reviewed: true` in the front matter). Until then, pages show a placeholder and summaries are hidden. Source links remain available.

Resource links and their metadata are still visible and need checking. Supplier and procurement records appear only after review. The review switch is separate from **Published**.

Search is disabled and pages are excluded from its index while draft text remains in the source files. After reviewing or removing that text, enable `search_enabled` and remove the default `search_exclude` setting in `_config.yml`.

## Where things are

- Pages: one folder per section, each with an `index.md` and a "Useful resources" page. Child pages set `parent` to the section title.
- `_resources/`: links to reports, articles and case studies, with metadata. Listed on the Useful resources page of each section named in `topics`.
- `_procurements/`: library system tenders, contract awards and business cases, shown as a table.
- `_suppliers/`: library system suppliers, shown as a table under Library management systems.
- `_metatags/`: the tag list. Tags name suppliers and a few cross-cutting themes; sections are the main categories.
- `_data/brand.yml`: brand colour, analytics, banner, sponsors, footer links. Editable in the CMS under Site settings.
- `admin/config.yml`: CMS setup. A new section is one line plus an `index.md`.

Before launch, replace the placeholder analytics and CMS URLs, add contact details and review the privacy and accessibility statements. Add sponsors in site settings when known.

Content is CC0. See [LICENSE](LICENSE).

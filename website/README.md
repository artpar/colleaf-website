# Office product website

This is a standalone, static product website. Branding is supplied by
`office-site.json`; the application and its runtime data are not deployed.

The homepage leads to Workspace, Agent, Forms & sharing, Mail & contacts, and
Calendar & booking. The product tour describes the current local development
build. How it runs explains the local installation and what it takes to make
links and services reachable. Downloads links to the verified release assets
in the public website repository. The application repository stays private.

The December 2026 refresh covers the updated shared header and property
editors, phone layout, native Docs and Sheets, Word/PDF exchange and file
readers, Forms and private responses, published links, Mail search and
recipients, calendar properties, and Booking settings and guest pages. The
optional Agent panel has its own walkthrough for attached context, app access,
execution limits and history. Product pages identify the build shown near the
top of the page.

`office-downloads.json` records the release version and exact asset filenames.
Publish and verify those assets before deploying the corresponding page update.
The homepage, main navigation and footer link to Downloads. The footer also
links to Licenses and notices, with component-specific terms and the published
notices archive. Update the component versions in `office-downloads.json` from
the actual release inventory when publishing a new version; the legal page is
not a blanket compliance certification for the whole product.

`office-pages.json` registers the nine pages and their metadata. The shared
`layout.template.html` owns navigation and the footer; `index.template.html`
and `pages/` contain the page bodies. The build emits flat HTML URLs, active
navigation, page-specific canonical metadata and a sitemap. All
content and navigation work without JavaScript.

Build with Node 22 or newer (no dependencies required):

```sh
node scripts/build-office-website.mjs
python3 -m http.server 4178 --bind 127.0.0.1 --directory website/dist
```

The build writes only to ignored `website/dist/`. It includes the page, local
assets, canonical URL, sitemap, robots file and domain metadata. There are no
analytics, signup forms, external fonts or runtime services.

The product screens were captured on 12 December 2026 from the current
application UI running against an isolated local workspace. The fictional Ember
Studio project supplies documents, budget figures, correspondence, contacts,
events, an intake form and a guest appointment page. Captures use the app's
actual colors and include Home at a narrow browser width.

`office-screens.json` records each image's label, alternative text and dimensions.
Every image has a full-size viewer and below-the-fold images load lazily.

## Hosting

The app repository stays private. Its current GitHub plan does not support
Pages for private repositories, so the public website is hosted from the
website-only repository `artpar/colleaf-website`. Only these reviewed paths are
copied there:

- `website/` source files (excluding generated `dist/`)
- `scripts/build-office-website.mjs`
- `.github/workflows/office-website.yml`

In the public repository, set the Actions variable `OFFICE_WEBSITE_PUBLISH` to
`true` and enable Pages with GitHub Actions as the publishing source. Pushes to
`main` rebuild and deploy the website. In the private app repository, the same
workflow builds an artifact without deploying; changes must be copied to the
website-only repository to publish them. Never mirror the app repository or
copy its Git history to the public repository. Public release assets are
distribution files, separate from the website source checkout. Publish installers,
portable builds, notices and checksums only. The owner explicitly keeps full
application source-companion archives private; do not attach those archives
to the public release.

The Pages custom domain must also be set in GitHub's repository settings;
Actions publishing does not use `CNAME` as its domain authority.

## DNS handoff

Canonical domain: `colleaf.com`. Configure these records at its DNS provider:

| Type | Name | Value |
| --- | --- | --- |
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | artpar.github.io |

Replace conflicting website records at `@` and `www`; retain unrelated mail
and verification records. With a proxy-capable DNS provider, use DNS-only
records during GitHub certificate provisioning. After propagation, enable
Enforce HTTPS in Pages settings when GitHub makes the certificate available.

Check `dig +short colleaf.com A`, `dig +short www.colleaf.com CNAME` and the
Pages DNS check before treating the custom domain as live. GitHub documents
that propagation and HTTPS availability can take up to 24 hours.

Source: [GitHub custom-domain documentation](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).

## Copy direction and research

The page explains practical consequences for the person using the suite:
working continuity, finding and finishing work, keeping editable copies,
contact/calendar exchange, controlling appointment boundaries, and deciding
who operates the installation. Keep the feature detail tied to these needs.
Maintain grayscale, compact headings and directly visible content.

Calendar and Contacts copy names CalDAV and CardDAV explicitly and distinguishes
access to the same server-side records from one-time iCalendar/vCard exports.
The web adapters use those protocol resources; Address books exposes a CardDAV
path in Sync details. Do not infer compatibility with every named phone or desktop
client from protocol support, or describe a native client as independently verified
without its own evidence.

Research informing this framing:

- [Microsoft's workplace research](https://www.microsoft.com/en-us/worklab/work-trend-index/breaking-down-infinite-workday/) describes fragmented work and interruptions.
- [Microsoft's subscription guidance](https://support.microsoft.com/en-us/accounts-billing/subscriptions/what-happens-when-my-microsoft-365-subscription-expires) documents reduced editing functionality for affected subscriptions after expiry.
- [Microsoft's coauthoring guidance](https://support.microsoft.com/en-us/sharepoint/get-started-with-sharepoint/document-collaboration-and-co-authoring) describes offline edits and save conflicts.
- [Google's organization-export guidance](https://knowledge.workspace.google.com/admin/migrate/export-all-your-organizations-data) documents an administrator-led export process.
- [Google's appointment guidance](https://support.google.com/calendar/answer/11423292) explains buffers and booking notice controls.

These sources identify concerns to address in the writing. Product capability
claims come from this project's implementation and documentation. Pricing,
licensing guarantees, universal file compatibility, uninterrupted availability
and absolute privacy claims are not established by this research.

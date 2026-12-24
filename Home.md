# <img src="https://cdn.jsdelivr.net/gh/ernolf/mirror@main/img/mirror.svg" alt="" width="48" align="absmiddle"> mirror

A mirror of the Nextcloud App Store and related data, served as static files through GitHub Pages at [ernolf.github.io/mirror](https://ernolf.github.io/mirror/).

- [[Mirror workflow]]: what the site serves, how the copy is fetched, kept and deployed, and how to set it up.
- [[Extracts]]: one file per app with all its releases, `downloads.json`, and what nc-apps of ebtb builds its database from.
- [[Queries]]: how to read the site with `curl` and `jq`: apps per Nextcloud, PHP and database, categories in every language, dates, the apps of your own server before an update or upgrade, shipped apps, every release of one app, a download checked against its signature, the App Store API, output as CSV or Markdown, and a copy kept current.
- [[Query page]]: the page that answers four of those questions in the browser, as table, JSON, Markdown or CSV, and builds the same query for sh, PowerShell, PHP and Python.

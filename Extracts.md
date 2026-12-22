# Extracts

> [!TIP]
> **TL;DR:** `https://ernolf.github.io/mirror/appstore/ext/v1/apps/<id>.json` holds one app with every release the mirror knows of it, from `apps.json` and all platform lists, with its download URL and signature. `downloads.json` holds only the URLs, `downloads/<id>.json` only those of one app. A consumer that looks at one app fetches one small file instead of lists of up to 22 MB.

## What they are

`bin/mirror extract` builds them under `appstore/ext/v1/` from the files the site serves under `appstore/api/v1/`, on the runner, without a request to the App Store:

| File | Holds |
|---|---|
| `apps/<id>.json` | one app of `apps.json` or `appapi_apps.json`, with all its releases |
| `downloads.json` | per app, version to download URL |
| `downloads/<id>.json` | one app of `downloads.json`: version to download URL |

## `apps/<id>.json`

```json
{
  "id": "files_scripts",
  "appapi": false,
  "removed": null,
  "app": { "…": "the app of apps.json, without releases" },
  "releases": [
    {
      "version": "5.0.4",
      "isNightly": false,
      "download": "https://…/files_scripts-5.0.4.tar.gz",
      "signature": "…",
      "…": "the release as the App Store serves it",
      "platforms": ["33", "34", "35"],
      "firstSeen": 1797963730,
      "removed": null
    }
  ]
}
```

* **`releases`** are those of `apps.json` and of every platform list, each once, keyed by `version` and `isNightly`, newest first.
* **`platforms`** names the majors whose lists carry the release. A release of `apps.json` alone, and every release of an ExApp, has none.
* **`firstSeen`** is when the mirror first saw the release, in seconds since the epoch.
* **`removed`** is when the release left every source, in seconds since the epoch, `null` while one carries it. A removed release stays in the file, but its download URL may be dead.
* **`appapi`** is `true` for an ExApp of `appapi_apps.json`.
* **`removed`** at the top is when the app left `apps.json` and `appapi_apps.json`. Its file stays with the last metadata known.

The mirror knows only what a list carries today, the end-of-life ones from 11.0.8 up, and what it has seen since it started.

## `downloads.json`

```json
{ "files_scripts": { "5.0.4": "https://…", "5.0.3": "https://…" } }
```

* A nightly release is listed as `<version>-nightly`.
* Removed releases are left out, and so is an app without a release left. A consumer that needs them reads the file of the app.

## `downloads/<id>.json`

```json
{ "5.0.3": "https://…", "5.0.4": "https://…" }
```

The entry of one app in `downloads.json`, for a consumer that needs only the URL of one release, as [nc-integrity-fix](https://github.com/ernolf/ebtb) needs to fetch the release a server runs: spreed, with 383 releases, is 41 KB here, 3 KB with gzip, against 791 KB in `apps/spreed.json`. An app without a release left has no file; a file whose app has none left any longer leaves the site.

## How they are built

* **Only when an input changed:** `apps.json`, `appapi_apps.json`, a platform list or one of the filters in `lib/appstore/`. The sha256 of the inputs is kept in the state.
* **The same bytes for the same content:** keys are sorted and the releases ordered by version. An app that did not change keeps its file and its sha256 in `manifest.json`, so a consumer that compares the manifest with its copy fetches only the apps that changed.
* **One release from several sources:** the copy changed last wins, by `lastModified`; on a tie the first of `apps.json`, `appapi_apps.json` and the lists, newest major first. The App Store can serve the same release in two lists that were read at different times.
* **The metadata of an app** comes from `apps.json` or `appapi_apps.json`, from a list only when the app has left both.
* **What the mirror has seen** is kept in the files of the run before, which are part of the state:
  * A release is removed only when no source carries it **and** the site holds the list of every major in its `platforms`. A release whose list has not arrived yet, as between a new Nextcloud release and its list, keeps its `platforms` and is not removed.
  * A release that comes back loses `removed` and keeps `firstSeen`.
* **A build that fails** leaves the files of the run before as they are; the run keeps what it fetched, deploys it and then fails, so the failure shows.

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
| `nc-apps/apps/<list>.json` | `all.json` from `apps.json` and `<version>.json` from each platform list, the apps as the nc-apps database of ebtb keeps them |
| `nc-apps/versions.json` | per platform list its server release, with `core/shipped.json` |
| `nc-apps/index.json` | size and sha256 of each file under `nc-apps/` |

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

## `nc-apps/`

What `nc-apps` of [ebtb](https://github.com/ernolf/ebtb) builds its database from, ready made, instead of the raw lists of up to 22 MB: 6.6 MB for all lists together, the largest file 0.6 MB.

**`apps/<list>.json`** holds the apps of a list that have a release, filtered by `lib/appstore/nc-apps.jq` as `appstore()` in `modules/nc-apps/appstore` of ebtb filters them, with one difference: name and summary come for every language, as `l10n`:

```json
[
  {
    "id": "files_scripts",
    "l10n": { "en": { "name": "…", "summary": "…" }, "de": { "name": "…", "summary": "…" } },
    "categories": "…",
    "version": "5.0.4",
    "…": "userDocs, adminDocs, developerDocs, issueTracker, website, created, lastModified, databases, phpExtensions, phpMinIntSize, phpMin, phpMax, NCmin, NCmax"
  }
]
```

For a language `$lang` a client gets the list ebtb writes, the same keys in the same order, with

```jq
map({id, name: ((.l10n[$lang] // .l10n.en).name), summary: ((.l10n[$lang] // .l10n.en).summary)} + del(.id, .l10n))
```

and the ids of a list with `.[].id`. The file keeps the key order of the filter, so it is not sorted.

**`versions.json`** holds per chosen list the server release it belongs to, as the table `versions` of ebtb keeps it, with the `core/shipped.json` of its tag:

```json
[
  { "platform": "36.0.0", "major": 36, "minor": 0, "version": "36.0.0", "versionstring": "36.0.0 dev", "tag": "master", "meta": "prerelease", "shipped": { "…": "…" } }
]
```

* **`tag`** is `master` for the major of master, else `v<version>` once released, else the newest prerelease of the version, lower case.
* **`versionstring`** is `$OC_VersionString` of `version.php` of the tag; of a released version, the version itself, since `version.php` of some releases still names a release candidate.
* **`meta`** is `eol` for an end-of-life list, else `prerelease` when the tag holds an `a` or `rc`, as `master` does, else `stable`.

The run fetches `version.php` and `core/shipped.json` of a tag once and keeps them in the state, those of `master` anew at night.

**`index.json`** names size and sha256 of each file under `nc-apps/`, so that a client compares it with its copy and fetches only the files that changed.

## How they are built

* **Only when an input changed:** `apps.json`, `appapi_apps.json`, a platform list or one of the filters in `lib/appstore/`. The sha256 of the inputs is kept in the state.
* **The same bytes for the same content:** keys are sorted and the releases ordered by version. An app that did not change keeps its file and its sha256 in `manifest.json`, so a consumer that compares the manifest with its copy fetches only the apps that changed.
* **One release from several sources:** the copy changed last wins, by `lastModified`; on a tie the first of `apps.json`, `appapi_apps.json` and the lists, newest major first. The App Store can serve the same release in two lists that were read at different times.
* **The metadata of an app** comes from `apps.json` or `appapi_apps.json`, from a list only when the app has left both.
* **What the mirror has seen** is kept in the files of the run before, which are part of the state:
  * A release is removed only when no source carries it **and** the site holds the list of every major in its `platforms`. A release whose list has not arrived yet, as between a new Nextcloud release and its list, keeps its `platforms` and is not removed.
  * A release that comes back loses `removed` and keeps `firstSeen`.
* **A build that fails** leaves the files of the run before as they are; the run keeps what it fetched, deploys it and then fails, so the failure shows.
* **A file under `nc-apps/apps/`** is built anew only when its source or `nc-apps.jq` changed, and leaves with its list; one whose filter fails keeps the file there is.

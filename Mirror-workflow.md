# Mirror workflow

> [!TIP]
> **TL;DR:** `mirror.yml` runs `bin/mirror` on GitHub's runners, dispatched every 15 minutes from a cron on a host. It keeps the copy of the App Store API and its state as a release asset and deploys the site to GitHub Pages when the site serves another manifest than the one of the run. The first run is dispatched with `bootstrap` set to `true`.

## What it serves

The site serves the files the App Store serves under `https://apps.nextcloud.com/api/v1/`, byte for byte, under `https://ernolf.github.io/mirror/appstore/api/v1/`:

| File | Asked for | From |
|---|---|---|
| `apps.json` | every 15 minutes | the App Store |
| `platform/<version>/apps.json` of the current majors | every 30 minutes, at most two per run | the App Store |
| `appapi_apps.json` | hourly | the App Store |
| `categories.json`, `discover.json`, `platforms.json` | daily, at night | the App Store |
| `platform/<version>/apps.json` of the end-of-life majors | daily, at night, at most four per run | the App Store |

The files asked for at night are due within the night window, 01:00 to 05:00 UTC, once half their interval has passed, so that each comes once a night wherever in the window it came the night before. Outside the window they are due only after twice their interval, so that nights without a run do not leave them older than that.

Beside them, under `appstore/ext/v1/`, the site serves extracts built from them, see [[Extracts]], and at its root a start page, `index.html`, that names what it serves and the tools the site is built with, and `tools.json`, the versions of the tools the last run used, which the start page shows.

`manifest.json` at the root of the site names, per file, its size, its sha256, the ETag and Last-Modified of the answer it came with, the URL that answered and when its content last changed; and per major the version whose list the site holds. The extracts, the start page and `tools.json` are listed with their size and sha256.

## Which platform lists

The list of a major is the one of a single version of it:

* of each end-of-life major, its last release, as `LATEST_EOL` in `modules/nc/versions` of [ebtb](https://github.com/ernolf/ebtb) names it;
* of each major above them, its newest release, as the tags `v*` of `nextcloud/server` name them;
* of a major without a release, master included, `<major>.0.0`; the major of master is the first number of `$OC_Version` in its `version.php`.

With each list the run chooses the tag of `nextcloud/server` its release comes from, for `nc-apps/versions.json`, see [[Extracts]]. The choice is made once a day, at night. A source that cannot be read keeps the choice of the run before, and the next run tries again. A list no longer chosen leaves the site.

## How it asks

* Every request is conditional, with the ETag of the answer before.
* Two requests to the App Store lie `PAUSE_APPSTORE` seconds apart.
* An answer 429 of the App Store stops every further request to it for `BLOCK_SECONDS`; the run keeps what it fetched, deploys it and then fails, so the refusal shows.
* An answer that is empty or does not parse never replaces the file kept.
* `apps.nextcloud.com` hands part of the requests for `apps.json` on to other hosts, `garm2.nextcloud.com` for one, with a redirect. Their copy can be older than its own and carries an ETag of its own, so a conditional request can bring a full, older copy. A copy whose `Last-Modified` is older than the one kept does not replace it.
* A file whose request fails or answers anything else is kept as it is.

## What it writes

A runner keeps nothing between runs, so the state lives as an asset of two prereleases, which the workflow creates on its first run:

| Release | Asset |
|---|---|
| `state` | `state.tar.zst`: the site and `state.json`, with the ETags, times, chosen lists and their releases |
| `state-backup` | the same, written first |

* A run stores the state in `state-backup`, reads it back, compares it and only then replaces the one in `state`.
* A run restores the state from `state`, or from `state-backup` when that is not intact.
* A run that finds neither stops with an error, since an empty state would deploy an empty site. Only a dispatch with `bootstrap` set to `true` starts from an empty one.
* The concurrency group `mirror` lets a running run store its state before the next one restores it.

## When it deploys

After the fetch the run compares its `manifest.json` with the one the site serves. When they differ, also because an earlier deployment never arrived, it deploys the site, and the job **verify** asks the site until it serves the new manifest, for at most ten minutes.

## Settings

Actions variables (**Settings** → **Secrets and variables** → **Actions** → **Variables**), all optional:

| Variable | Default | Meaning |
|---|---|---|
| `INTERVAL_APPS` | `900` | seconds between two requests for `apps.json` |
| `INTERVAL_CURRENT` | `1800` | the same for each list of a current major |
| `INTERVAL_APPAPI` | `3600` | the same for `appapi_apps.json` |
| `INTERVAL_DAILY` | `86400` | the same for `categories.json`, `discover.json`, `platforms.json` and the choice of the lists, at night |
| `INTERVAL_EOL` | `86400` | the same for each list of an end-of-life major, at night |
| `CURRENT_PER_RUN` | `2` | lists of current majors asked for per run |
| `EOL_PER_RUN` | `4` | lists of end-of-life majors asked for per run |
| `NIGHT_START` | `1` | first hour of the night window, UTC |
| `NIGHT_END` | `5` | hour the night window ends, UTC; below `NIGHT_START` the window spans midnight, equal to it the whole day is night |
| `PAUSE_APPSTORE` | `60` | seconds between two requests to the App Store |
| `BLOCK_SECONDS` | `7200` | seconds without a request to the App Store after a 429 |
| `SITE_SIZE_WARN` | `800000000` | bytes of the site from which a run warns |
| `SITE_SIZE_ALARM` | `950000000` | bytes of the site from which a run fails before it stores anything |
| `MIRROR_RUNNER` | `ubuntu-latest` | the runner of the job **fetch** |

A run that comes up to five minutes early still finds a file due, so dispatches every 15 minutes with some jitter do not skip a turn.

## Setting it up

1. Under **Settings** → **Pages**, set **Source** to **GitHub Actions**.
2. Start the first run with an empty state:

   ```sh
   gh workflow run mirror.yml -R ernolf/mirror -f bootstrap=true
   ```

3. Dispatch the workflow from cron on a host whose `gh` is authenticated for the repository, for example with a drop-in `/etc/cron.d/mirror`:

   ```
   */15 * * * * root retry gh workflow run mirror.yml -R ernolf/mirror 2>&1 | /usr/bin/logger -t mirror-dispatch
   ```

   * A dispatch that fails is lost, so a wrapper that repeats a failed command, here `retry`, is worth putting in front of `gh`.
   * A run that is still going when the next one is dispatched finishes first; the next one waits.

## Running it locally

`bin/mirror` needs bash, curl, jq and git:

```sh
MIRROR_STATE=./state MIRROR_BOOTSTRAP=1 bin/mirror fetch
MIRROR_STATE=./state bin/mirror extract
MIRROR_STATE=./state bin/mirror manifest
```

`bin/mirror --help` lists the settings it reads from the environment.

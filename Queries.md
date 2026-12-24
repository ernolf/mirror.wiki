# Queries

> [!TIP]
> **TL;DR:** Everything the site serves is plain JSON: `curl` fetches it, `jq` answers the question. `nc-apps/apps/<list>.json` holds the apps there are for one Nextcloud, `nc-apps/versions.json` names the lists and the shipped apps, `apps/<id>.json` holds every release of one app, and `api/v1/` is the App Store API itself, byte for byte. What the extracts hold is on [[Extracts]], what the site serves on [[Mirror workflow]]. The [[Query page]] asks four of these questions in the browser and builds the commands for you.

All examples run in `sh` with `curl`, `jq` 1.6 or later and, for the signatures, `openssl`. Each section builds on the files of [The files](#the-files).

## The files

The base of the extracts, and the two files most queries start from:

```sh
B=https://ernolf.github.io/mirror/appstore/ext/v1
curl -fsSL --compressed "$B/nc-apps/versions.json" -o versions.json
curl -fsSL --compressed "$B/nc-apps/apps/all.json" -o all.json
```

A list is named after the server release it belongs to, not after the major: `apps/35.0.4.json`, not `apps/35.json`. `versions.json` names them, with the tag and whether the release is end of life, stable or a prerelease:

```sh
jq -r '.[] | [.platform, .tag, .meta] | @tsv' versions.json
```

The lists of some majors, here 32, 33, 35 and 36, under a short name:

```sh
for m in 32 33 35 36; do
    list=$(jq -r --argjson m "$m" '.[] | select(.major == $m).platform' versions.json)
    curl -fsSL --compressed "$B/nc-apps/apps/$list.json" -o "$m.json"
done
```

* **`<version>.json`** holds every app that has a release for that Nextcloud, with the fields of the newest of those releases.
* **`all.json`** holds every app with its newest release, whichever Nextcloud it is for.

So the same app can show another version in each file:

```sh
jq -r '.[] | select(.id == "twofactor_oath") | [.version, .NCmin, .NCmax] | @tsv' 35.json 36.json all.json
```

The fields of a list:

| Field | Holds |
|---|---|
| `id` | the app id, as in `apps/<id>` of a server |
| `l10n` | name and summary per language, see [Name and summary](#name-and-summary) |
| `version` | the version of the release created last |
| `NCmin`, `NCmax` | the bounds of Nextcloud as that release states them in its `info.xml`, mostly a major as `36`, sometimes `27.1` or `30.0.0` |
| `phpMin`, `phpMax` | the PHP versions it allows, as `8.1` to `8.4`; empty when it names no bound |
| `phpMinIntSize` | `64` when it needs a 64-bit PHP, else `32` |
| `phpExtensions`, `databases` | what it names, joined with `, `, empty when it names nothing |
| `categories` | its categories, joined with `, ` |
| `created`, `lastModified` | when the app was created and last changed in the App Store, ISO 8601 in UTC |
| `website`, `issueTracker`, `userDocs`, `adminDocs`, `developerDocs` | links, empty when the app names none |

## Name and summary

`l10n` holds name and summary in every language the app has, `en` always. Take one language and fall back to English:

```sh
jq -r --arg lang de '.[] | (.l10n[$lang] // .l10n.en) as $t | [.id, $t.name, $t.summary] | @tsv' 36.json
```

The list as nc-apps of [ebtb](https://github.com/ernolf/ebtb) keeps it, with `name` and `summary` in place of `l10n`:

```sh
jq --arg lang de 'map({id, name: ((.l10n[$lang] // .l10n.en).name), summary: ((.l10n[$lang] // .l10n.en).summary)} + del(.id, .l10n))' 36.json > 36-de.json
```

The examples below read `.l10n.en.name`; with `36-de.json` it is `.name`.

## Versions are strings

`NCmin`, `NCmax`, `phpMin`, `phpMax` and `version` are strings, and some are empty. jq compares strings character by character, so `"9" > "27"` and `"8.10" < "8.9"`. Turn them into arrays of numbers first, which jq compares number by number:

```jq
def v: [tostring | match("^[0-9.]+").string | splits("[.]") | select(length > 0) | tonumber];
```

* `"30.0.0" | v` is `[30, 0, 0]`, and `(.NCmax | v) >= [36]` holds for `36` as for `36.0.0`.
* An empty string gives `[]`, which is smaller than any version: test `!= ""` first where an empty bound means "no bound".
* `[25, 0]` is greater than `[25]`: an upper bound is safest compared with the next major, `< [26]`, not `<= [25]`.
* App versions can carry a suffix, as `1.0.0-rc.5` or `0.6.0-beta.1`; `v` keeps the numbers before it, so `1.0.0-rc.5` counts as `1.0.0`.

## Apps

One app:

```sh
jq '.[] | select(.id == "twofactor_oath")' all.json
```

A pattern in the id, or in the name regardless of case:

```sh
jq -r '.[] | select(.id | test("calendar")) | .id' all.json
jq -r '.[] | select(.l10n.en.name | test("calendar"; "i")) | .id' all.json
```

How many apps each Nextcloud has:

```sh
jq -r '.[] | [.platform, .meta] | @tsv' versions.json |
while read -r list meta; do
    printf '%s\t%s\t%s\n' "$list" "$meta" "$(curl -fsSL --compressed "$B/nc-apps/apps/$list.json" | jq length)"
done
```

## Nextcloud

The apps that have a release for Nextcloud 36:

```sh
jq -r '.[].id' 36.json
```

The apps of Nextcloud 35 that have no release for 36 yet:

```sh
jq -rn --slurpfile a 35.json --slurpfile b 36.json '($b[0] | map(.id)) as $ids | $a[0][] | select(.id | IN($ids[]) | not) | .id'
```

The apps whose newest release supports Nextcloud 36 or later:

```sh
jq -r 'def v: [tostring | match("^[0-9.]+").string | splits("[.]") | select(length > 0) | tonumber];
  .[] | select(.NCmax != "" and (.NCmax | v) >= [36]) | .id' all.json
```

The apps whose newest release is for Nextcloud 21 to 25 only:

```sh
jq -r 'def v: [tostring | match("^[0-9.]+").string | splits("[.]") | select(length > 0) | tonumber];
  .[] | select(.NCmin != "" and .NCmax != "" and (.NCmin | v) >= [21] and (.NCmax | v) < [26]) | .id' all.json
```

## PHP

The apps of Nextcloud 35 whose release does not allow PHP 8.5:

```sh
jq -r 'def v: [tostring | match("^[0-9.]+").string | splits("[.]") | select(length > 0) | tonumber];
  .[] | select(.phpMax != "" and (.phpMax | v) < [8, 5]) | [.id, .phpMax] | @tsv' 35.json
```

The apps of Nextcloud 36 that need PHP 8.2 or later:

```sh
jq -r 'def v: [tostring | match("^[0-9.]+").string | splits("[.]") | select(length > 0) | tonumber];
  .[] | select(.phpMin != "" and (.phpMin | v) >= [8, 2]) | [.id, .phpMin] | @tsv' 36.json
```

PHP extensions, and apps that need a 64-bit PHP:

```sh
jq -r '.[] | select(.phpExtensions != "") | [.id, .phpExtensions] | @tsv' all.json
jq -r '.[] | select(.phpMinIntSize == 64) | .id' all.json
```

## Databases

`databases` is empty when the release names none. The apps that name databases but not SQLite:

```sh
jq -r '.[] | select(.databases != "" and (.databases | test("sqlite") | not)) | [.id, .databases] | @tsv' all.json
```

## Categories

`categories` joins the ids with `, `. The apps of one category, and how many apps each category has:

```sh
jq -r '.[] | select(.categories | split(", ") | any(. == "games")) | .id' all.json
jq -r '[.[].categories | split(", ")[]] | group_by(.) | map([.[0], length])[] | @tsv' all.json
```

The names of the categories, in every language, are in `categories.json` of the App Store API. A category in German, with English and then the id where a name is missing:

```sh
curl -fsSL --compressed https://ernolf.github.io/mirror/appstore/api/v1/categories.json -o categories.json
jq -r --arg lang de '.[] | [.id, (.translations[$lang].name // .translations.en.name // .id)] | @tsv' categories.json
```

The apps of a list with the names of their categories:

```sh
jq -r --arg lang de --slurpfile c categories.json '
  ($c[0] | map({key: .id, value: (.translations[$lang].name // .translations.en.name // .id)}) | from_entries) as $n
  | .[] | [.id, (.categories | split(", ") | map($n[.] // .) | join(", "))] | @tsv' 36.json
```

## Dates

`created` and `lastModified` are ISO 8601 in UTC, so they compare as strings. Changed last, newest first:

```sh
jq -r 'sort_by(.lastModified) | reverse | .[:10][] | [.lastModified[:10], .id, .version] | @tsv' all.json
```

New since a date, and not changed since a date:

```sh
jq -r '.[] | select(.created >= "2026-12-01") | [.created[:10], .id] | @tsv' all.json
jq -r '.[] | select(.lastModified < "2024-01-01") | [.lastModified[:10], .id] | @tsv' all.json
```

## Your own server

`occ app:list` names the apps of a server and their versions. Run in the directory of Nextcloud, as the user of the web server; `--shipped=false` leaves out the apps Nextcloud ships:

```sh
sudo -u www-data php occ app:list --shipped=false --output=json > installed.json
```

The apps with a newer release for the Nextcloud of the server, here 32:

```sh
jq -rn --slurpfile i installed.json --slurpfile l 32.json '
  def v: [tostring | match("^[0-9.]+").string | splits("[.]") | select(length > 0) | tonumber];
  ($l[0] | map({key: .id, value: .version}) | from_entries) as $new
  | $i[0] | (.enabled + .disabled) | to_entries[]
  | select($new[.key] and ($new[.key] | v) > (.value | v)) | [.key, .value, $new[.key]] | @tsv'
```

Before an upgrade to 33: the apps of the server that have no release for it yet:

```sh
jq -rn --slurpfile i installed.json --slurpfile l 33.json '
  ($l[0] | map(.id)) as $ids | $i[0] | (.enabled + .disabled) | keys[] | select(IN($ids[]) | not)'
```

The apps of the server that have left the App Store, or were never in it:

```sh
jq -r '(.enabled + .disabled) | keys[]' installed.json |
while read -r id; do
    json=$(curl -fsSL --compressed "$B/apps/$id.json" 2>/dev/null) || { printf '%s\tunknown\n' "$id"; continue; }
    removed=$(printf '%s' "$json" | jq -r '.removed // empty | todate')
    [ -z "$removed" ] || printf '%s\t%s\n' "$id" "$removed"
done
```

`unknown` stands for an app the mirror has no file of: it was never in the App Store, or it left before the mirror started.

## Shipped apps

`versions.json` holds the `core/shipped.json` of each release: `shippedApps` are the apps Nextcloud ships, `alwaysEnabled` those that cannot be disabled, `defaultEnabled` those a new installation enables. The apps Nextcloud 35 ships, and the lists whose release ships an app:

```sh
jq -r '.[] | select(.major == 35) | .shipped.shippedApps[]' versions.json
jq -r --arg app files_versions '.[] | select(.shipped.shippedApps | index($app)) | .platform' versions.json
```

The apps 36 ships that 35 did not, and those it no longer ships:

```sh
jq -r '(map(select(.major == 35))[0].shipped.shippedApps) as $a | (map(select(.major == 36))[0].shipped.shippedApps) as $b
  | (($b - $a)[] | "+ \(.)"), (($a - $b)[] | "- \(.)")' versions.json
```

## One app with every release

`apps/<id>.json` holds every release the mirror knows of an app, newest first, with the majors whose lists carry it; `downloads/<id>.json` holds only the download URLs:

```sh
curl -fsSL --compressed "$B/apps/twofactor_oath.json" -o app.json
jq -r '.releases[] | select(.removed == null and (.isNightly | not)) | [.version, (.platforms | join(",")), .created[:10]] | @tsv' app.json
curl -fsSL --compressed "$B/downloads/twofactor_oath.json" | jq -r 'to_entries[] | "\(.key)\t\(.value)"'
```

The newest release for Nextcloud 33, with its download URL:

```sh
jq -r --arg m 33 'first(.releases[] | select(.removed == null and (.isNightly | not) and (.platforms | index($m)))) | [.version, .download] | @tsv' app.json
```

A release carries more than a list: `licenses`, `phpVersionSpec` and `platformVersionSpec` as the App Store resolves them, `rawPhpVersionSpec` and `rawPlatformVersionSpec` as the app's `info.xml` states them, and `firstSeen` and `removed` of the mirror, in seconds since the epoch:

```sh
jq -r '.releases[:5][] | [.version, (.licenses | join(",")), .rawPlatformVersionSpec, .platformVersionSpec, (.firstSeen | todate)] | @tsv' app.json
```

## A download, checked

Each release carries the signature of its archive, and the app its certificate, which the root certificate of Nextcloud signed. This is what a server checks before it installs an app:

```sh
jq '[.releases[] | select(.removed == null and (.isNightly | not))][0]' app.json > release.json
curl -fsSL "$(jq -r .download release.json)" -o app.tar.gz
jq -r '.app.certificate' app.json > app.crt
jq -r .signature release.json | openssl base64 -d -A > app.sig
openssl x509 -in app.crt -pubkey -noout > app.pub
openssl dgst -sha512 -verify app.pub -signature app.sig app.tar.gz
```

`Verified OK` says that the archive is the one the author signed. That the certificate is the one Nextcloud issued for this app, and has not been revoked:

```sh
R=https://raw.githubusercontent.com/nextcloud/server/master/resources/codesigning
curl -fsSL "$R/root.crt" -o root.crt
curl -fsSL "$R/root.crl" -o root.crl
openssl x509 -in app.crt -noout -subject
openssl verify -crl_check -CAfile root.crt -CRLfile root.crl app.crt
```

The subject names the app, `CN = twofactor_oath`.

## The App Store API

Under `appstore/api/v1/` the site serves the files of the App Store API as the App Store serves them, see [[Mirror workflow]]. They carry what the extracts leave out, as authors, ratings and screenshots, at a size: `apps.json` is about 17 MB, with every release of every app.

```sh
A=https://ernolf.github.io/mirror/appstore/api/v1
curl -fsSL --compressed "$A/apps.json" -o apps.json
```

Featured apps, apps by rating, and apps by author:

```sh
jq -r '.[] | select(.isFeatured) | .id' apps.json
jq -r '.[] | select(.ratingNumOverall >= 20) | [.ratingOverall, .ratingNumOverall, .id] | @tsv' apps.json | sort -rn | head
jq -r --arg a nextcloud '.[] | select(any(.authors[]; .name | test($a; "i"))) | .id' apps.json
```

`ratingOverall` goes from 0 to 1 and is `0.5` while nobody has rated the app; `ratingNumOverall` counts the ratings. The same fields of one app are in `.app` of `apps/<id>.json`.

ExApps, the apps of AppAPI that run in a container, are in `appapi_apps.json`. Each with its newest release and the image it runs:

```sh
curl -fsSL --compressed "$A/appapi_apps.json" -o appapi_apps.json
jq -r 'def v: [tostring | match("^[0-9.]+").string | splits("[.]") | select(length > 0) | tonumber];
  .[] | (.releases | map(select(.isNightly | not)) | max_by(.version | v)) as $r
  | [.id, $r.version, ($r.deployMethods[]? | select(.installType == "docker_install") | .installData | fromjson | "\(.registry)/\(.image):\(.image_tag)")] | @tsv' appapi_apps.json
```

## Output

Some fields only, as JSON:

```sh
jq 'map({id, name: .l10n.en.name, NCmax})' 36.json
```

As CSV, and as a Markdown table:

```sh
jq -r '.[] | [.id, .l10n.en.name, .version, .NCmin, .NCmax] | @csv' 36.json
jq -r '"| App | Name | Version |", "|---|---|---|", (.[] | "| \(.id) | \(.l10n.en.name | gsub("\\|"; "\\|")) | \(.version) |")' 36.json
```

Sorted by name, regardless of case:

```sh
jq -r 'sort_by(.l10n.en.name | ascii_downcase)[] | [.l10n.en.name, .id] | @tsv' 36.json
```

The filters combine with `and`, `or` and `|`; `select` comes before `sort_by` and the output.

## A copy that stays current

`index.json` names size and sha256 of each file under `nc-apps/`. This fetches the files whose sha256 differs from the copy, and on the first run all of them:

```sh
N="$B/nc-apps"
curl -fsSL "$N/index.json" -o index.json
jq -r '.files | to_entries[] | "\(.key) \(.value.sha256)"' index.json |
while read -r f sum; do
    [ "$(sha256sum "$f" 2>/dev/null | cut -d" " -f1)" = "$sum" ] && continue
    mkdir -p "$(dirname "$f")" && curl -fsSL --compressed "$N/$f" -o "$f" && echo "fetched $f"
done
```

The copy then matches the index:

```sh
jq -r '.files | to_entries[] | "\(.value.sha256)  \(.key)"' index.json | sha256sum -c --quiet
```

`manifest.json` at the root of the site does the same for every file the site serves, and says when each file of the API was fetched and what the App Store answered with:

```sh
curl -fsSL https://ernolf.github.io/mirror/manifest.json -o manifest.json
jq -r '.files | to_entries[] | select(.key | startswith("appstore/api/")) | [.key, .value.fetched, .value.lastModified] | @tsv' manifest.json
```

The site sends `Cache-Control: max-age=600`; a file fetched again within ten minutes may come from a cache.

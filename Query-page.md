# Query page

> [!TIP]
> **TL;DR:** [ernolf.github.io/mirror/appstore/](https://ernolf.github.io/mirror/appstore/) answers four questions about the App Store in the browser, from the same files as [[Queries]]. It shows the answer as a table, JSON, Markdown or CSV, and builds the same query for `sh`, PowerShell, PHP and Python. The address holds the query, so a link opens it again.

## The questions

| Question | Parameters | Address |
|---|---|---|
| Which of my apps have no release for a Nextcloud yet? | the target major; the output of `occ app:list --shipped=false --output=json` | `?q=blockers&b=36` |
| Which apps have no release for a Nextcloud yet? | the first major and the target major | `?q=missing&a=34&b=36` |
| Which release of an app is there for a Nextcloud? | the app id and the major | `?q=release&app=calendar&m=35` |
| Which apps match a keyword? | the keyword, and where to look: app id, name, summary, or all of them | `?q=search&k=calendar&in=name` |

* **blockers** lists the apps of a server that have no release for the target major, with the installed version, the newest release and the newest Nextcloud it supports. The apps of the server stay on the page: the address leaves them out, and a link to this question opens without running it.
* **missing** lists the apps that have a release for one of the majors from the first to the one before the target, but none for the target, with a column per major and the issue tracker of the app.
* **release** gives the newest release of an app for a major, without nightlies and without releases that left the App Store: version, date, the Nextcloud and PHP it allows, and the download URL.
* **search** finds the keyword in the app id, in the name or in the summary, name and summary in every language. Upper and lower case of A to Z count the same, other letters as they are.

Each major is chosen from the lists of `nc-apps/versions.json`, newest first, with whether it is end of life, stable or a prerelease. A parameter left out of the address takes its default: the newest major as target, two majors below it as the first, the newest stable major for **release**, `calendar` as app and keyword, all fields for the search.

## The answer

**Show result** fetches the files from `appstore/ext/v1/` and shows the rows, sorted by their first column:

* **Table**, with links to the download and the issue tracker.
* **JSON**, the rows as the commands print them.
* **Markdown**, as the tables of the Nextcloud forum: a column per major with :white_check_mark: and :x:, the issue tracker as :beetle:, for **missing** a row with the number of apps per major, and below it when and from which query the table was made.
* **CSV**, with the field names as the first line.

**Copy** puts the view on the clipboard. **Link to this query** is the address of the query shown.

## The command line

Below the answer the page shows the same query, to paste into an empty console:

* **sh**: `curl` and `jq`
* **PowerShell**: `Invoke-RestMethod`, for Windows PowerShell 5.1
* **PHP** and **Python**: a script run through a here-document, with nothing but the standard library
* **jq filter**: the filter alone, for files fetched before; the comment above it names them

Each prints the rows as JSON, the same rows as the page, so `> file.json` keeps them. For **blockers** the command line asks `occ` itself; the directory of Nextcloud and the user of the web server are parameters of that question.

PowerShell 7 turns the dates of **release** into its own date type when it reads the file, so `created` looks different there than in 5.1.

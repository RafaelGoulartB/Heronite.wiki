# Writing Metadata Extensions

> **Not in a release yet.** Metadata extensions come with the first version of Heronite after 1.5.0. This page describes them ahead of that release.

A metadata extension adds a source to **Settings → Metadata**: a site or a database that gives games their description, dates, genres, covers, or other facts. Once installed it works like the built-in sources: it can be switched on and off, ordered, configured, searched, and pinned, and it is asked by the same fetches, updates, and reviews.

An extension is a folder with two text files, shared as a zip of that folder:

```
mysource/
├── source.toml   the manifest: what it is, what it fills, where it connects
├── source.js     the script: how it finds a game and reads its record
├── README.md     optional: what it does, for people
└── icon.png      optional (or icon.svg)
```

Nothing else may be in the package: no other files, no folders, no links. Installed extensions are kept in Heronite's data folder (see [[Files and Folders]]), under `extensions/metadata/<id>/`. Metadata extensions live under `metadata/`, in the repository and on disk, because other kinds of extensions may come later, each in a folder of its own. Limits: `source.toml` 64 KB, `source.js` 512 KB, `README.md` 64 KB, the icon 256 KB, the zip 2 MB.

The repository has two complete examples in `extensions/metadata/`: **wikipedia** (a details source asked only when the others lack the game) and **vndb** (the Visual Novel Database: a fallback source for visual novels, with settings, adult pictures, aliases, and a busy service handled). Both are in **Get more sources**.

## Your first extension

1. Make a folder named after your extension's id, for example `exampledb/`.
2. Write `source.toml` (below): its id, what it fills, and the hosts it talks to.
3. Write `source.js` with two functions: `find` (which games could this be?) and `fetch` (the record of one of them).
4. In Heronite, open **Settings → Metadata → Install from a file…** and pick the `source.toml` of your folder. The installer shows what the extension may do; install it.
5. Open a game's **Metadata** (right click on it) and look at your source's row under "Found as". To try a change, install the folder again: the installer offers "Install again".

A minimal pair, for a made-up JSON API:

```toml
# source.toml
id = "exampledb"
name = "Example DB"
version = "1.0.0"
api = 1
author = "Your name"
kind = "details"
description = "Games from Example DB."

[provides]
fields = ["description", "releaseDate", "genres", "cover"]

[network]
hosts = ["api.example.org"]
images = ["images.example.org"]
```

```js
// source.js
const API = "https://api.example.org";

export async function find(game, ctx) {
  const r = await ctx.http.get(API + "/search", { query: { q: game.title } });
  if (r.status !== 200) throw new Error("search answered " + r.status);
  return r.json().results.map((g) => ({ id: String(g.id), title: g.name, year: g.year }));
}

export async function fetch(id, ctx) {
  const r = await ctx.http.get(API + "/games/" + encodeURIComponent(id));
  if (r.status === 404) return null;
  if (r.status !== 200) throw new Error("game answered " + r.status);
  const g = r.json();
  return {
    title: g.name,
    description: g.summary,
    releaseDate: ctx.date.parse(g.released),
    genres: g.genres,
    images: [{ kind: "cover", url: g.cover_url }],
  };
}
```

## The manifest: `source.toml`

```toml
id = "exampledb"                 # lowercase letters, digits, single dashes; 2–40
name = "Example DB"              # one line, 40 characters at most
version = "1.2.0"                # semantic version
api = 1                          # the contract version it is written for
author = "Your name"
homepage = "https://example.org" # optional
kind = "details"                 # details | pictures | extras
adult = false                    # optional: a source about adult games
description = "Games from Example DB, the database of example games."   # 300 at most

[provides]
fields = ["description", "releaseDate", "genres", "cover", "hero"]

[applies]                        # optional: every game, always asked
to = "all"                       # all | emulated | pc | steam (games with a Steam id)
# platforms = ["snes", "n64"]    # or: emulated games of these platforms
# stores = ["gog", "steam"]      # or: games of these stores
asked = "always"                 # always | fallback
# game_kind = { name = "Visual novels", signals = ["Visual Novel"] }

[network]
hosts = ["api.example.org", "*.cdn.example.org"]   # where the script may send requests
images = ["images.example.net"]                    # more hosts its pictures may come from
rate = "2/s"                                       # N/s or N/min; 1/s if left out; 10/s at most

[[settings]]                     # optional, 16 at most
key = "apiKey"
label = "API key"
type = "secret"                  # text | secret | select | switch
required = true                  # the source is not asked while it is empty
help = "Get a key on your profile page."
link = "https://example.org/profile/api"

[[settings]]
key = "region"
label = "Region"
type = "select"
options = ["eu", { value = "us", label = "America" }]
default = "us"
```

### The fields

| Id | What |
|---|---|
| `description`, `releaseDate`, `series`, `criticScore` | Text, a date, a series, a score |
| `developers`, `publishers`, `genres`, `themes`, `gameModes`, `platforms`, `features` | Lists of names |
| `ageRatings` | Age ratings by board |
| `cover` | The tall cover (2:3 and similar) |
| `coverSquare`, `coverWide` | The square and the wide (16:9) cover |
| `hero` | The background |

### Rules worth knowing

- **id** is where the user's settings for it are kept: never change it. It may not be a built-in source's (`igdb`, `steam`, `store`, `lutris`, `playnite`, `vndb`, `launchbox`, `steamgriddb`, `libretro`, `webimages`, `howlongtobeat`, `steamtags`, `protondb`, `manual`, `keep`, `auto`).
- **kind:**
  - *details* takes part in deciding which game a game is: an unsure match of its sends the game to review.
  - *pictures* gives only `cover`, `coverSquare`, `coverWide`, and `hero`.
  - *extras* fills facts beside the others; its match is used when it is sure or agrees with the details sources, and it never sends a game to review.
- **platforms** take the app's platform ids (`nintendo_super_nes`) or the names it knows them by (`Super Nintendo Entertainment System`, `snes`, `ps2`).
- **asked = "fallback"**: asked only when no other online details source found the game for sure, when the game carries the `game_kind` signal (a genre, theme, or Steam tag), when the game was already matched with it, or when the user asks it by name.
- **Order:** an extension's fields come after the sources already in a field's order; the user can move it like any source.
- **hosts:** a name (`api.example.org`) or `*.example.org` for its subdomains (not `example.org` itself: list both if you need both). Requests are `https` only; write `http://old.example.org` to allow plain `http` to that host. No IP addresses, ports, or paths.
- **adult = true** counts every picture it gives as adult: they are dropped unless the user turns on "Allow adult covers".
- Short texts (`name`, `author`, labels) are one line, with no control or invisible formatting characters; only `description` may have line breaks.
- Unknown keys are refused in `[network]` and for `api`; elsewhere they are left out with a line in the log.

## The script: `source.js`

An ES module that exports the functions the app calls. Each may be `async`.

```js
export async function find(game, ctx) { /* -> [hit, ...] */ }
export async function fetch(id, ctx) { /* -> record | null */ }
export async function test(ctx) { /* optional -> true | "what went wrong" */ }
```

### `find(game, ctx)`

Called to find a game automatically (the app takes the best hit and reads it with `fetch`) and for a search by name in the game's Metadata dialog and in "Review matches" (then `game` holds only the typed `title`). Return the games it may be, best first, 25 at most:

```js
{
  id: "12345",               // its id in your source; passed back to fetch, saved when pinned
  title: "Portal 2",         // its name as your source has it
  year: 2011,                // optional
  platform: "PC",            // optional
  thumb: "https://images.example.net/12345.jpg", // optional, on your hosts
  adult: true,               // optional: the thumb is adult
  altTitle: "ポータル2",      // optional: another name of it (another script, an alias)
  confidence: 1,             // optional, 0..1
  matchedBy: { id: "steam" } // optional, see below
}
```

`altTitle` is shown beside the title in search results. `adult: true` hides the thumbnail unless the user allows adult covers.

How sure a match is decides whether it is saved or sent to review:

- **By title** (the default): sure only when `title` or `altTitle` equals the game's title once normalised the app's way (`ctx.normalize`), and `confidence`, when given, is at least 0.75. A script cannot claim more. A source that knows a game by many names (titles in several scripts, aliases) puts the one that is the game's title, when it is not the one it shows, in `altTitle`. Several hits with the game's title ("Doom" of 1993 and of 2016) are guesses, unless the game's record has a year and exactly one of them has it.
- **`matchedBy: { id: "steam" }`**: you found it by one of `game.ids`. Sure, if the game has that id.
- **`matchedBy: { hash: "md5" }`**: by one of `game.hashes`. Sure, if the game has that hash.

The `game` it gets:

```js
{
  title: "Portal 2",
  platform: null,          // an emulated game's platform id ("nintendo_super_nes"), else null
  year: 2011,              // when the record already knows it, else null
  fileName: "Portal 2",    // a ROM's file name, else the install folder's name; never a path
  store: "steam",          // steam, epic, gog, amazon, xbox, emulator, … or null
  ids: { steam: "620", igdb: "72", lutris: "portal-2" },  // only those it has
  hashes: {},              // ROM hashes by kind, when the app has them (none yet)
  fields: null             // for a pictures source: the fields asked, else null
}
```

Nothing else about the user or their library is passed.

### `fetch(id, ctx)`

Return the game's record, or `null` when your source has no such game. Every key is optional; what the manifest does not provide is left out.

```js
{
  title: "Portal 2",
  description: "Plain text; HTML tags are removed. 2000 characters at most.",
  releaseDate: "2011-04-18",   // YYYY, YYYY-MM or YYYY-MM-DD
  developers: ["Valve"], publishers: [], genres: [], themes: [],
  gameModes: [], platforms: [], features: [],   // 12 names at most, 100 characters each
  series: "Portal",
  score: 95,                   // 0..100
  ageRatings: [{ system: "esrb", rating: "E10+", descriptors: ["Fantasy Violence"] }],
  websites: ["https://www.thinkwithportals.com"],
  images: [
    { kind: "cover", url: "https://images.example.net/c.jpg" },                    // tall
    { kind: "cover", shape: "square", url: "https://images.example.net/s.jpg" },
    { kind: "cover", shape: "wide", url: "https://images.example.net/w.jpg" },
    { kind: "background", url: "https://images.example.net/b.jpg", adult: true }
  ]
}
```

Pictures must be on the manifest's `hosts` or `images`; others are left out. The first picture of each kind and shape is used. The record should carry the same title the hit had; a different one makes the match a guess.

### `test(ctx)`

Optional. When it exists, the source's row in Settings has a **Test** button. Check that the source can be asked with the user's settings and return `true`, or a sentence saying what is wrong.

### `ctx`

```js
const r = await ctx.http.get("https://api.example.org/search", {
  query: { q: game.title },
  headers: { Authorization: "Bearer " + ctx.settings.get("apiKey") },
});
r.status;   // 200
r.url;      // the address after redirects
r.headers;  // lowercase names
r.text;     // the body as text
r.json();   // the body parsed as JSON

await ctx.http.post(url, { json: { … } });     // or form: { … }, or body: "…"

const doc = ctx.html.parse(r.text);             // a read-only HTML document
doc.text("h1.title");                           // text of the first match, or null
doc.attr("img.cover", "src");                   // an attribute of the first match, or null
doc.all("ul.genres li").map((li) => li.text()); // each match: text(), attr(name), all(sel), html()

ctx.settings.get("region");          // this extension's own settings only
ctx.date.parse("April 18, 2011");    // "2011-04-18", "2011-04", or null
ctx.normalize("Pokémon: Red!");      // the app's title key, to compare titles like the app does
ctx.language;                        // the interface language: "en", "pt-BR", "de"…
ctx.log("found 3 pages");            // a line in the app's log
throw ctx.unreachable("busy");        // the service cannot be asked now: not a failure
```

- Requests carry Heronite's user agent; a script cannot set `User-Agent`, `Host`, and the like.
- An HTTP error status is not an exception: check `r.status`.
- A request that cannot reach the service (offline, DNS, timeout) throws. If the call ends with that error, the lookup counts as "unreachable", not as a failure of your script.
- When the service answers but cannot be asked now (a 429 asking to slow down, a 503), `throw ctx.unreachable(message)`: the call ends as unreachable, exactly like a request that got no answer. The game is asked again later and it never counts towards "Stopped after errors". A plain error of your own, even with the same words, is a failure. `r.headers["retry-after"]` says how long the service asked to wait; a script has no timers, but a second try waits its turn at the manifest's rate.
- Requests go out at the manifest's `rate`. A request whose turn would come after the call's time limit is not sent: the call ends as unreachable, so a slow rate never turns into failures.

## Limits

Each call of `find`, `fetch`, or `test` may use:

| What | Limit |
|---|---|
| Time, requests and waits included | 10 s |
| Memory of the script's engine | 32 MB |
| Stack | 1 MB |
| Requests (each redirect counts) | 12 |
| One answer | 2 MB |
| All the answers of the call | 6 MB |
| One request | 8 s |
| Log lines | 20 |
| Hits of `find` | 25 |
| Data returned | 100,000 values, 8 MB of text, 32 levels deep |
| A request's address | 8 KB |
| A request's headers, query, and form | 64 KB together |
| HTML documents parsed | 8, 8 MB and 200,000 tags together; 4 MB each |

Going over a limit ends the call: the source answers "not found" for that game and the others carry on. After 5 failures in a row (errors and limits, not an unreachable network), the extension shows **Stopped after errors** in Settings with its last error, and is not asked until the user presses **Try again** or installs an update.

## What an extension can and cannot do

The script runs in QuickJS, an embedded JavaScript engine, in a sandbox of its own.

- It sends `GET` and `POST` requests only to the hosts its manifest lists. It cannot reach any other host, an IP address, a port, your computer, or your local network; a name that leads to any of them is refused, and so are redirects to them. The pictures it names are downloaded the same way.
- It reads only its own settings and the `game` above. It cannot read the app's settings, other sources' keys, your library, or your files.
- It has no file system, processes, sockets, timers, `eval`, `import`, `fetch`, or `XMLHttpRequest`: only standard JavaScript and `ctx`.
- Each lookup runs in a fresh engine, thrown away afterwards: nothing lasts between two lookups.
- What it returns is checked like the built-in sources' answers: plain text, capped lists, real dates, pictures only from its hosts, and only the fields it provides.

What a user should know: an extension sends the game's title and ids, and what the user types in its settings (keys included), to its hosts. The author's name is the author's own word. When an update is made by someone else or connects to new hosts, the installer says so and asks before the saved settings go to it.

## Sharing it

- **As a file:** zip the folder (the files at the top, or in one folder at the top). Anyone can install it with **Install from a file…**; the installer says "Installed from a file: nobody checked this source".
- **In Heronite's list:** open a pull request that adds your folder under `extensions/metadata/` (named after the id, with a `README.md`) and regenerates the list:
  ```bash
  python3 scripts/extensions-index.py           # rewrites extensions/metadata/index.json
  python3 scripts/extensions-index.py --check   # what the tests check
  ```
  Once merged it shows in **Get more sources** for everyone, marked "From the Heronite list". Heronite checks that the files people download are exactly the ones in the list (SHA-256 and size).
- **In a list of your own:** run the script with `--base <where your folders are served>` and `--out <file>`, serve the result over `https`, and tell people to add its address under **Get more sources → Lists…**.

Updates never install by themselves: when a list has a newer version, the gallery and the extension's row say so, and the user installs it.

## Trying it from the source code

If you build Heronite from source (see [CONTRIBUTING.md](https://github.com/RafaelGoulartB/Heronite/blob/main/CONTRIBUTING.md)), a small runner calls your extension against the real network with a throw-away data folder:

```bash
cargo run -p heronite-metadata-ext --example run -- path/to/mysource inspect
cargo run -p heronite-metadata-ext --example run -- path/to/mysource find "Portal 2" --steam 620 --language pt-BR
cargo run -p heronite-metadata-ext --example run -- path/to/mysource find "Super Metroid" --platform snes --file "Super Metroid (Japan, USA) (En,Ja).sfc"
cargo run -p heronite-metadata-ext --example run -- path/to/mysource search "Portal"
cargo run -p heronite-metadata-ext --example run -- path/to/mysource fetch 12345 --set apiKey=...
cargo run -p heronite-metadata-ext --example run -- path/to/mysource test
```

`find` prints what the app would merge and how sure the match is. Set `RUST_LOG=info` to see your `ctx.log` lines and errors. The full reference, with every detail of the checks, is `docs/EXTENSIONS.md` in the repository.

## Versions

`api` is the version of everything on this page. Heronite reads manifests of its version and older ones; a manifest with a higher `api` is refused ("made for a newer Heronite"). Additions that old scripts do not notice (a new `ctx` helper such as `ctx.unreachable`, a new optional key such as a hit's `altTitle`) keep the number; a change that would break a script raises it. Version 1 is the first.

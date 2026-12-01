# BeingDB chatbot template

**Make a chatbot that answers questions from your own facts and runs entirely
in the visitor's web browser.** You don't need a server, an AI subscription or
API keys, and nothing typed into the chatbot leaves the visitor's computer.
Publish it free on GitHub Pages.

This template ships with a small bookshop catalogue so it works straight away.
Replace the facts with your own and you have your own chatbot.

## How it works

```
question
  -> small language model, in the browser (WebLLM)   writes a database query
  -> BeingDB, in the browser (WebAssembly)           checks the query and runs it on your facts
  -> answer                                          comes from the facts, never from the model's memory
```

The language model only translates the question into a query. The answer always
comes from your facts, and **Show the facts** under each answer lists the
exact facts it came from.

## Make your own chatbot

Everything happens on GitHub, in your web browser. There is nothing to install.

### 1. Create your copy and publish the bookshop demo

1. At the top of this page, click **Use this template → Create a new repository**.
   Choose your account as the owner, give it a name (for example `my-chatbot`),
   keep it **Public** (GitHub Pages is free only for public repositories) and
   click **Create repository**.
2. In your new repository, open **Settings → Pages**. Under **Build and
   deployment**, set **Source** to **GitHub Actions**.
3. Open the **Actions** tab. GitHub already built your chatbot when it created
   the repository, but couldn't publish it because Pages wasn't turned on yet
   (the run shows a **Turn on GitHub Pages** warning). Click that run, then
   **Re-run jobs → Re-run all jobs**.
4. Wait about a minute for the run to turn green. Your chatbot is now live at

   ```
   https://<your-user-name>.github.io/<your-repository>/
   ```

   for example `https://jptmoore.github.io/my-chatbot/`. The link is also shown
   in the finished run (under **deploy**) and at the top of **Settings → Pages**.

Open it in Chrome or Edge on a laptop or desktop and click **Start the
chatbot**. It answers questions about the sample bookshop.

Tip: on your repository's main page, click the ⚙ next to **About** and tick
**Use your GitHub Pages website**, so the link appears there too.

### 2. Make it about your facts

1. Replace the files in [`predicates/`](predicates/) with your own facts (see
   [Write your facts](#write-your-facts)). To edit a file, open it and click ✏;
   to add one, use **Add file → Create new file** in the `predicates/` folder.
2. Edit [`chatbot.json`](chatbot.json): the title, topic, greeting, suggested
   questions and worked examples (see [Describe your chatbot](#describe-your-chatbot)).
3. Click **Commit changes**.

Every commit rebuilds and republishes the chatbot in about a minute, at the
same link. Reload the page to see the new version.

If a fact or an example is wrong, the run in **Actions** turns red with a
message saying what to fix, and the live chatbot stays as it was. To try a
change without publishing it, open a pull request: the Action builds and checks
it but doesn't publish.

## Write your facts

Facts live in `predicates/`, one file per kind of fact. For example,
[`predicates/written_by.pl`](predicates/written_by.pl):

```prolog
%! written_by(Book, Author)
% Relates a book to the author who wrote it.
written_by(pride_and_prejudice, jane_austen).
written_by(emma, jane_austen).
```

- **One fact per line**, ending with a full stop. Every fact in a file has the
  same name (`written_by`) and the same number of values.
- **The `%!` line names each value** (`Book`, `Author`), and the `%` line
  below it says what the fact means. Add both to every file: the language
  model reads them to understand your facts.
- **Values:** names are lowercase with underscores (`jane_austen`), text goes
  in quotes (`"A long title"`), numbers are plain (`42`, `7.99`), and dates
  start with `@` (`@1813`, `@1813-01`, `@1813-01-28`).
- **Use the same name for the same thing everywhere**, so facts connect:
  `written_by(emma, jane_austen)` and `published_in(emma, @1815)` together
  say when Jane Austen published *Emma*.
- **The chatbot displays names as words:** `jane_austen` is shown as
  "Jane Austen", so choose names that read well.

The full syntax is in BeingDB's
[query language guide](https://github.com/beingdb/beingdb/blob/main/docs/query-language.md).

## Describe your chatbot

[`chatbot.json`](chatbot.json) holds everything else about your chatbot:

| Field | What it is |
| --- | --- |
| `title` | The chatbot's name, shown at the top of the page. Its first letter is the logo. |
| `tagline` | One line under the title. |
| `topic` | What the facts cover, in a phrase: "a bookshop's catalogue: its books, their authors, …". The model uses it to recognise off-topic questions. |
| `greeting` | The chatbot's first message. |
| `placeholder` | Grey text in the empty question box. |
| `suggestions` | Example questions offered as buttons. Four are picked at random each time. |
| `examples` | Worked examples for the model (see below). |
| `model` | Optional: the [WebLLM model](https://github.com/mlc-ai/web-llm) to use by default. Visitors can choose another in the ☰ menu. |

### Examples teach the model your facts

The `examples` are the most important part of `chatbot.json`. Each one pairs a
question with the BeingDB query that answers it:

```json
{ "question": "What did Lewis Carroll write?", "query": "find Book\nwhere\n  written_by(Book, lewis_carroll)" }
```

or with the reason it can't be answered:

```json
{ "question": "Do you sell e-books?", "unsupported": "No predicate records formats." }
```

Aim for 10 to 15 examples that use your own facts and cover the kinds of
question people will ask: lookups, joins across two kinds of fact, dates,
counting ("how many"), ordering ("the longest"), and two or three questions
your facts can't answer. The [query language guide](https://github.com/beingdb/beingdb/blob/main/docs/query-language.md)
shows how to write queries; the examples in this template are a good start.

Every build checks every example query against your facts, and fails with a
clear message if one is wrong or returns nothing, so a broken example never
reaches your site.

## What visitors need

The language model runs on the visitor's graphics processor (WebGPU), so the
chatbot needs a recent **Chrome or Edge on a laptop or desktop**. The first
visit downloads the model (about 2 GB); the browser keeps it for later visits.
Phones and some browsers can't run it yet. The page says so instead of failing.

## What's in this repository

```
predicates/          your facts, one file per predicate
chatbot.json         title, topic, suggestions and examples
index.html, src/     the chat page (adapted from beingdb-webllm)
runtime/             BeingDB compiled to WebAssembly (from beingdb-wasm)
scripts/             build and check the site (run by the GitHub Action)
.github/workflows/   builds and publishes the site
```

You don't need to touch `src/` or `runtime/` to make your own chatbot. To change
the colours, edit the variables at the top of [`src/chat.css`](src/chat.css).

## Learn more

- [BeingDB](https://github.com/beingdb/beingdb): the database, its query language and server.
- [beingdb-wasm](https://github.com/beingdb/beingdb-wasm): BeingDB in the browser, and an
  [interactive tutorial](https://beingdb.github.io/beingdb-wasm/tutorial/) for the query language.
- [beingdb-webllm](https://github.com/beingdb/beingdb-webllm): the research behind this
  chatbot, with benchmarks of how well each model writes queries.

To move to a newer BeingDB, copy `main.bc.wasm.js`, `main.bc.wasm.assets/` and
`runtime.json` from beingdb-wasm's `prebuilt/` folder into `runtime/`. The
GitHub Action downloads the matching BeingDB release.

## License

MIT

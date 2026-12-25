# FolioVault

A personal book library and reading tracker. Move your bookmark in one tap, find any book from the keyboard, and keep the lines worth keeping.

![FolioVault dashboard](docs/dashboard.png)

## What it does

- **Bookshelf and progress.** Four statuses (Reading, Want to read, Finished, On hold). `+10 pages` and `+1 chapter` on every book in progress, with Undo. Start and finish dates fill themselves in.
- **Command palette.** `Ctrl/⌘ K` searches title, author, genre, ISBN and tags. Accents are optional: `marquez` finds Márquez.
- **Quotes, notes and shelves.** Markdown notes with page numbers, and any number of your own shelves.
- **Dashboard.** Books finished, pages read, average rating, genres and recent activity.
- **Export and import.** JSON and CSV, with a preview and row-by-row errors. An import saves everything or nothing.

When a book has a chapter count, `+1 chapter` also moves the page to the estimated end of that chapter.

## Shortcuts

| Keys | Action |
| --- | --- |
| `Ctrl/⌘ K` | Command palette |
| `N` | Add a book |
| `G` then `L` | Library |
| `G` then `D` | Dashboard |
| `Shift D` | Light or dark mode |
| `?` | Shortcut list |

## Run it locally

You need Node.js 20.19 or later, and either Docker or a PostgreSQL connection string.

```bash
git clone https://github.com/tamjnhhien/foliovault-app.git
cd foliovault-app
npm install
cp .env.example .env
npm run db:up        # PostgreSQL in Docker, on port 5436
npm run db:deploy    # create the tables
npm run db:seed      # 18 sample books (optional)
npm run dev
```

Open <http://localhost:3000>.

Without Docker, create a free database on [Neon](https://neon.tech) or [Supabase](https://supabase.com), put its URL in `.env`, and skip `db:up`. SQLite is not supported, because the schema uses PostgreSQL enums and arrays.

## Deploy to Vercel

1. Create a PostgreSQL database on Neon or Supabase. Copy the **pooled** and the **direct** connection strings.
2. Create the tables from your computer:
   ```bash
   DIRECT_URL="<direct connection string>" npm run db:deploy
   DIRECT_URL="<direct connection string>" npm run db:seed   # optional
   ```
3. Import the repository in Vercel. The default build settings work.
4. Add these environment variables, then deploy:

| Variable | Value |
| --- | --- |
| `DATABASE_URL` | The pooled connection string |
| `APP_PASSWORD` | A long password of your choice |

> **Set `APP_PASSWORD` on any public deployment.** FolioVault is made for one person and has no accounts. Without a password, anyone with the URL can read, edit and delete your library. With it, the browser asks for the password; any username works.

After a schema change, run `npm run db:deploy` against the production database again.

## File formats

**CSV** has one row per book. Only `title`, `author` and `totalPages` are required.

| Column | Format |
| --- | --- |
| `status` | `READING`, `WANT_TO_READ`, `FINISHED` or `ON_HOLD` |
| `rating` | 1 to 5 |
| `startedAt`, `finishedAt` | `YYYY-MM-DD` |
| `tags`, `shelves` | Separated by `;` |
| `notes` | A JSON list, as written by the export |

Also accepted: `genre`, `isbn`, `publishedYear`, `description`, `sourceUrl`, `currentPage`, `totalChapters`, `currentChapter`.

Set the ISBN column to text in your spreadsheet, or it may be rounded. The export puts an apostrophe before cells that a spreadsheet would run as a formula, and the import removes it.

**JSON** also keeps shelf descriptions and empty shelves. Neither format includes reading history.

## Development

```bash
npm run lint
npm run typecheck
npm test
npm run build
```

| Path | Contents |
| --- | --- |
| `src/app` | Pages and the export route |
| `src/components` | UI, with shadcn/ui primitives in `ui/` |
| `src/lib` | Rules without I/O: progress, search, validation, file formats |
| `src/server` | Database queries and Server Actions |
| `prisma` | Schema, migrations and sample data |

Built with Next.js, TypeScript, Tailwind CSS, shadcn/ui, Prisma, PostgreSQL, Zod and Zustand.

## Credits

Ideas came from [Linear](https://linear.app), [Notion](https://notion.so), [mybookshelf](https://github.com/Boris-Picard/mybookshelf), [booktrace](https://github.com/Open-Dev-Society/booktrace) and [BookShelf](https://github.com/MuhammadZaeem500/BookShelf). No code was copied from them. Sample ISBNs were checked against [Open Library](https://openlibrary.org).

[MIT License](LICENSE)

# nicolasbopp.dev

The code behind my site, [nicolasbopp.dev](https://www.nicolasbopp.dev). Next.js and TypeScript, hosted on Vercel.

## Running it

```bash
npm install
npm run dev
```

That is enough to see the site. The contact form sends its mail through [Resend](https://resend.com) and
does nothing until the variables from `.env.example` are filled in in `.env.local`.

## Where things are

All the text sits in `src/content`: `en.ts` and `de.ts`, plus `shared.ts` for whatever is the same in
both languages. A new project is one entry in each of the two files.

English is at `/` and German at `/de`. Both come from the same pages in `src/app/[lang]`, and
`src/proxy.ts` is what lets English go without a prefix.

The tech logos are from [Simple Icons](https://simpleicons.org). A technology I have not used on the
site before needs a line in `src/components/TechIcon.tsx`, otherwise it shows up without a logo.

Now and then I run my own [NodeRegrets](https://noderegrets.dev) over the dependencies:

```bash
npx noderegrets . --deep
```

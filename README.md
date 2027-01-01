# ValidationRoom example

A small Next.js and Supabase expenses app, tested by [ValidationRoom](https://github.com/reynolds-uk/validationroom) on every push and pull request.

[![ValidationRoom](https://validationroom.com/p/reynolds-uk/validationroom-example/badge.svg)](https://validationroom.com/p/reynolds-uk/validationroom-example)

The rules it should follow are in [validationroom.yaml](validationroom.yaml): each user only sees their own expenses, anonymous visitors can't read anything, the API needs a signed-in user, and `GET /api/expenses/[id]` only returns the caller's own expense.

The workflow in [.github/workflows/validationroom.yml](.github/workflows/validationroom.yml) uses the ValidationRoom GitHub Action. It starts Supabase and the app inside the job, makes test users, and tries to break each rule. On a pull request it comments the report and fails if a rule breaks. On `main`, a passing run is signed and published, which is what the badge shows.

The open pull request "Read expenses with the service key" changes the expense route in a way that is easy to write with an AI coding tool and easy to miss in review: it checks that someone is signed in, then reads the row with the service-role key, which skips Supabase's row-level security. ValidationRoom's comment on that pull request shows test user B reading test user A's expense. The flaw is planted on purpose, and the pull request will stay unmerged.

## Run it yourself

You need Node 22, Docker and the Supabase CLI.

```bash
npm install
supabase start
npm run dev
npx validationroom verify
```

## Licence

[Apache 2.0](LICENSE), the same as ValidationRoom.

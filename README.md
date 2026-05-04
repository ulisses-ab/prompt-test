# Todos

A minimal, cloud-synced todo app. Tasks are persisted to your Puter account and available on any device.

## Stack

- [Next.js](https://nextjs.org) (App Router)
- [shadcn/ui](https://ui.shadcn.com) + [Tailwind CSS](https://tailwindcss.com)
- [Lucide Icons](https://lucide.dev)
- [Puter.js](https://docs.puter.com) for cloud storage and authentication

## Getting started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) and sign in with your Puter account. Your todos are saved automatically and sync across every device you sign in to.

## How it works

The app uses `puter.kv` (a cloud key-value store) to persist todos as a JSON array. Authentication is handled entirely by Puter with no backend required.

## Puter.js

This project uses [Puter.js](https://docs.puter.com), a client-side SDK that gives web apps access to cloud storage, a key-value store, and user authentication without a custom backend. See the full documentation at [docs.puter.com](https://docs.puter.com).

## License

MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
# prompt-test

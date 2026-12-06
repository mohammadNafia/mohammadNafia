# Mohammed Nafia

Software engineer in Baghdad, Iraq, working on full-stack web development and applied AI.
AI and Robotics Engineering student at Al-Nahrain University.

[Personal Website](https://mohammednafia.com/) · [LinkedIn](https://www.linkedin.com/in/mohammed-nafia-7b58141ba)

Two threads run through my recent projects: checking what a language model generates
before anyone relies on it, and building interfaces that work as well in right-to-left
Arabic as in English.

## Selected projects

### [postgres-text-to-sql](https://github.com/mohammadNafia/postgres-text-to-sql)

A Text-to-SQL service for PostgreSQL that treats the model's output as untrusted input.
You ask a question in English and get back one SQL query that PostgreSQL has already
planned, and that cannot change data.

- Prompts are grounded in the live schema: tables, columns, types and foreign keys.
- Two gates. A sqlglot parser accepts only a single read-only query, with no DML or DDL
  anywhere in the tree, including data-modifying CTEs. PostgreSQL then plans the query
  with `EXPLAIN` on a connection where every transaction is read-only.
- Rejections go back to the model with the error, for a bounded number of retries.
- 50 tests, including integration tests that bypass the parser and confirm the database
  still refuses writes. CI runs them against PostgreSQL and starts the Docker Compose stack.
- The benchmark scores execution accuracy against reference queries, and its write-up
  includes the misses.

`Python` `FastAPI` `PostgreSQL` `sqlglot` `Ollama` `Docker` `GitHub Actions`

### [mohammednafia.com](https://github.com/mohammadNafia/portfolio)

My portfolio site, in English and Arabic, built on a design system I documented in the
repository so new sections stay consistent with old ones. Content is validated at build
time, and the site has Vitest unit tests and Playwright end-to-end tests. It is deployed
to Cloudflare Workers on a custom domain.

`Next.js` `TypeScript` `Cloudflare Workers` `Vitest` `Playwright`

### [dsp-speaker-separation](https://github.com/mohammadNafia/dsp-speaker-separation)

A digital signal processing course project. It cleans a noisy multi-speaker recording,
identifies who is speaking (pitch and MFCC), and separates overlapping speakers recorded
on three microphones with FastICA. FIR filters, STFT, pitch, MFCC and ICA are written from
scratch, with no MATLAB toolboxes. It includes an SNR experiment and a solved lab sheet.

`MATLAB` `DSP` `MFCC` `ICA`

### [AI Developers Festival website](https://github.com/mohammadNafia/ai---fest-)

The website for an AI festival in Baghdad, with speakers, agenda, partners and a contact
form. It is bilingual with full right-to-left layout for Arabic, keeps its content as
typed data, and lazy-loads each route. I wrote 79 of its 84 commits.

`React` `TypeScript` `Vite` `Tailwind CSS`

## Tools I use in these projects

Python, TypeScript, C#, MATLAB · FastAPI, React, Next.js, .NET · PostgreSQL ·
Docker, GitHub Actions, Cloudflare Workers · local LLMs through Ollama

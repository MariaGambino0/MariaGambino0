![Maria Gambino — full-stack developer. React, Angular, Next.js, Node.js, C#/.NET. I fix web apps that are already broken, and build LLM features that cite their sources.](banner.png)

Full-stack developer — **React, Angular, Next.js, Node.js, C#/.NET**. Based in Italy (CET),
working in English and Italian.

I build web applications and fix the ones that are already broken. I also build LLM
features — retrieval, structured output, streaming — the parts that decide whether an
AI feature is something a business can actually use, or just a demo.

**Day to day:** TypeScript and JavaScript · React, Next.js, Angular · Node.js · C# and .NET ·
HTML and CSS, Tailwind and Bootstrap · REST APIs · Claude and OpenAI APIs.

### The two repositories here

Both are small on purpose. Small enough to read in ten minutes is the only kind of
portfolio anyone actually opens.

**[nextjs-debug-casestudy](https://github.com/MariaGambino0/nextjs-debug-casestudy)** —
six realistic Next.js bugs, each with the commit that plants it and the commit that
fixes it, so you can reproduce the broken state yourself and read the diff of the fix.
The fixed state is [deployed](https://nextjs-debug-casestudy.vercel.app), so you can click through the app first.
Four of the six produce no error at all in development: they surface as *"sometimes"*,
*"only in production"*, *"only for one client"*. The written case study covers symptom,
reproduction, root cause, fix, and what stops it coming back.

**[docs-chat-demo](https://github.com/MariaGambino0/docs-chat-demo)** — ask questions
about your own PDFs and Word files. Every answer quotes the exact passage it came from,
and says *"not in your documents"* instead of inventing one. It streams the answer while
keeping it locked to a JSON schema, in a single API call. Runs free on a local model via
Ollama; switches to Claude or OpenAI with one line of config, using your key.

### How I work

- A bug you can reproduce is a bug you can fix. Everything else is guessing.
- *"I don't know"* is a valid answer — from a person, and from a model.
- Code a client cannot read is code a client cannot own. Both repos above are written
  to be read, and both say plainly what they deliberately do **not** do.

### Work with me

Available for freelance work on **[Fiverr](https://www.fiverr.com/marygamb)** — debugging,
web apps, and Claude/OpenAI integrations. Send a repository or a screenshot of the error
and I will tell you straight away whether I can help, and what it takes.

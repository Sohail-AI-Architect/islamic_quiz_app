# Islamic quiz

Answer a sequence of questions and see your score at the end of the quiz.

[![CI](https://github.com/Sohail-AI-Architect/islamic_quiz_app/actions/workflows/ci.yml/badge.svg)](https://github.com/Sohail-AI-Architect/islamic_quiz_app/actions/workflows/ci.yml) [![MIT](https://img.shields.io/badge/license-MIT-166534)](LICENSE) ![Next.js 16.5.3](https://img.shields.io/badge/Next.js%2016.5.3-155e75?style=flat-square) ![React 19](https://img.shields.io/badge/React%2019-374151?style=flat-square) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-6d28d9?style=flat-square)

[Check runs](https://github.com/Sohail-AI-Architect/islamic_quiz_app/actions) · [Report an issue](https://github.com/Sohail-AI-Architect/islamic_quiz_app/issues)

## How it works

The App Router page supplies the questions. A client component tracks the selected answer, advances the question index and renders the final score.

## Run locally

Use Node.js 24 and npm.

~~~sh
git clone https://github.com/Sohail-AI-Architect/islamic_quiz_app.git
cd islamic_quiz_app
npm ci
npm run dev
~~~

Open [localhost:3000](http://localhost:3000). No environment credentials are required.

## Verify changes

~~~sh
npm run lint
npm run typecheck
npm run build
~~~

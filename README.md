# Centuriz's Quiz

[Open Centuriz](https://centuriz1.vercel.app/) · [Sign in](https://centuriz1.vercel.app/sign-in)

Turn a topic you are studying into a practice quiz. Pick from suggested answers when you want to test recognition, or type your own answer when you want to test recall. Finished quizzes have a question-by-question review, so you can see what to study next instead of starting over.

## 1. Find your starting point

![Centuriz guest homepage: red markers identify account access, Google sign-in, and the quiz formats card.](docs/images/centuriz-home.jpg)

1. **Sign in / Sign up** (top right). Use these links if you want to use an email and password. Creating and playing quizzes requires an account; the homepage itself is public.
2. **Sign in with Google** (center). A shortcut to the Google sign-in flow. It does not start a quiz or generate questions.
3. **Multiple Quiz Types** (middle card). This is an explanation, not a mode selector. You choose your answer format later, when you create the quiz.

## 2. Sign in

![Centuriz sign-in screen: annotated Google button, email fields and sign-up link.](docs/images/centuriz-sign-in.jpg)

1. **Continue with Google** opens the provider sign-in flow.
2. **Email and password** is the alternative for an existing email account. Enter your credentials, then select **Sign in** below the password field.
3. **Sign up** opens registration if you do not yet have an account.

Both images show the public deployment in a signed-out browser. The account workflow below is described from the implementation; no real user's dashboard or results are pictured.

## 3. Make a practice set

Open **Quiz Me** from the [dashboard](https://centuriz1.vercel.app/dashboard). Enter a **Topic**, for example `Solar eclipses`. Set the **Number of Questions**: the form starts at five, and accepts 1–50. Choose **Multiple Choice** or **Open Ended**, then **Submit**. Submitting is the step that requests generated questions. For a quick review, start with five focused questions rather than a broad fifty-question set.

- **Multiple Choice:** select one of the offered answers and submit it. Move to the next question after answering. This format is useful when you want to compare alternatives.
- **Open Ended:** write the answer in your own words and submit it; **Ctrl+Enter** is the keyboard shortcut shown in the answer field. This format can give partial credit rather than treating every response as simply right or wrong.

## 4. Read the results

The **Summary** brings together the result, accuracy, time taken and list of questions. For multiple choice, accuracy is the share of questions marked correct. For open-ended quizzes, it is the average of the individual percentage scores. Those are different measures: a partially correct written answer can affect the average without counting as a fully correct response. Revisit an attempt from **History**, or return to the dashboard to try another topic.

## Run locally

Use a current Node.js version compatible with Next.js 16 (20.9 or newer), npm and a **development** PostgreSQL database. Keep secrets out of Git. Configure `DATABASE_URL`, `BETTER_AUTH_SECRET` and the local auth base URL (`BETTER_AUTH_URL`); supply `GEMINI_API_KEY` to generate quizzes. Google sign-in additionally needs `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` for your own OAuth app.

```bash
git clone https://github.com/Centurykoshi/quzify.git
cd quzify
npm install
# Configure the environment above for your development database first.
npx prisma migrate deploy
npm run dev
```

Open [localhost:3000](http://localhost:3000). The dev and production build scripts generate the Prisma client. See [package.json](package.json) for the commands, [the quiz form](src/components/QuizCreation.tsx) for configuration, and [the Prisma schema](prisma/schema.prisma) for stored game data.

Loading animation by [Storyset](https://storyset.com/).

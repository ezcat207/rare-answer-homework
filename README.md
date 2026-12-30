# Rare Answer Game: your homework

In this game, the rarer your answer, the more points you get.
It works already, but only halfway. You finish it!

## How to open it

Double-click `index.html`. It opens in your web browser.

To change it, open `index.html` in a text editor (in plain text mode). Save, then reload the page in the browser.

If something breaks, open the browser console to read the error (in Chrome: View, then Developer, then JavaScript Console).

## Your TODOs, in this order

Search the file for `TODO`. Do one, test it, then start the next.

1. **Scoring** (`scoreAnswer`). Points = 100 minus the percent of players who gave that answer.
   Test: if 40 of 100 players said "apple", "apple" is worth 60 points.
   Also decide: how many points for an answer nobody has given?
2. **Allowed answers** (`isAllowed`). Give each question a list of answers that count. Reject nonsense.
   Test: "asdfgh" is rejected, "mango" is accepted.
3. **Remember answers** (`saveAnswer`). Add new answers to the counts and keep them with `localStorage`. Load them when the page opens.
   Test: answer, reload the page, and check the count is still there.
4. **End screen.** Show the total score and an emoji share line, with a Copy button that uses `navigator.clipboard`.
   Test: press Copy, then paste into a note. If Copy does nothing when you open the file directly, try another browser.

Bonus, if you finish early: make it daily, so each day picks a different question from a longer list.

## Good to know

- The crowd numbers are **made-up example data**. They are not real people.
- `localStorage` only remembers answers in one browser on one computer. It does not collect answers from other players.

## Rules

- Use your own game name, questions and art. Do not copy any existing game.
- Buy nothing.
- Make no accounts.
- Store no personal data: no names, ages, schools, emails or photos.
- Keep questions kind. Nothing that could make someone feel bad or left out.

## Get your own copy on GitHub

GitHub is for ages 13 and up. Ask a parent before you make an account.

1. Sign in to GitHub. A parent helps with the password.
2. On this page, press **Use this template**, then **Create a new repository**.
3. Give it your own name. Choose **Public** only if a parent agrees: anyone on the internet can see it.
4. Press **Code**, then **Download ZIP**, unzip it and open `index.html`.
5. When you finish a TODO, open `index.html` in your repository on GitHub, press the pencil, paste your new code and press **Commit changes**.

Never put your real name, school, photo, address or passwords in the files or in your commit messages.

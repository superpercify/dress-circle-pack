# Dress Circle online pack

Extra questions, party cards and Apna Gaana playlists for the Dress Circle Bollywood game.
The Android app reads `pack.json` from this repository every time it opens.

## What is in pack.json

- `updated`: the date shown inside the app.
- `playlists`: the YouTube playlists offered in Apna Gaana. Each has a `name`, a `list` (the part after `list=` in a playlist link) and a short `note`.
- `questions`: extra quiz questions, grouped by question type. Each row is
  `[difficulty 1 to 3, question, [right answer, wrong, wrong, wrong], one-line fact]`.
  Add `, 1` at the end of a row for a film or song from before 2000.
- `party`: extra cards for the party rounds (`act`, `step`, `hum`, `who`), each `[prompt, hint]`.

Question types: songfilm, voices, dance, story, whoplayed, whichfilm, stars, jodi, emoji,
english, directors, scenes, classics.

Made for playing at home.

# Kia Scene Hai? online pack

Extra questions, party cards and Apna Gaana playlists for the Kia Scene Hai? Bollywood game (earlier called Dress Circle).
The Android app reads `pack.json` from this repository every time it opens.

## What is in pack.json

- `updated`: the date shown inside the app.
- `playlists`: the YouTube playlists offered in Apna Gaana. Each has a `name`, a `list` (the part after `list=` in a playlist link) and a short `note`.
  In place of `list`, an entry can have `video` (app version 1.9 and later): the id of one long video that holds
  many songs. The app then plays clips from different points in it. An optional `tracks` list of
  `[start second, "song name"]` lets the app start each clip inside a song and show its name.
- `questions`: extra quiz questions, grouped by question type. Each row is
  `[difficulty 1 to 3, question, [right answer, wrong, wrong, wrong], one-line fact]`.
  Add `, 1` at the end of a row for a film or song from before 2000.
- `party`: extra cards for the party rounds (`act`, `step`, `hum`, `who`), each `[prompt, hint]`.

- `replace` (app version 1.8 and later): a list of question types, for example `["emoji"]`. For each one the
  app drops its built-in questions and uses only the rows given here under `questions`. At least ten rows are
  needed, otherwise the built-in ones stay.
- `remove` (app version 1.8 and later): built-in questions to drop, by their exact question text, grouped by
  question type. A type is never taken below ten questions.

- `v2` (app version 2.1 and later, which can draw pictures in the emoji round): a block with its own `questions`,
  `replace` and `remove`, plus `skip` and `art`. For any question type named in `v2.skip` or `v2.questions`, these
  versions ignore the top-level rows, which are kept emoji-only for older versions. `v2.art` adds drawings: each is a
  list of `[fill colour, path]` layers on a 100 x 100 grid, used in a clue as `{name}`.

Question types: songfilm, voices, dance, story, whoplayed, whichfilm, stars, jodi, emoji,
english, directors, scenes, classics.

Made for playing at home.

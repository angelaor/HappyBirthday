# Happy Birthday

A personalised birthday surprise you can send as a link. A cartoon door opens, balloons float out, and the viewer walks into a party room packed with balloons. They pop one by one (or tap them yourself) until the room is clear, friends jump up from behind the table shouting "SURPRISE!!", and a cake with one lit candle per year appears while Happy Birthday plays in the style you pick: Hip-Hop / Rap, R&B, Pop, Country, Latin or K-Pop. Latin plays "Cumpleaños feliz" as salsa, with the words, banner and cards in Spanish. When the song ends, tap the candles to blow them out, then press **Birthday freebies** on the final card for a checklist of places that give free treats on your birthday.

**View the page:** https://angelaor.github.io/HappyBirthday

The plain link opens Angela's 42nd birthday. For someone else, add their name and age: https://angelaor.github.io/HappyBirthday/?name=Sam&age=30

The link starts working once GitHub Pages is turned on for `main` (see [Host it on GitHub Pages](#host-it-on-github-pages) below).

Everything is in one `index.html` file with no build step, so it runs on GitHub Pages or any static host.

## Personalise it

Add these to the end of the link:

| Parameter | What it sets | Example |
|-----------|--------------|---------|
| `name` | The birthday person (shown on the door, the banner and in the song lyrics) | `name=Name here` |
| `age` | How many candles are on the cake (one per year; 5 if left out) | `age=111` |
| `from` | Who the surprise is from | `from=Your name here` |
| `msg` | A message on the final card | `msg=Have%20the%20best%20day%20ever!` |
| `town` | Their town, so each birthday freebie gets a **Nearby** map link | `town=Atlanta` |
| `state` | Their state, used with the town for the **Nearby** links | `state=GA` |
| `style` | The song style: `hiphop`, `rnb`, `pop`, `country`, `latin` or `kpop` (R&B if left out) | `style=kpop` |

Example: `index.html?name=Name&age=111&from=Sam&msg=Have%20the%20best%20day%20ever!`

You can also press **Make one** in the bottom-right corner of the page and fill in the form. Under **Send it**, enter their mobile number (or leave it blank to choose a contact) and press **Send by text**: your phone's Messages app opens with the link ready to send. **Copy link** and **Share** are there too. The link carries every detail, so the person sees exactly what you set up.

## Host it on GitHub Pages

In the repository, go to Settings → Pages, choose "Deploy from a branch", pick `main` and `/ (root)`, and save. The page will be at https://angelaor.github.io/HappyBirthday/ a minute or two later.

## Sound

The song and sound effects are generated in the browser with the Web Audio API, so there are no audio files and nothing to license. The Happy Birthday melody is in the public domain. Browsers only allow sound after a tap, which is why the page starts with an "Open the door" button.

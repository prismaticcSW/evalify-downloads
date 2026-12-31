# Evalify: licence and credits

Evalify is free software: you can redistribute it and/or modify it under the terms of the
GNU General Public License as published by the Free Software Foundation, either version 3 of
the License, or (at your option) any later version. See [LICENSE](LICENSE).

Evalify is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without
even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

## Code adapted from other open-source projects

| Project                                                                                                                                                                                | Licence                  | What Evalify uses                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [En Croissant](https://github.com/franciscoBSalgueiro/en-croissant), © Francisco Salgueiro and contributors                                                                            | GPL-3.0                  | Board wrapper and bounds syncing (`app/src/components/Board.tsx`), game tree and its actions (`app/src/lib/tree.ts`), chessops helpers (`app/src/lib/chess.ts`), move list layout with variations (`app/src/components/MoveList.tsx`), eval bar (`app/src/components/Engine.tsx`), board shortcuts (`app/src/lib/keys.ts`), analysis board tabs, design only (`app/src/screens/AnalysisTabs.tsx`)                                                                                                                                                                                                                                                                                                                                                                                    |
| [SimpleChessBoard](https://github.com/hxim/simplechessboard), © hxim                                                                                                                   | GPL-3.0                  | Analysis board features: FEN/PGN/move-list box, edit mode, legal-move list, engine arrows, eval graph with marked mistakes, shareable link, play the computer (`app/src/screens/Analysis.tsx`, `app/src/components/EvalGraph.tsx`)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| [Chesskit](https://github.com/GuillaumeSD/Chesskit), © GuillaumeSD and contributors                                                                                                    | AGPL-3.0                 | The game rating: its method and formula for turning average centipawn loss into a rating (`estimateElo.ts`, itself from a Lichess forum post), rewritten in `core/src/review/rating.ts`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Prismic (a build of Orca), © 2026 Lovecast Inc.                                                                                                                                        | MIT                      | How coach agents are launched and kept running (`core/src/coach/sessions.ts`: Claude Code stream-json, Codex app-server, ACP) and how each agent's usage is read (`core/src/coach/usage.ts`: Anthropic's usage endpoint with Claude Code's sign-in, Codex `account/rateLimits/read`, Antigravity `/usage`), and the Coach page's chat layout (`app/src/components/CoachChat.tsx`, after Prismic's native chat: centred column, message bubbles, a "Worked for" bar that folds tool calls, hover copy and time, a bordered message box with the agent picker inside). Evalify's code is its own, written from Prismic's approach. MIT licence: permission is granted free of charge to use, copy, modify and distribute, provided the copyright notice and permission notice are kept |
| [omggif](https://github.com/deanm/omggif), © Dean McNamee                                                                                                                              | MIT                      | The structure of the GIF LZW encoder in `app/src/lib/gif.ts`, written anew                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| [Lichess puzzle database](https://database.lichess.org/#puzzles)                                                                                                                       | CC0 (public domain)      | The example positions for 47 tactics, mating patterns and ideas in the term cards (attraction 2rTVo and simplification FEGrQ added 2026-12-08) (`app/src/lib/tactics.ts`; each keeps its puzzle id). Theme names follow Lichess's puzzle themes (lila `PuzzleTheme.scala`, AGPL-3.0; names only, no code). Definitions and captions are Evalify's own. Also the Train page's puzzle library: Evalify downloads the database on request and keeps about 3.8 million well-tested puzzles in `~/.evalify/puzzles/puzzles.db` (`core/src/train/bank.ts`). The puzzle rating uses the Glicko-2 method (Mark Glickman, public description), as Lichess does; theme descriptions are Evalify's own                                                                                          |
| [Chess.com](https://www.chess.com/terms/desperado-chess) desperado and [triangulation](https://www.chess.com/article/view/triangulation3) pages                                        | Game positions are facts | The example positions for the desperado term (Georgadze vs L. Garcia, San Sebastián 1987) and the triangulation term (`app/src/lib/tactics.ts`, added 2026-12-08). Positions only; definitions and captions are Evalify's own, and the lines were checked with Stockfish and the Lichess tablebase                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| [lichess-org/chess-openings](https://github.com/lichess-org/chess-openings)                                                                                                            | CC0 (public domain)      | The named openings list in `packages/core/data/chess-openings/*.tsv`, used for Book moves and opening names (`core/src/review/book.ts`)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| [Lichess masters opening explorer](https://lichess.org/api#tag/Opening-Explorer)                                                                                                       | free API                 | Masters game counts per move, to tell theory from rare moves (cached locally, one request at a time)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) (model `Qwen3-TTS-12Hz-1.7B-Base`, GGUF files from `ggml-org/Qwen3-TTS-12Hz-1.7B-Base-GGUF`: Q4_K_M and mmproj Q8_0)                  | Apache-2.0               | The coach's voice, run on your computer. Shipped in "Evalify with voice" or placed in `~/.evalify/voice`; not in the plain download                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) (model `mlx-community/Qwen3-TTS-12Hz-1.7B-CustomVoice-6bit`, run once through [mlx-audio](https://github.com/Blaizzy/mlx-audio), MIT) | Apache-2.0               | Recorded the six reference clips in `packages/core/data/voices` (Ryan, Aiden, Vivian, Serena, Ono_Anna, Sohee), which the Base model copies                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) (`llama-server`)                                                                                                                    | MIT                      | Runs Qwen3-TTS on Mac, Windows and Linux (`packages/core/src/voice/tts.ts`)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| [transcribe.cpp](https://github.com/handy-computer/transcribe.cpp) 0.6.0, with ggml                                                                                                    | MIT                      | Turns what you say to the coach into text on your computer (`packages/core/native/listen.c`, `packages/core/src/voice/listen.ts`). Placed in `~/.evalify/listen`; not in the download                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Moonshine streaming models (GGUF files from `handy-computer` on Hugging Face)                                                                                                          | MIT                      | The English speech model transcribe.cpp runs. Placed in `~/.evalify/listen`; not in the download                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

## Libraries

- [chessground](https://github.com/lichess-org/chessground) (board) and [chessops](https://github.com/niklasf/chessops) (chess rules, PGN): GPL-3.0-or-later, by the Lichess team and Niklas Fiekas
- The arrow in the "forced move" badge (`app/src/components/GradeBadge.tsx`) follows chessground's own arrow shape (GPL-3.0-or-later)
- Chess piece set "cburnett" by Colin M.L. Burnett, shipped with chessground (GPL-2.0-or-later)
- [Motion](https://github.com/motiondivision/motion) (animation: the review's accuracy-by-phase graph, the Play page's bot carousel, menus and colour picker): MIT, by Matt Perry and contributors
- [NumberFlow](https://github.com/barvian/number-flow) (rolling numbers in that graph's tooltip and the bots' ratings on the Play page): MIT, by Maxwell Barvian
- [chess.js](https://github.com/jhlywa/chess.js) (core): BSD-2-Clause
- [three.js](https://github.com/mrdoob/three.js) (the moving wave, `app/src/components/Wave.tsx`): MIT
- [Model Context Protocol TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk): MIT
- [Transformers.js](https://github.com/huggingface/transformers.js) (`@huggingface/transformers`) and [ONNX Runtime Web](https://github.com/microsoft/onnxruntime) (`onnxruntime-web`): Apache-2.0 and MIT. They run the course video checks in the creator's browser; the WebAssembly runtime is served by Evalify, not a CDN. The core also uses ONNX Runtime Web 1.31.1 (its WebAssembly build, in Node) to run the Maia-3 model below
- React, Vite: MIT. lucide-react: ISC. Geist (SIL OFL 1.1), Source Serif 4 (SIL OFL 1.1)

## Programs Evalify talks to

- [Stockfish](https://stockfishchess.org): GPL-3.0. Run as a separate program over UCI. The desktop apps ship an unchanged copy of the official Stockfish 19 program (github.com/official-stockfish/Stockfish, release sf_19) with its licence, in resources/bin; its source is on the same page
- [Electron](https://www.electronjs.org): MIT. The desktop app's window and runtime (Electron 43.7.5, renamed, with Evalify's own icon and code inside; its licence and Chromium's are next to it)
- [resedit](https://github.com/jet2jet/resedit-js) 1.7.2 and [pe-library](https://github.com/jet2jet/pe-library-js) 0.4.1: MIT. Copies in packages/desktop/vendor put Evalify's icon and name on the Windows program when it's built; they aren't in the app
- [NSIS](https://nsis.sourceforge.io): zlib/libpng licence (its LZMA part: CPL 1.0 with an exception for installers). Makes the Windows installer
- Formulas for win chance and accuracy from [Lichess](https://lichess.org) (AGPL-3.0); formulas only, no code
- [Maia-3](https://github.com/CSSLab/maia3), the human-like chess model by the CSSLab at the University of Toronto: AGPL-3.0, which is compatible with Evalify's GPL-3.0-or-later. Evalify ships the 5M-parameter model as the ONNX conversion by bqrio ([huggingface.co/bqrio/maia3-onnx](https://huggingface.co/bqrio/maia3-onnx), file `maia3-5m.fp16.onnx`, SHA-256 `ca22fc3031975932e693f9758149302efc177749165443ed52de828add8864fa`, AGPL-3.0), unchanged, in `core/data/maia`. Evalify's own TypeScript (`core/src/engine/maia.ts`) re-implements the board and move encoding from the upstream Python (`maia3/dataset.py`, `maia3/utils.py`); added 2026-12-21. It powers the review's "players at your rating" note and the analysis board's human-like opponent

## Logos

- `packages/app/public/brands/lichess.svg` and `lichess-white.svg`: the Lichess logo by sadsnake1, from [lichess-org/lila](https://github.com/lichess-org/lila/tree/master/public/logo) (`public/logo/lichess.svg`, `lichess-white.svg`), unchanged. Not free-licensed: Lichess's COPYING.md allows it only to refer to lichess.org, which is all Evalify uses it for (signing in with Lichess, showing a Lichess account).
- `packages/app/public/brands/chesscom.png`: Chess.com's logo, used only to refer to Chess.com.

## Piece sets from Lichess

packages/app/public/pieces/lichess/ holds 12 piece sets from Lichess (lila, public/piece/), each with
its own Evalify name. Authors and licences (GPLv2+, GPLv3+, AGPLv3+, MIT, Apache 2.0, CC0, CC BY 4.0,
CC BY-SA 4.0) are listed in packages/app/public/pieces/lichess/CREDITS.md.

## BUA Dive

The coach's cursor and its use of the page come from [BUA Dive](https://github.com/AliSharjeell/BUADive), a voice agent for the whole computer, rewritten from Rust to TypeScript and limited to Evalify's own window:

- `packages/app/src/lib/hand/motion.ts`: the cursor's motion, ported from `crates/buadive-cursor/src/overlay.rs`.
- `packages/app/src/lib/hand/controls.ts`: the short list of controls with ids, and the check that a control is still the same one before it's used, after `crates/buadive-uia/src/types.rs`.

BUA Dive's license:

```
MIT License

Copyright (c) 2026 Ali Sharjeel

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Sounds and icons

- The Brilliant sound is made in code with Web Audio (`playBrilliant` in `app/src/lib/sound.ts`).
- Move-grade icons in `app/public/grades/`: Evalify's own, made in ChatGPT.

## Coach icons

The Claude, OpenAI (Codex) and Antigravity icons in `packages/app/src/components/AgentIcon.tsx` and `packages/app/public/agents/antigravity.png` come from the Prismic app (MIT). The marks belong to Anthropic, OpenAI and Google, and are used only to show which of their agents is your coach.

## World Championship page

- Moves, clocks, results, player details and player photos come live from Lichess's public broadcast relay (lichess.org/api, broadcasts), which relays the official boards. Photos are shown with their credit (Dominik Töpfer / Lichess). Evalify's grades, win chances and notes are its own Stockfish.
- Video: the official FIDE, Chess.com and ChessBase India YouTube channels, embedded with YouTube's privacy-enhanced player (youtube-nocookie.com).

## Players' games database

- The Tournaments page lists events, rounds, boards, clocks and games live from Lichess's broadcast API (lichess.org/api, broadcasts; CC BY-SA 4.0). Games saved to your library keep their Lichess link as the credit.
- Over-the-board games come from the [Lichess broadcast database](https://database.lichess.org/#broadcasts) (games from events Lichess relayed since 2020), licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Evalify downloads the monthly files on the user's computer, checks each against Lichess's published SHA-256, and stores the games in its own format (`~/.evalify/otb/otb.db`). The database built from them is an adaptation under the same licence: anyone sharing it must credit Lichess and keep CC BY-SA 4.0. Engine events relayed there (TCEC, CCRL) are left out. The panel credits the source under the explorer.
- Player cards show ratings, federation, birth year and photos from Lichess's copy of the FIDE ratings list (lichess.org/api/fide/player), fetched one at a time when a card opens. Photos keep their credit.

## Openings

- Pasting a Lichess study's link downloads its PGN through the [Lichess study API](https://lichess.org/api#tag/Studies) (one request).
- The openings library uses the CC0 lichess-org/chess-openings list credited above.

## Courses

- Course videos are checked in the creator's browser before upload. Two models are downloaded from Hugging Face into the browser's cache on first use; neither is shipped with Evalify:
  - [AdamCodd/vit-base-nsfw-detector](https://huggingface.co/AdamCodd/vit-base-nsfw-detector) (Apache-2.0), quantized file `onnx/model_quantized.onnx` (about 89 MB): scores sampled frames.
  - [onnx-community/whisper-base](https://huggingface.co/onnx-community/whisper-base) (Apache-2.0; Whisper by OpenAI, MIT), quantized encoder and decoder (about 77 MB): makes the captions.
- Creator FIDE IDs are looked up in Lichess's copy of the FIDE ratings list (lichess.org/api/fide/player). Sign-in uses Lichess OAuth (no permissions asked) or a code on a Chess.com profile, read through Chess.com's public API.
- Payments use [Razorpay Route](https://razorpay.com/docs/payments/route/) when the courses server has Razorpay keys; Evalify keeps 15% of each sale.

## Charity logos (Support page)

- `packages/app/public/charities/balkanski-logo.webp` and `balkanski-logo-dark.webp`: the logo of the Minu Balkanski Foundation (balkanski-foundation.org). It belongs to the foundation and is shown only to identify them as the charity of the week; it is not covered by Evalify's GPL licence.
- `packages/app/public/charities/sharo-logo.webp` and `sharo-logo-dark.webp`: the logo of the Sharo Foundation (sharo.bg), used as-is. It belongs to the foundation and is shown only to identify them as the charity of the week; it is not covered by Evalify's GPL licence.
- `packages/app/public/charities/juacademy-logo.svg`: the logo of JUAcademy (juacademy.com), used as-is. It belongs to JUAcademy and is shown only to identify them as the week's pick; it is not covered by Evalify's GPL licence.
- `packages/app/public/charities/sahar-logo.webp`: the logo of Sahar Education (sahareducation.org), used as-is. It belongs to them and is shown only to identify them as the charity of the week; it is not covered by Evalify's GPL licence.
- Brilliant move sounds (packages/app/public/sounds), trimmed and converted to AAC, otherwise unchanged:
  - `brilliant-whoosh.m4a`: one whoosh from "weird whooshes" by bosslevelaudio (https://opengameart.org/content/wierd-whooshes), used under CC0.
  - `brilliant-boom.m4a`: the first 3 seconds of "Big low frequency explosion boom" (hjm-big_explosion_3.wav) by Varkalandar (https://opengameart.org/content/big-low-frequency-explosion-boom), licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/), faded out at the end.
- Player photos in Chess Wrapped's "You play like…" card are shown from Wikimedia Commons, not copied into Evalify. Each is credited on the card with its photographer and licence (CC0, public domain, CC BY or CC BY-SA); the list is in packages/app/src/data/players.ts.

## Witty_Alien bot (Play page)

- The Witty_Alien bot (packages/app/src/data/witty.ts) is based on CM Volen Dyulgerov ("Witty_Alien"), the Chess.com streamer who created the Alien Gambit. It is here with permission given through an admin of his Discord server (December 2026), and will be taken out whenever he asks. He didn't make it and isn't responsible for it. His lines are his own catchphrases, written down from his public YouTube Shorts (@Witty_AlienClips) and his Chess.com "Creator of the Month" interview (October 2026); his name and catchphrases belong to him.
- His opening choices (packages/app/src/data/bots/witty-book.json) are counts of the moves he played in his 100 newest public Chess.com games, as of 21 December 2026.
- His voice: packages/app/public/bots/witty/*.m4a are 30 short recordings of him from his own YouTube channel (@Witty_AlienClips), cut and levelled, otherwise unchanged; no computer voice is used. Used with permission given through an admin of his Discord server (December 2026). The recordings belong to him and are not covered by Evalify's GPL licence. They come from:
  - "I cant BELIEVE we beat the GOAT!! NEWS INTERVIEW ON LIVE!!" (https://www.youtube.com/watch?v=hkhrumks1Dg): whats-up, entertained, punish, queen, brilliant, lets-go, bamboozled, i-suck, checkmate, why-you-here, well-played, cooked-loss, destroyer, destroyer-2, gambit-legacy, you-dare, alien-gift, take-pony
  - "I FACED MY OWN BOT!!" (https://www.youtube.com/watch?v=nSnKht9UfF0): legacy, potter, cheater, messed-up
  - "I Challenged the 2nd Best Chess Player in the World for 20 Games!" (https://www.youtube.com/watch?v=YsSBxpJk9FA): no-mercy-1, no-mercy-2, lock-in, im-cooked, brilliant-twice
  - "I played Andrea Botez!" (https://www.youtube.com/watch?v=Z-Xjjp-Z6qM): everybody, dream-1, dream-2
- His pictures (packages/app/public/bots/witty/*.webp) are cartoon drawings of him made for Evalify with ChatGPT's image generator from a reference photo (December 2026), used as they came out (the sparkles were removed from alien.webp). His likeness belongs to him; the pictures are not covered by Evalify's GPL licence.

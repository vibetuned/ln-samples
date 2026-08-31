# Alice's Adventures in Wonderland — ln-reader demo sample

A 12-minute slice of a full ln-vox render, small enough to commit.
It straddles a chapter boundary so every reader feature is exercisable:

| Feature | How to check it |
|---|---|
| Text-highlight auto-follow | Open the EPUB alongside the audio; the current beat highlights as it plays. |
| Chapter-relative scrubbing | Two chapters are present — scrub within one, then across the boundary. |
| Chapter transition | The boundary sits near the middle of the sample, at ~6.6 min. |
| Inline images | 3 illustration(s) trigger during playback. |

## Files

| File | What it is |
|---|---|
| `alice-sample.m4b` | The audio slice — `-c copy` from the real render, no re-encode. |
| `alice-sample.epub` | The **complete** synced EPUB (it is the small half). |
| `sync_manifest.json` | 61 beats + 3 visual elements, timings rebased so the sample starts at 0. |

## Chapters in this sample

1. **II: The Pool of Tears** — starts at 0.0 min
2. **III: A Caucus-Race and a Long Tale** — starts at 6.6 min

Cut from `demo/alice` covering 31.5–43.5 min of the full book.
Beats outside that range have no timing here — that is what makes it a sample.

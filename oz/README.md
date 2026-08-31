# The Wonderful Wizard of Oz — ln-reader demo sample

A 12-minute slice of a full ln-vox render, small enough to commit.
It straddles a chapter boundary so every reader feature is exercisable:

| Feature | How to check it |
|---|---|
| Text-highlight auto-follow | Open the EPUB alongside the audio; the current beat highlights as it plays. |
| Chapter-relative scrubbing | Two chapters are present — scrub within one, then across the boundary. |
| Chapter transition | The boundary sits near the middle of the sample, at ~6.5 min. |
| Inline images | 20 illustration(s) trigger during playback. |

## Files

| File | What it is |
|---|---|
| `oz-sample.m4b` | The audio slice — `-c copy` from the real render, no re-encode. |
| `oz-sample.epub` | The **complete** synced EPUB (it is the small half). |
| `sync_manifest.json` | 57 beats + 20 visual elements, timings rebased so the sample starts at 0. |

## Chapters in this sample

1. **Chapter XI. The Wonderful Emerald City of Oz** — starts at 0.0 min
2. **Chapter XII. The Search for the Wicked Witch** — starts at 6.5 min

Cut from `demo/oz` covering 161.3–173.3 min of the full book.
Beats outside that range have no timing here — that is what makes it a sample.

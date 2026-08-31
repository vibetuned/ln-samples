# ln-reader demo samples

Twelve-minute slices of four full ln-vox renders — small enough to commit, but
each one straddles a chapter boundary so the reader's features are all
exercisable without downloading a 150–220 MB book.

| Sample | Book | Size | Beats | Images | Chapters in the slice |
|---|---|---|---|---|---|
| [`alice/`](alice/) | Alice's Adventures in Wonderland | 19 MB | 61 | 3 | II: The Pool of Tears → III: A Caucus-Race and a Long Tale |
| [`oz/`](oz/) | The Wonderful Wizard of Oz | 19 MB | 57 | 20 | Chapter XI. The Wonderful Emerald City of Oz → Chapter XII. The Search for the Wicked Witch |
| [`flatland/`](flatland/) | Flatland: A Romance of Many Dimensions | 9 MB | 43 | 8 | § 14.— How I vainly tried to explain the nature of Flatland. → § 15.— Concerning a Stranger from Spaceland. |
| [`fairy-dreams/`](fairy-dreams/) | Fairy Dreams: or, Wanderings in Elf-land | 13 MB | 32 | 2 | THE FROST-MAIDEN → UNDER THE SEA |

## What each folder holds

- `*-sample.m4b` — the audio, `-c copy` sliced from the real render (no
  re-encode, so it is exactly what the pipeline produced), with chapter
  markers rebased to the slice.
- `*-sample.epub` — the **complete** synced EPUB, carrying `data-beat-id`
  spans for text-highlight auto-follow. It ships whole because it is the small
  half; only the audio is a sample.
- `sync_manifest.json` — beats and visual elements inside the window, every
  timestamp rebased so the sample starts at 0.
- `README.md` — what that particular slice demonstrates.

## What to check in the reader

| Feature | How |
|---|---|
| Text-highlight auto-follow | Play the audio with the EPUB open; the current beat highlights. |
| Chapter-relative scrubbing | Two chapters are present — scrub inside one, then across. |
| Chapter transition | The boundary sits mid-sample, not at an edge. |
| Inline images | Illustrations trigger at their timestamps during playback. |

Every beat in each manifest has a matching span in its EPUB — samples carry no
timings that point at nothing.

## Rebuilding

```bash
LNVOX_VOICEBANK=voicebank-demo uv run lnvox sample demo/oz \
    --title "The Wonderful Wizard of Oz" --out samples/oz
```

Chapters are auto-picked: every consecutive pair is scored on what its
*realised window* would contain — pairs whose window holds at least three
illustrations, ranked by distinct speaking voices. Override with
`--chapters 14,15`, and change the length with `--minutes`. See DESIGN.md §22.

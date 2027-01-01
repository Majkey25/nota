# Piano roll paste preview, Nota #1614

This benchmark compares `c3121d795a0eb1b09551c0c5521596c85cdee0b3` and `72221069d7834440d1fa8ad863434d9f2f90e9bf`. The two versions of PianoRollView.cs match the measured sources after LF normalization.

The harness measured the extracted traversal of one visible clip. The overlap cases include the actual NoteOverwrite.Fate calculation. No painting, audio, input dispatch or other UI work was timed. The validation cases use only the count of selected notes in place of Fate. The separate counts file measures the calls to the predicate in TrueForAll. N means N original notes and N selected copies.

I ran the harness on Windows x64 with an AMD Ryzen 5 3600, .NET SDK 10.0.405 and .NET 10.0.16. Tiered compilation was off. The tables report medians across 11 paired rounds with alternating order. Times in samples.csv and summary.csv are in nanoseconds per traversal.

| Overlap case | Before | After |
| --- | ---: | ---: |
| 4,096 originals, unchanged selection | 246.64 ms | 143.92 ms |
| 4,096 originals, one selection member replaced | 240.00 ms | 140.52 ms |
| One original, unchanged selection | 113 ns | 110 ns |

The warm 4,096-note pass allocated 262,144 bytes before and 64 bytes after. Only the repeated selection validation was eliminated. The remaining overlap calculation can still visit a quadratic number of pairs. Tiny controls varied in both directions. The settled and empty controls did no selection validation on either version.

The checks covered the two drawing layers, ownership, ghosts, hidden rows, removal, cutting and unchanged notes. Replacing a selection member without changing the count produced the expected new preview on the next pass.

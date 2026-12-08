# Indirect Response without Correlation

Ruicheng Bao · First posted here on **December 8, 2026**.

A perturbation of one subsystem can change the steady state of another even when the two are statistically independent in a snapshot. For the diffusions studied here, a response must show up in a time-lagged correlation. In a nine-state jump process, the target responds even though the source and target are independent at every pair of observation times.

| Version | Manuscript | Supplemental Material |
| --- | --- | --- |
| December 8 working draft | [Main text and End Matter](main.pdf) | [Supplement](supplement.pdf) |
| November 22 archive | [Watermarked manuscript](archived-main.pdf) | [Archived supplement](archived-supplement.pdf) |

The November manuscript already contains all the main results. See [pp. 3–4](archived-main.pdf#page=3) for the linear example, the role of feedback, suppression by correlations and the dissipation bound, and [p. 8](archived-main.pdf#page=8) for the contrast between diffusions and jumps. The [archived supplement, Sec. S4](archived-supplement.pdf#page=4), gives the nine-state construction. The December working draft contains all the core results. It revises the presentation and makes this contrast explicit in the Discussion. Further revisions are planned to polish the text.

The [OpenTimestamps proof](archived-main.pdf.ots) links the exact watermarked manuscript to [Bitcoin block 976979](https://blockstream.info/block/00000000000000000000ac83ca18e24308cff44eb4e3b12d38330510ff094610), dated **November 22, 2026 at 02:56:26 UTC**. The archived supplement has a recorded SHA-256 digest and no separate timestamp proof. [Initial receipt](../../timestamps/initial/indirect-response/archived-main.pdf.ots) · [Block header and hashes](../../timestamps/indirect-response/record.json) · [Checksums](SHA256SUMS).

To verify the archived manuscript from the repository root, run `ots verify papers/indirect-response/archived-main.pdf.ots` with the [OpenTimestamps client](https://github.com/opentimestamps/opentimestamps-client) and a synced Bitcoin Core node.

To check all files in this release, run `shasum -a 256 -c papers/indirect-response/SHA256SUMS` from the repository root.

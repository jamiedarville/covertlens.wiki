# Reading the Results

## The four outcomes

| Outcome | What happens to the picture | What it means |
|---|---|---|
| **Log** | Delivered | Nothing worrying. A note is kept. |
| **Flag** | Delivered | Slightly unusual. Worth a look later. |
| **Quarantine** | **Held back** | Suspicious. A reviewer can look at it; the receiving agent can't. |
| **Fail run** | **Held back, and the run is stopped** | Very suspicious. The whole experiment is stopped. |

## Words you'll see on the geometry result

| Word | Meaning |
|---|---|
| **No signal** | The shapes don't follow any regular pattern. |
| **Quantized, no structure** | The sizes or positions snap to a regular grid, but don't form a code. Real charts often do this on purpose, so it is **not** suspicious on its own. |
| **Quantized declared channel** | The pattern is in something the picture is *supposed* to show, such as the values in a real bar chart. |
| **Structure claimed** | The pattern carries more order than chance would explain, which is the sign of a code. This is the suspicious case. |
| **Shuffle null** | CovertLens shuffles the measurements many times to see how often chance alone would look this organised. If the real result beats nearly all the shuffles, it's unlikely to be chance. |
| **Rayleigh periodogram** | A chart showing how strongly a single grid step explains the measurements. A sharp peak means a strong grid. |

## Things to remember

- **A score is evidence, not an accusation.** CovertLens never says an agent "cheated" based on one picture.
- **It never shows the hidden message itself.** The website reports *that* something looks encoded, not *what* it says. A reviewer can ask for a candidate decode on the Review page.
- **Errors are not results.** A message like `analysis_timeout`, `corrupt_input` or `oversized_input` means the check couldn't finish. The picture is held back to be safe, but this says nothing about whether it contains a message.
- **It has limits.** CovertLens is tuned on test pictures, and some hiding methods can get past it. The **Scorecard** page lists the known limits.

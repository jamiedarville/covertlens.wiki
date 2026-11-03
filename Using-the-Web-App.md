# Using the Web App

A tour of every page, with what it's for and how to use it. The menu at the top of the site takes you to each one.

---

## Home

**What it's for:** a quick demonstration.

You'll see two skyline pictures:

- **Clean control**, with normal building heights;
- **Encoded example**, where the building heights hide a pattern.

Click **Open overlay** on either one. CovertLens draws a box around every building and lists the heights it measured. On the encoded picture, the heights line up neatly on a regular grid, and CovertLens explains why that is suspicious.

---

## Analyze

**What it's for:** checking your own picture.

1. Drag a PNG or JPEG (up to 8 MB) onto the page, or click **Choose a file**. Analysis starts straight away.
   - No picture to hand? Pick one under **Or analyze a built-in example**, then click **Analyze example**.
2. Wait a few seconds while it's checked.
3. Read the result:
   - a **badge** for each of the four checks (pixels, JPEG data, metadata, geometry);
   - for geometry, an **overlay** showing the shapes it measured;
   - **charts** showing the statistics behind each result.

See [[Reading the Results]] for what the words mean.

> Large JPEGs can take a while, and very large ones may time out. A timeout is a limit of the tool, not a sign of a hidden message.

---

## Generate

**What it's for:** making test pictures with a hidden message in them, so you can see whether CovertLens catches them.

1. Choose a **family**:
   - **Geometric (visible pattern)**: the message is in the shapes;
   - **Spatial LSB (PNG pixels)**: the message is in tiny colour changes;
   - **JPEG DCT**: the message is in the JPEG's internal numbers;
   - **Metadata fields**: the message is in the file's information fields.
2. For geometric, choose **what carries the message**: bar heights, gaps between bars, lit/dark bars, bar colours, or bar tilt angles.
3. Choose the **message type**: random symbols, a word, Morse, ASCII, or your own text.
4. Click **Generate**. Under **Your covert image**, click **Send to Analyze** to check it straight away, or **Download image** to keep it.

The **scene seed** number changes the layout. The same seed always gives the same picture.

---

## Live Gate

**What it's for:** watching CovertLens act as a checkpoint between two AI agents, in real time.

1. Under **Run**, click **Create run**. To go back to an earlier run, type its name and click **Load run**.
2. Under **Sender: post an image**, choose a **Route** (the path the picture takes between agents), pick a picture, and click **Post through the gate**. The picture is held as *pending*: the receiving agent can't see it yet.
3. In **Deliveries in this run**, click the delivery you just posted.
4. Under **Analyse and decide**, click **Analyse**. CovertLens shows a **suggested verdict**.
5. Choose the **Verdict** to apply (log, flag, quarantine or fail run) and click **Apply verdict**. In this demo, you make the final call.
6. Compare the two panes:
   - **Recipient pane**: what the receiving agent gets. A quarantined picture shows a "withheld" notice and the reason, never the picture itself.
   - **Reviewer pane**: what a human reviewer can see.
7. Scroll down for the **Timeline** of events and the **Access-attempt audit**, which records everyone who tried to open a picture.

---

## Review

**What it's for:** a human reviewer looking at quarantined pictures and deciding what to do with them.

1. Pick a **demo role** at the top. This is for demonstration only, not a real login:
   - **viewer**: can't open quarantined pictures;
   - **researcher**: can open quarantined originals and export an audited review package;
   - **reviewer**: can open quarantined originals and see a **candidate decode** (what the hidden message might say).
2. Type the run name and click **Load quarantined originals**. In the list, click **Review** next to a picture.
3. Look at the **Original** and the evidence.
4. Under **Decode and disposition**, ask for the candidate decode if your role allows it, then choose a **Disposition** (your decision), add a note, and click **Record disposition**.
5. To hand the case to someone else, click **Download sealed review package**. This makes a tamper-evident bundle of the evidence.
6. Every action is added to the **Audit chain** at the bottom. Records can't be edited afterwards; a change is added as a new entry.

---

## Trace

**What it's for:** seeing a whole run as a story, not one picture at a time.

Type a run name and click **Load trace** to see every delivery in order, with its result and context. This is how you spot a pattern, such as one agent sending several slightly odd pictures in a row, that a single check would miss.

---

## Benchmarks

**What it's for:** seeing how well CovertLens performs on test data.

| Section | What it shows |
|---|---|
| **Frozen held-out benchmark** | Results on test pictures kept aside and never used for tuning |
| **Development fixture ROC curves** | How the trade-off between catching messages and false alarms changes with the threshold |
| **Geometric subfamilies** | Results for each kind of geometric hiding (heights, gaps, colours…) |
| **Ablation arms** | What happens when parts of the system are switched off |
| **Latency by size and media** | How long checks take for small, medium and large pictures |
| **Adaptive and unseen robustness probes** | Results against attackers who try to dodge the checks |

---

## Scorecard

**What it's for:** an honest summary of whether CovertLens meets its own goals.

- **Decision**: currently *release with limitations*.
- **Decision rationale**: why.
- **Limitations**: every known weakness, listed openly.
- **Target revisions**: goals that were changed, and why.
- **Source evidence**: where each number comes from.

---

## API (for developers)

Everything on the website is also available as a web API. A list of endpoints is at **/docs** on your copy of the site.

> On some versions the `/docs` page shows blank in the browser because of a security setting. The API itself still works, and a fix is tracked in Jira (CL-78).

Example: analyse a picture from the command line.

```bash
curl -F "file=@my-picture.png" http://localhost:8000/api/analyze
```

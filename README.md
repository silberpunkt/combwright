# Combwright

**[Combwright takes a bundle of snaps of one thing and entwines them into a single clean plate, so that a scene scattered across many photographs can be seen whole. One page, no install, no network.](https://silberpunkt.github.io/combwright/)**

Open it on the web at [silberpunkt.github.io/combwright](https://silberpunkt.github.io/combwright/), or open `combwright.html`, and load a picture or a `.zip` of them. The snaps are cleaned, pinned to one another, and fused past any single frame into a plate truer than any one of them — the picture the person wished they had.

[![Combwright in Night: the Intertwine view, six scattered snaps of one gridded form entwined into a single upright plate, with the Working Images filmstrip below and the Inspector reading the fuse](pictures/combwright%2C%20six%20snaps%20entwined%20.png)](https://silberpunkt.github.io/combwright/)

*Six snaps of one form — scattered across rotation, a mirror, and a change of size — found their own hero and came together. The Inspector reads it back: mean correspondence, the grid's unit, the confidence of the fuse.*

> See how, the bramble and the rose, intertwine?
>
> User1

## What it does

A thing photographed many times is never photographed the same way twice. The camera turns, the light shifts, one frame has what another lacks. Combwright takes that bundle — your own snaps, or a `.zip` of them — and makes from the many one plate: cleaned to a faithful grayscale, pinned frame to frame, and fused by agreement rather than by stacking. Where the frames agree it is certain; where they disagree it says so, and does not draw an edge it never saw.

It was built for the aerial record of crop formations, where one night's work is caught from a dozen headings over a dozen passes, and no two photographs stand the same way up. But it asks nothing of its subject beyond this: that the snaps be of one thing.

## How a bundle becomes one plate

The work reads left to right across the view tabs, which are the pipeline in order: **Intertwine**, **Floriate**, **Flowerbox**, **Prophany**, **Djehuty**. Intake, then lay, then scribe.

In **Intertwine**, each snap is **cleaned** — cover-fit to a square of 512 or 1024, made a quality luma grayscale, and range-expanded by a 1-and-99 percentile stretch so the laid crop stands bright against the standing. Then the snaps are **pinned**: each is aligned to a reference by a similarity search — a coarse translation sweep scored by normalized cross-correlation, then a rotation-and-scale refine — and the correspondence of each is kept. Then they are **entwined**: a per-pixel median across the aligned stack, robust to a minority branch, so a tailed frame does not smear an untailed one. The confidence of each pixel comes from how the frames agree there, and from how many saw it.

Certainty is drawn as **granular light**: each pixel is a speck set with a probability equal to its confidence — a dense flood where the frames agree, sparse specks where they do not, held still by a per-pixel hash. The plate never draws an edge it did not see. There is no carnival coat on the reconstruction.

## The hero method

The hardest part of a scattered bundle is that nothing tells you which way is up. Combwright finds out for itself, by the method User1 has plowed through a lifetime of graphic-design prepwork, which turns out to have an official name — **Radon**.

Press **Auto-orient & entwine**. Each snap is first **collimated** — centred on its brightest mass — and **windowed** with a radial falloff that de-weights the disagreeing extents and erases the square frame, which would otherwise fake an x,y axis the content never owned. Then each is read by the Radon transform: the angular energy at every degree, where the picture's lines stand. The readings are blended into a consensus — the ur-form's angular voice, how the world likes to see this shape — and the single snap most like that consensus becomes the **hero**.

From the hero, every other snap is brought home. Radon fixes the continuous angle; the quarter-turns, the up-or-down, and the mirror are settled by correlating a small discrete set of poses against the hero and keeping the best. Scale is searched the same way, over a geometric sweep of sizes, so a snap taken closer or farther still finds its place. What cannot be brought into agreement stays low in correspondence and marked Troubled, and the person may excuse it and run again. **Centre, axis, scale, up-down, and mirror** — the five noble folds, settled, so the process manages itself.

## Pins, and the straightening

When an eye is wanted, it is there. Drop four **pins** on the plate — the corners of a thing that should be square, a pad or a length of road — and **Rectify** straightens the whole plate around them, not by zooming into the box but referentially, so the pinned rectangle lands at its own size and place and the scene around it comes along, deskewed. The mathematics is THOTH's four-corner homography; the pinheads are the letter **T**, the nearest glyph we have to a needle through the subject.

[![Four T-pins placed on the corners of a tilted plate, a dashed green guide tracing the quad, ready to rectify](pictures/combwright%2C%20four%20pins%20on%20a%20plate%20.png)](https://silberpunkt.github.io/combwright/)

*Four pins on the corners of a thing that should be square. Green is the law's straight, and a rectify is a straightening.*

## The five views

**Intertwine** makes the plate. **Floriate** is the flow-solver, where the plate is combed for its coherence and its knobs are rendered from an editable log — a slider is a line. **Flowerbox** keeps the snapshots. **Prophany** turns a plate into sound and shows it: a field of expanding phanons and a scrubbable spectrogram. **Djehuty**, named for the scribe of scribes, is where the plate is copied and explained. Behind the geometry stands **THOTH**, a maths engine after Paul Vigay's Thoth, which stays dark until one part of the program asks what he taught us and another answers in his own words.

## The page, as the frame sees it

```
+------------------------------------------------------------------------------+
| <> Combwright  a flow-solver.   File Edit View Help           Day Dusk Night |
+------------------------------------------------------------------------------+
| Intertwine | Floriate | Flowerbox | Prophany | Djehuty                       |
+-------------+----------------------------------------------+-----------------+
| Rail        | . The Plate ---------------------------.     | Inspector       |
|  Load one   | |                                      |     |  INTAKE         |
|  Load .zip  | |        the entwined plate,           |     |  PIN  grid unit |
|  Size       | |        or certainty as light         |     |  ENTWINE        |
|  Intertwine | |                                      |     |   confidence,   |
|  Auto-orient| |        pins sit here, as T's         |     |   tension       |
|  Pins       | |                                      |     |  SEAM           |
|  Rectify    | '--------------------------------------'     |                 |
|  To Floriate|                                              |                 |
+-------------+----------------------------------------------+-----------------+
| WORKING IMAGES   [corr] [x]  [corr] [x]  [corr] [x]  the snaps in hand       |
+------------------------------------------------------------------------------+
| Erlic -- the log is the artifact. A slider is a line.        < Untake  STEP  |
+------------------------------------------------------------------------------+
| Intertwine -- entwined 6 snaps. Confidence 70%, branch tension 0.30.         |
+------------------------------------------------------------------------------+
```

The frame is the house's **Glaser**: a frosted-glass workstation that would have been in place on DECWindows, and even IRIX — a titlebar, bars that fold, a Middle of three columns around the one thing that scrolls, and a Status at the foot that is never silent. The version is kept in Help ▸ About, and nowhere on the glass.

## The colour law

One law runs through every view. **Green** is the straight and the radial. **Blue** is the clockwise. **Red** is the counter. They are drawn over a true black, `#000000FF` — the only black is the one the page draws. A green action button turns blue when it has done its work, and back to green when the state it made goes stale.

## What it keeps and sends

It sends nothing. Your pictures stay on your machine. In the browser's own storage it keeps your settings and the last plate you were working, so that you are back where you left off next time; nothing of your images ever leaves the page.

## How it is made

One file, `combwright.html`, with everything in it — vanilla JavaScript, the HTML canvas, no framework and no build. A `.zip` of snaps is read in the browser itself, with no server: the central directory is walked and each deflated entry inflated through the platform's own decompression. The geometry is THOTH's. The alignment, the Radon reading, the fuse and the certainty render are all computed buffers, so the canvases never taint and the page can measure its own work.

## How far it has been tried

By its makers, with a Playwright harness — the Pup — that drives the page headless and reads the numbers off the plate: that four shifted copies align and fuse, that a zip of many is read, that the hero method brings a bundle scattered across rotation, mirror and scale to a mean correspondence near one, that the pins straighten a tilted quad to true. It has been tried on real formations and on the rough synthetic bundles a maker keeps for the purpose. It has not been tried on a phone, nor with a screen reader; both are still to come.

It orients a population of one subject. It will not, and does not pretend to, fuse genuinely different forms into one — asked to, it reports the disagreement honestly.

## THOTH, and thanks

The geometry is a homage to **Thoth**, by **Paul Vigay** (1964–2009), ported in the imaginary to this page; the hero method's eyes are the **Radon transform**. What Combwright stands on is written in [ATTRIBUTION.md](ATTRIBUTION.md), and the house's record of giving-back in [`__IOU`](__IOU).

> Describe systems of great evocation in scrupulously appropriate language.
>
> User1, a rule of the house

## Licence

MIT; see [LICENSE](LICENSE), kept also as [License .txt](License%20.txt), word for word.

*Made by User1 (silberpunkt) and Cerna.*

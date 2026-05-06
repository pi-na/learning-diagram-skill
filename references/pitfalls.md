# TikZ pitfalls observed in practice

Each entry: the error, the cause, the fix. Read this whenever a compile fails or before writing a construct you haven't used recently.

## `pic{angle=...}` with inline coordinates

**Symptom (log):**
```
! Package pgfkeys Error: I do not know the key '/tikz/pics/2.2)' and I am going
 to ignore it. Perhaps you misspelled it.
...
l.64    {angle=A--O--(0,2.2)}
```

**Cause:** the `angle` pic only accepts named coordinates as its three points. Parentheses are parsed as part of the key name and break.

**Fix:** declare a coordinate first, then reference it by name.
```latex
% bad
\pic[draw,->,"$\theta$"]{angle=A--O--(0,2.2)};

% good
\coordinate (Yref) at (0,2.2);
\pic[draw,->,"$\theta$"]{angle=A--O--Yref};
```

## `pic angle` sweeps counterclockwise — order matters

**Symptom:** the arc draws the *reflex* angle (e.g. 330° instead of 30°), wrapping around the wrong side of the diagram.

**Cause:** `pic{angle=A--O--B}` draws the arc going counterclockwise from the ray $OA$ to the ray $OB$. If the actual angle going CCW from $OA$ to $OB$ is 330°, that's what you'll get.

**Fix:** swap the first and third arguments.
```latex
% if Ptop is to the right of Yup and you want the small arc:
\pic[draw,->,"$\theta$"]{angle=Yup--O--Ptop};   % CCW from Yup to Ptop
% not:
\pic[draw,->,"$\theta$"]{angle=Ptop--O--Yup};   % would sweep the long way
```

If unsure, eyeball the result on the first compile and swap if it's drawing the wrong side.

## `above left=2pt of foo` without `positioning`

**Symptom (log):**
```
! Package PGF Math Error: Unknown operator `o' or `of' (in '2pt of MU').
```

**Cause:** the `<direction>=<distance> of <node>` syntax is provided by the `positioning` library, which isn't loaded by default.

**Fix:** either load the library, or (preferred for one-off offsets) use `calc`-style coordinate arithmetic, which the standard preamble already loads:
```latex
% bad (without positioning library)
\node[above left=2pt of MU] {$\vec{\mu}$};

% good (with calc library)
\node at ($(MU)+(-0.4,0.4)$) {$\vec{\mu}$};
```

The calc form also gives you finer control over offsets, which matters when avoiding overlaps.

## `\text{...}`, `\dfrac`, `\boxed` undefined

**Symptom (log):**
```
! Undefined control sequence.
l.110    ... $\vec{\mu}\perp\text{plano}\;\Rightarrow ...
% or
l.87  $H=\dfrac{v_0^2\sin^2\theta_0}{2g}$
```

**Cause:** `\text`, `\dfrac`, `\boxed`, and the `align*` environment all come from `amsmath`. Standalone TikZ documents don't load it by default.

**Fix:** add `\usepackage{amsmath}` to the preamble — that's why the standard preamble in this skill loads it. Once amsmath is available you can write `\dfrac{a}{b}` for nice display fractions in legends, `\text{plano}` to drop a plain word inside a math expression, and `\boxed{...}` to highlight the headline formula.

If you really don't want amsmath for some reason, use `\frac` (smaller fraction style) instead of `\dfrac`, and write words outside math mode (`$\vec{\mu}\perp$ plano $\Rightarrow \phi = 90^\circ-\theta$`) instead of `\text{plano}`.

## Style name collides with a reserved TikZ key

**Symptom (log):**
```
! Package pgfkeys Error: The key '/tikz/tension' requires a value. I am going
to ignore this key.
...
l.64 \draw[tension] (P) -- ...;
```

**Cause:** TikZ has built-in keys for path tension (used by `to[bend...]`), arrow tip configuration, opacity, etc. Defining `tension/.style={...}` and then writing `\draw[tension]` makes pgfkeys try to apply the *built-in* `tension` key, which expects a value. Same trap with `opacity`, `dashed`, `solid`, `loop`, `every node`, etc.

**Fix:** rename the style. Prefer Spanish-language style names when the figure is in Spanish (`cuerda`, `peso`, `fuerza`, `campo`, `rayo`) — they're unambiguous and read naturally inline. If you must use an English name, prefix it (`myTension`, `vecTension`).

```latex
% bad
cuerda/.style={->,very thick,blue!65!black},
% then later: \draw[tension] ...     <-- collides with built-in key

% good
cuerda/.style={->,very thick,blue!65!black},
% then: \draw[cuerda] ...
```

A quick sanity check: if a freshly-defined style errors with "key requires a value", the name is reserved.

## `$(A)*0.5+...$` — scalar multiplication on a coordinate

**Symptom (log):**
```
! Package tikz Error: + or - expected.
l.46  ...black,font=\small] at ($(Vx)*0.5+(0,0.18)$) {$v_{0x}$};
```

**Cause:** TikZ's `calc` library does **not** support multiplying a single coordinate by a scalar with `*`. The `*` is reserved for partway operations only when wrapped in the `(A)!t!(B)` form.

**Fix:** use partway notation. To get the midpoint of $\overline{AB}$ (or any fraction along it), write `($(A)!0.5!(B)$)`:

```latex
% bad
\node at ($(Vx)*0.5+(0,0.18)$) {$v_{0x}$};

% good — midpoint of P0--Vx, offset 0.18 above
\node at ($(P0)!0.5!(Vx)+(0,0.18)$) {$v_{0x}$};
```

If you need an arbitrary fraction (quarter, two-thirds, etc.), the same form works: `($(A)!0.25!(B)$)`. To scale a vector from origin by a factor, write the scaled coordinate explicitly: `({0.5*\dx},{0.5*\dy})` instead of `($(P)*0.5$)`.

## Decoration `markings` not loaded for current arrows on loops

**Symptom:** the `postaction={decorate}` line silently does nothing and no current direction arrow appears on the loop.

**Cause:** `decorations.markings` library not loaded.

**Fix:** include it in the standard preamble (it's in the template):
```latex
\usetikzlibrary{arrows.meta,decorations.markings,angles,quotes,calc}
```

## Bounding-box overflow with text labels at the edge

**Symptom:** the standalone PDF crops off part of an outer label or arrow.

**Cause:** TikZ's bounding box only counts paths and node positions — large labels can extend past it.

**Fix:** increase the document border, or add an invisible spacer:
```latex
\documentclass[tikz,border=12pt]{standalone}    % more border
% or, in tikzpicture:
\useasboundingbox (-8,-4) rectangle (8,5);
```

## Overlapping labels and arrows in a "complete" figure

**Symptom:** the user says "está ilegible" — labels sit on top of arrows, the legend covers the diagram, multiple vectors share the same label region.

**Cause:** the canvas is too small for the amount of content. Real fix is structural, not cosmetic.

**Fix in this order:**
1. Scale up the canvas: `x=1.4cm, y=1.4cm` (or `1.6`, `1.8` if needed).
2. Move the legend node to a corner well clear of any drawn element (`at (-5, -3)` for below-left, etc.).
3. Move ambient field arrows into side bands (`\foreach \x in {-7.5,-6.0,-4.5}` for left band, mirror for right).
4. Push vector labels off the arrows with `at ($(tip)+(±0.4,±0.4)$)`.
5. Only after the layout is loose, consider shrinking fonts.

## Rotated text at the wrong angle when geometry flips

**Symptom:** after flipping the orientation of an object, a label that had `rotate={90-\th}` now points the wrong way.

**Cause:** rotation values are tied to the original geometry. When you flip a segment direction, the perpendicular and parallel rotations also flip sign.

**Fix:** when flipping, recompute. If the segment's direction goes from "upper-left to lower-right" to "upper-right to lower-left", the parallel rotation goes from `90-\th` to `\th-90`. Always re-check rotated labels after any geometry change.

## `\textcircled` at small font sizes looking like garbage

**Symptom:** `\textcircled{4}` renders as a tiny illegible mark.

**Fix:** use `\textcircled{\scriptsize 4}` to keep the digit legible inside the circle, or just write `(4)` if circles aren't required.

## Fast diagnosis: when a build fails

```bash
cd /tmp && pdflatex -interaction=nonstopmode -halt-on-error file.tex \
  >/tmp/file_build.log 2>&1; tail -25 /tmp/file_build.log
```

The last 25 lines of the log almost always contain:
- the error message
- the line number (`l.NNN`)
- the offending tokens

Read those three things, fix that one place, recompile. Don't pattern-match on "I've seen this before, let me rewrite the section" — most TikZ errors are exactly local.

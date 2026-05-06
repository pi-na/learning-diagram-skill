# Layout patterns for legible TikZ figures

Concrete coordinates and node styles that produce a non-cramped figure on the first try. Adapt the numbers to your scale, but keep the structure.

## Canvas

```latex
\documentclass[tikz,border=12pt]{standalone}
\usetikzlibrary{arrows.meta,decorations.markings,angles,quotes,calc}
\begin{document}
\begin{tikzpicture}[
  x=1.4cm, y=1.4cm,                         % generous unit so coordinates spread out
  >={Stealth[length=4mm]},                  % nice arrowhead
  thick,
  vec/.style={->,very thick},               % primary vectors
  campo/.style={->,blue!70!black,thick},    % ambient field arrows
]
```

If labels still look tight after a first compile, scale `x=` and `y=` to `1.6cm` or `1.8cm` rather than shrinking fonts.

## Side bands for a uniform field

A vertical $\vec{B}$ field that doesn't run through the central diagram:

```latex
% Left band
\foreach \x in {-7.5,-6.0,-4.5}{
  \draw[campo] (\x,-3.2) -- (\x,4.0);
}
\node[blue!70!black,font=\large] at (-7.5,4.4) {$\vec{B}$};

% Right band (mirror)
\foreach \x in {4.5,6.0,7.5}{
  \draw[campo] (\x,-3.2) -- (\x,4.0);
}
\node[blue!70!black,font=\large] at (7.5,4.4) {$\vec{B}$};
```

For a horizontal field, use top and bottom bands instead, or a single full-width grid of arrows that explicitly skips the central rectangle.

## Axes through the origin

```latex
\draw[->,gray] (-2.2,0) -- (2.2,0) node[right,black,font=\large] {$x$};
\draw[->,gray] (0,-2.4) -- (0,3.0) node[above,black,font=\large] {$y$};
\draw[thick] (0,0) circle (0.10);          % marker for the origin / out-of-page axis
\fill (0,0) circle (0.05);
\node[below right,font=\small] at (0.15,-0.1) {$\hat{k}$ (sale)};
```

The dot+circle motif is also useful as a "vector out of the page" glyph anywhere in the figure.

## Vectors with offset labels

```latex
\coordinate (O)  at (0,0);
\coordinate (MU) at ({-3.2*cos(\th)},{ 3.2*sin(\th)});
\draw[vec,red!60!black] (O) -- (MU);
\node[red!60!black,font=\large] at ($(MU)+(-0.4,0.4)$) {$\vec{\mu}=I\vec{A}$};
```

Never put the label *on* the line. The diagonal offset of `(-0.4, 0.4)` (or its mirror) keeps the arrow unobstructed.

## Angle pic with a quoted label

```latex
\coordinate (Yup)   at (0,2.4);
\coordinate (Xleft) at (-2.0,0);

\pic[draw,->,"$\theta$",font=\large,
     angle radius=1.3cm,angle eccentricity=1.35,thick]
   {angle=Ptop--O--Yup};

\pic[draw,->,"$\phi=90^{\circ}-\theta$",font=\large,
     angle radius=2.2cm,angle eccentricity=1.22,blue!50!black,thick]
   {angle=Yup--O--MU};
```

Notes:

- `angle radius` controls how far from the vertex the arc sits. Use a larger radius for the outer of two nested angles so they don't overlap.
- `angle eccentricity` > 1 pushes the label outward from the vertex; values around 1.2–1.4 read well at most scales.
- The order `A--O--B` matters; see `pitfalls.md` for CCW orientation.

## Loop seen edge-on

When a current loop is shown as a single tilted segment (because the rotation axis is in/out of the page):

```latex
\def\th{30}                                 % tilt angle from vertical
\coordinate (O) at (0,0);
\coordinate (Ptop) at ({ 3.0*sin(\th)},{ 3.0*cos(\th)});  % top end (axis)
\coordinate (Pbot) at ({-3.0*sin(\th)},{-3.0*cos(\th)});  % bottom end
\draw[red!70!black,very thick] (Pbot) -- (Ptop);

% Top end: current INTO page
\draw[red!70!black,fill=white,thick] (Ptop) circle (0.20);
\draw[red!70!black,thick] ($(Ptop)+(-0.14,-0.14)$) -- ($(Ptop)+(0.14,0.14)$);
\draw[red!70!black,thick] ($(Ptop)+(-0.14,0.14)$) -- ($(Ptop)+(0.14,-0.14)$);

% Bottom end: current OUT OF page
\draw[red!70!black,fill=white,thick] (Pbot) circle (0.20);
\fill[red!70!black] (Pbot) circle (0.07);
```

Flip Ptop and Pbot positions (or swap the symbols) to flip tilt direction or current convention.

## Legend node (below-left)

```latex
\node[align=left,draw,rounded corners,fill=yellow!10,inner sep=10pt,font=\small]
  at (-5.3,-2.6)
  {$\theta$: \'angulo entre el plano y la \textbf{vertical}\\[2pt]
   $\phi$: \'angulo entre $\vec{\mu}$ y $\vec{B}$\\[2pt]
   $\vec{\mu}\perp$ plano $\Rightarrow\;\phi=90^{\circ}-\theta$\\[4pt]
   $|\vec{\tau}_B|=\mu B\sin\phi=\mu B\cos\theta$};
```

- `align=left` for multi-line legends (default `align=center` looks awkward for definitions).
- `fill=yellow!10` is a very light yellow that signals "meta information" without competing with the main figure.
- `inner sep=10pt` adds breathing room between the text and the box border.
- Spanish accents: prefer `\'a`, `\'e` over raw UTF-8 unless you switched to `lualatex`/`xelatex`.

## Auxiliary indicator (below-right)

A torque-rotation glyph plus an into-page symbol with a sign label:

```latex
\begin{scope}[shift={(5.5,-2.6)}]
  \draw[->,thick,purple] (0,0) arc[start angle=60,end angle=-260,radius=0.7];
  \draw[purple,thick] (1.6,0) circle (0.25);
  \draw[purple,thick] (1.42,-0.18) -- (1.78,0.18);
  \draw[purple,thick] (1.42,0.18) -- (1.78,-0.18);
  \node[purple,font=\small,align=center] at (0,-1.2)
       {$\vec{\tau}_B=\vec{\mu}\times\vec{B}$\\(giro horario)};
  \node[purple,font=\small] at (1.6,-1.0) {$-\hat{k}$};
\end{scope}
```

Wrapping the cluster in a `scope` with `shift={(...)}` makes it easy to reposition the entire group later.

## Rotated label parallel to a tilted segment

```latex
% Segment goes from upper-right to lower-left (tilt to the right):
\node[red!60!black,rotate={\th-90},font=\small]
  at ({-2.0*sin(\th)+0.7*cos(\th)},{-2.0*cos(\th)-0.7*sin(\th)})
  {plano de la espira};
```

The `+0.7*cos(\th), -0.7*sin(\th)` term offsets perpendicular to the segment so the label sits beside it, not on it. When you flip the segment direction, **swap the rotation sign** (`90-\th` ↔ `\th-90`) and **flip the offset signs** to land on the same visual side.

## Hatched ground (plano inclinado, suelo)

A row of short oblique strokes underneath a horizontal or inclined surface — the standard "fixed support" / "ground" indicator:

```latex
% Horizontal ground from x=-0.3 to x=9.5, strokes pointing down-left
\foreach \x in {-0.3,0.3,...,9.5}{
  \draw[gray] (\x,0) -- ({\x-0.2},-0.3);
}
```

For an inclined surface at angle `\alpha`, parameterize along the surface:

```latex
\foreach \s in {0.0,0.4,...,5.0}{
  \draw[gray] ({\s*cos(\alpha)},{\s*sin(\alpha)})
           -- ({\s*cos(\alpha)-0.25*sin(\alpha)-0.20*cos(\alpha)},
                {\s*sin(\alpha)+0.25*cos(\alpha)-0.20*sin(\alpha)});
}
```

Density: a stroke every 0.3–0.5 units reads as "ground" without becoming visual noise. Strokes shorter than ~0.25 units start to look like dust at typical scales.

## Measurement double-arrows (H, R, distance dimensions)

For labeled lengths like maximum height $H$ or range $R$:

```latex
% Vertical H on the left side of the diagram
\draw[<->,thick,gray] (-0.55,0) -- (-0.55,3);
\node[gray,font=\large] at (-0.95,1.5) {$H$};
\draw[dashed,gray] (-0.55,3) -- (Ph);                    % connect to apex

% Horizontal R below the diagram
\draw[<->,thick,gray] (0,-1.6) -- (8,-1.6);
\node[gray,font=\large] at (4,-1.95) {$R$};
\draw[dashed,gray] (8,0)  -- (8,-1.6);                   % drop lines from endpoints
\draw[dashed,gray] (0,-0.4) -- (0,-1.6);
```

Conventions:

- The double-headed arrow itself sits **outside** the figure (left margin or below the ground).
- Dashed lines connect the figure's actual endpoints to the measurement line so the reader sees what's being measured.
- Label sits at the midpoint of the arrow, slightly offset (perpendicular by ~0.3 units) so it doesn't overlap the line.

## Tinted media bands (optics, fluid layers)

Two refractive media stacked with different tints, plus a sharp interface and a dashed normal:

```latex
\fill[blue!8]  (-5,0)  rectangle (5, 4);          % upper medium (lighter)
\fill[blue!22] (-5,-4) rectangle (5, 0);          % lower medium (darker = "denser")
\draw[thick] (-5,0) -- (5,0);                     % interface
\draw[thick,dashed] (0,-3.5) -- (0,3.5);          % normal at the point of incidence

% Medium labels on the right, well clear of the rays
\node[font=\Large] at (4.3, 3.5) {$n_1$};
\node[font=\Large] at (4.3,-3.5) {$n_2$};
\node[font=\small,gray] at (4.3, 2.95) {(menos denso)};
\node[font=\small,gray] at (4.3,-2.95) {(m\'as denso)};
```

The fill levels (`!8` vs `!22`) give just enough contrast to distinguish the media without darkening the rays drawn on top.

## Midpoint label on a segment

Putting a label at the midpoint of segment $\overline{AB}$, shifted perpendicular by a small offset, requires the **partway** calc syntax — TikZ does not accept `($(A)*0.5+...$)`:

```latex
% Good: partway notation $(A)!t!(B)$ with t in [0,1] gives the point t of the way from A to B
\node[font=\small] at ($(A)!0.5!(B)+(0,0.22)$) {$v_{0x}$};

% Bad: TikZ rejects scalar multiplication on a single coordinate
\node[font=\small] at ($(A)*0.5+(0,0.22)$) {...};   % ! Package tikz Error: + or - expected.
```

The same idiom places quartile or third-of-the-way markers: `$(A)!0.25!(B)$`, `$(A)!0.66!(B)$`. Combine with a perpendicular offset to keep the label off the segment.

## Spacing rules of thumb

| Element                     | Recommended distance from neighbors |
|-----------------------------|-------------------------------------|
| Vector tip → its label      | ≥ 0.4 unit, diagonally               |
| Inner angle arc → outer     | ≥ 0.6 unit difference in radius      |
| Legend node → nearest vector| ≥ 1.5 units                          |
| Side-band field arrow → diagram center | ≥ 4 units                  |
| Origin marker → axis tick   | ≥ 0.3 unit                           |

When two of these would collide, fix by **moving the smaller element**, not by overlapping. If everything is "small" relative to the canvas, the canvas is too small — scale up.

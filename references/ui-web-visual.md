# UI & Web Visual · Give the Eye an Order

Pick the hardest screen with real content first. Inspect at thumbnail size, 1:1 desktop, and narrow mobile.

## Where the Eye Goes First

| Plain Language | Technical Term | Checkable Practice | Anti-Pattern |
|---|---|---|---|
| No clear focus | Visual hierarchy | Hide decoration; you can still point to headline, proof, and next step | Using accent color on every block |
| Feels cramped | Whitespace ratio | Compare outer vs. inner spacing in the same viewport; outer must be larger | Chasing a fixed whitespace percentage |
| Text jumps around | Type scale | List headline, body, and caption styles and verify against rendered output | Tweaking font sizes per paragraph |
| Edges don't line up | Grid rhythm | Overlay column guides to verify headline, image, and body alignment | Inventing new margins per section |
| Looks cheap | Material cues | Keep light source and shadow direction consistent at the same elevation | Multiple competing highlights |
| Wall of text | Line length | Read full paragraphs at target width; check orphans and truncation | Testing only with short placeholder text |

## Color & Readability

| Plain Language | Technical Term | Checkable Practice | Anti-Pattern |
|---|---|---|---|
| Gray text is hard to read | WCAG contrast | Verify >= 4.5:1 for normal text and >= 3:1 for large text per [WCAG 2.2 AA](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html), noting applicable exceptions | Guessing by eye |
| Text over image is unreadable | Scrim | Measure text contrast over both brightest and darkest image crops | Checking only over solid backgrounds |
| Relies only on red/green | Redundant coding | Status remains distinguishable in grayscale via text or shape | Changing hue alone |
| Lost keyboard focus | Focus indicator | Tab through every control; current focus is always visible | Removing outlines with no replacement |
| Harsh dark mode | Semantic color | Re-check alerts and body text across both light and dark themes | Blindly inverting the whole page |
| Off-brand colors | Design tokens | Same semantic role references one token; check hover and disabled states | Scattered near-identical hex values |

## Reference Image Style Extraction

| Plain Language | Technical Term | Checkable Practice | Anti-Pattern |
|---|---|---|---|
| Make it look like this | Style audit | Record composition, font weight, color temperature, density, and image treatment | Summarizing it only as "premium" |
| Love the vibe | Palette | Sample background, body, and accent roles, then verify contrast | Averaging colors across the whole image |
| Love the photography | Art direction | Describe framing, subject placement, and lighting; test with licensed assets | Copying logos or people verbatim |
| Love the rhythm | Spacing scale | Measure repeating gaps and port them onto real content | Copying screenshot pixels literally |
| Must feel right on mobile | Responsive crop | Subject and text remain intact in both portrait and landscape | Scaling down the desktop layout proportionally |
| Hand off to next step | Style brief | List Keep / Drop / Variable columns with an above-the-fold reference pair | Dropping one image and letting people guess |

## Anti-Slop Checklist

| Plain Language | Technical Term | Checkable Practice | Anti-Pattern |
|---|---|---|---|
| Looks like a generic template | Content hierarchy | Priority stays clear even after removing card borders | Wrapping every paragraph in a card |
| Pills everywhere | Affordance | Clickable controls and static tags look clearly distinct | Styling every word like a button |
| Over-decorated | Visual noise | Remove non-informational glows and gradients one by one | Using glow effects to fake "tech feel" |
| Looks like fake data | Provenance | Trace every metric and client logo to an authorized source | Inventing testimonials as placeholders |
| Random icons | Icon family | Check stroke weight, bounding box, and semantic consistency | Mixing different symbols for the same action |
| Everything screams for attention | Focal point | Thumbnail view reveals one clear primary landing point | Multiple equal-weight primary buttons on one screen |

## Pre-Delivery Stress Cases

| Plain Language | Technical Term | Checkable Practice | Anti-Pattern |
|---|---|---|---|
| Super long names | Overflow strategy | Insert the longest real name; full text remains accessible | Truncating permanently |
| Breaks when zoomed | Reflow | Primary actions remain reachable at enlarged text sizes | Locking fixed container heights |
| Image fails to load | Fallback content | Task remains understandable with images blocked | Embedding the only instructions inside an image |
| Empty data | Empty state | Verify next step when results are zero | Leaving a blank void |
| Font fails to load | Font fallback | Disable primary webfont and inspect line wrapping | Checking only on the designer's machine |

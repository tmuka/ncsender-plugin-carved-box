# Changelog

## Unreleased

- Pivot Pin (Magnets card): a dowel pin in place of one magnet, so the lid twists open clockwise or counterclockwise, flat on the base, and the other magnets hold it shut. Its Dowel Diameter, Play in Lid, depths, and which hole it takes (the one nearest the back, or tap one in the top view). There's no lip: Lip Height is set to 0.
- New preset: a twist-open box, round 3", with a pivot pin and 2 magnets.

## 0.12.0: Solid-lid preset

- New preset: a solid-lid box, round 3", on a 2" base board and a 1/2" lid board (Lip Thickness 0, magnets, chamfered edges; Auto Sizes off). Cut Base Only, then Lid Only.
- Auto Sizes makes a finger notch wider than the bit, and the wall wider if it must be: the presets with notches work with a 1/2" bit.
- A preset with rounded edges picks a roundover bit from the Tool Library when your edge bit is a V-bit.

## 0.11.0: Lid Stock

- Lid Stock in place of Lid Height: how thick the lid's board is; a lip or a solid lid's plug standing up from the lid comes out of it. Cut Base Only, then Lid Only, for a lid on a thicker or thinner board (it replaces the Lid Board field); cut both from one board, the lid's area is faced down to it. Older saved settings convert: a Lid Height becomes the Lid Stock with the lip added; a lid cut on its own keeps the board it was cut from (its Lid Board, or the stock), and is as high as that board.

## 0.10.0: Roughing Bit, no lip

- **Roughing Bit:** with a tool changer, a bigger end mill or bowl bit from the Tool Library can clear the insides, the lip's opening and its shoulder first, leaving 0.3 mm (or the Finish Allowance) and the corners it can't reach. The program then changes to the box's bit, which cuts only round the walls, the floors, the laps, the lip and the outline. A 250 x 180 mm box 32 mm deep with a 1/8" box bit went from about 24 hours to about 6 with a 1/2" roughing bit. Its depth a pass stays within its flute length (6.35 mm when the Tool Library doesn't give one); a bowl bit's stepover is kept to what leaves the floor level for the box's bit.
- **Solid lid, Lip Thickness 0:** the lid's plug is the size of the base's inside, the Clearance smaller all round. The base's walls go straight down with no widened opening, and the Lead-In chamfers the base's inside edge. It used to say "Lip Thickness must be more than 0". A carved lid's lip still needs a thickness.
- **Lip Height 0, no lip:** the halves meet flat and the lid is set on, magnets holding it if you add them. Each half is just its inside (and the lid's outline); there's no widened opening or shoulder, and the box is the two halves' heights closed. The Inside Rim chamfers both halves' inside edges, and Lead-In, Lip Thickness and Clearance aren't used. Test Fit is off, and a Sloped Lip or an Inset Floor still needs a lip. It used to stop with "Lip Height must be more than 0" and an empty side view.
- **Your saved settings' name, next time:** after you load or save your settings by name, the dialog opens with that name in the name field and says whether the settings are still as saved or changed since (Save to keep the changes under that name). A preset, or deleting those settings, clears it.
- **Inside Rim down at the step:** a V-bit wider than the step the lip sits on now chamfers the step's inner edge too, instead of leaving it with a note. Its axis goes further out over the inside (its tip deeper, the chamfer the same), so the cone's wide part stays clear of the opening's wall above. A 3" box with a 3 mm lip and a 1/4" 60° V-bit now gets it. The note still shows when even that can't keep it clear.

## 0.9.0: Save to File Manager

- **Save to File Manager:** a switch beside Generate (as QuickCut's) also saves each program you generate, the box, Test Fit, Edges Only or Corners Only, in ncSender's File Manager › Carved Box, under its generated name; a name already there gets " (2)", " (3)" and so on, so nothing saved earlier is overwritten. Off until you turn it on; it stays as you left it.

## 0.8.0: Smooth floors, quicker moves

- **No ridge round the floor:** with a Finish Allowance, the roughing now stops that much over each pocket's floor (and a lip's shoulder), the finishing lap 0.1 mm over it, and then one light pass cuts the whole floor out to the wall. The floor is cut at the same light load everywhere, so an upcut bit pulled down in the heavy roughing no longer leaves a ridge along the wall's foot. A little longer to cut.
- **Fewer trips to the top:** between cuts the bit now moves 5 mm over the stock instead of going up to ncSender's Safe Z (in machine coordinates, often near the top of Z) each time. Safe Z is still used to start, around each tool change and at the end. On the Pi's setup that's about 80 mm less up and 80 mm less down per move between cuts.
- **Libraries:** ncsender-unit-input 0.1.9 and the ncsender-feeds library (0.2.0) for the starting feeds, instead of a copy of QuickCut's; a starting feed is never filled in under the Feed Rate's 25 mm/min. The - / + buttons are named after their fields' labels for screen readers, a touch scroll that starts on one no longer steps the value, and **-** on an empty field that fills itself in (Height, Lid Height, Lid Board and the others that show a value in gray) leaves it empty instead of writing 0. Starting feeds change only for bits of 1.5 mm and under: a 1/32" or 1 mm bit in hardwood or aluminum turns faster with a lighter feed so its chip stays the material's (aluminum, 1 mm single-flute: 24000 RPM, 108 mm/min, was 18000 and 150).

## 0.7.0: Ring slots and stud holes

- **Ring Slots and Stud Holes:** each compartment can have a **Fill**: **Open**, **Ring Slots**, **Stud Holes**, or **Slots & Holes** (rows of each, alternating). A filled compartment is carved only down to its bed (**Bed Depth** below the dividers' top), with the slots or holes cut into the bed. Pick the compartment in the list or tap it in the top view. **Slot Width**, **Slot Spacing**, **Slot Depth**, **Hole Diameter**, **Hole Spacing**, **Hole Depth**, and a **Detail Bit** (a smaller bit, after a tool change). With one Row and one Column, the whole inside takes the Fill. The note says how big a ring stands in a slot with the lid on. With **Floor Corners** on, a bed's floor corners are rounded too when the Bed Depth is at least the cove's radius + 0.5 mm.
- **Side view:** each compartment the section crosses shows its rounded floor corners, and a filled one its bed.
- **Preset:** a ring and earring box, 6" × 4", with ring slots, stud holes, and both.

## 0.6.2: - / + buttons

- **- / + buttons** on the number fields, for the touch screen (ncsender-unit-input 0.1.6): a press steps to the next whole step, holding repeats, and the Up / Down keys step too. Stepping a size Auto Sizes fills in turns Auto Sizes off, as typing it does.

## 0.6.1: New icon

- New icon: a maple box with its lid lifted.

## 0.6.0: Lid Tray

- **Lid Tray:** a dish carved in the lid's top, so the closed box works as a tray. It's carved first with the board turned over: **Cut: Tray (Turned Over)** bores two pin holes on the line between the halves and carves the dish; then turn the board over end for end onto two dowel pins and cut **Both, Side by Side** without zeroing X and Y again. **Tray Depth**, **Tray Rim**, **Pin Diameter**, **Tray Edges** (the lid's top edge and the dish's, with the Edge Bit) and a **Rounded Floor** (with the Corner Bit). Auto Sizes makes the Lid Top 3 mm more than the dish.
- **Presets** pair the options that suit each box: a jewelry box with 6 compartments and rounded floors, a trinket box in 3 wedges, a valet box with a lid tray, a tea box with 3 compartments and a sloped lip, an oval with a solid lid, a business card box with a drop-in lid, and the ring, keepsake, hexagon, heart, big box and nested set with more of their options together.

## 0.5.3: Guided Setup buttons

- **Guided Setup:** the Shape buttons are as tall as the ones in the main dialog (they were squashed to the height of their text).

## 0.5.2: Uneven compartments

- **Compartments: uneven sizes.** A grid's **Row Sizes** and **Column Sizes** set each row's and column's share instead of equal: `1 2 1` makes the middle column twice as wide as the two beside it, `2 1` makes the front row twice as deep as the back. One number for each; empty is equal. The note under the card lists each column's width and row's depth.
- **Uneven wedges:** **Section Sizes** does the same for Wedges, each section's share of the way round, counterclockwise from the first divider: `1 2 1` makes a half and two quarters, and `3 1` in two sections makes one three quarters of the box. The note gives each section's angle.
- Typing sizes sets the count: `1 2 1` in Section Sizes makes 3 Sections (Row Sizes sets Rows, Column Sizes sets Columns), so the preview follows what you type.
- **Help:** a Compartments section, with the uneven sizes, and a tip on the pause before the views update on a slower computer. Guided Setup's six questions (not five).

## 0.5.1: Faster on the Pi

- **Faster on the Pi:** Auto Sizes and the preview with compartments, a heart or a drawing take a fraction of the time (a drawing with compartments: 35 s to under 2 s on a Pi 5; 8 wedges in a rectangle: about 0.5 s instead of 8). Typing pauses before the preview updates when the last update was slow, so the keys don't lag. The programs are the same.

## 0.5.0: Compartments

- **Compartments** (a card after Finger Notch): dividers carved into the base, left standing in the same wood, so there's nothing to glue. A **Grid** of Rows and Columns, or **Wedges** out from the middle (Sections, an Angle, and a round Middle compartment if you like), in any shape of box. **Divider Thickness**, and **Divider Height** from the floor (empty: full, under the lid's lip and below an Inside Rim). The top and side views show the dividers; the note under the card gives the count, a grid's compartment size and the dividers' height. In wood, a note when the Divider Thickness is under 2.5 mm. With rounded floor Corners, each compartment's floor is rounded. Not with a Glued-On Floor.
- **Edges' Inside Rim** also chamfers (or rounds over) each compartment's top edge, along the dividers; it stops short where the edge bit's cone would reach the box's wall above them.
- **Guided Setup** asks what goes inside: one open space, two compartments, a grid, or wedges.
- **Starting feeds** as QuickCut 0.2.5's: a bit whose chip would need more than the 4000 mm/min starting feed turns slower instead (down to 12000 RPM or the spindle's minimum), so each tooth still takes a full chip; the note under Tool & Feeds says so. A 1/4" 2-flute bit is unchanged; a 1/2" one in softwood starts at 13100 RPM.
- Fixed: under the opening widened for the lip, the inside's pocket started at the top of the board, so its first pass or two cut only air (the opening had cleared it). It now starts at the opening's floor: a few minutes less, and no passes in the air.

## 0.4.0: Guided Setup, inset and drop-in panels, Measure Inside

- **Clearer names:** the Glued-On Bottom is the **Glued-On Floor** (Floor Board, Floor Only; **Floor and Lid** with a drop-in lid), its kinds **Stepped, under the ring** and **Inset, from below**; the lids **Carved**, **Solid** and **Drop-In**. With a glued-on floor the base is called the **ring** (Ring Only, Lip Stands Up On: Ring). Saved settings load as before.
- Fixed: with a heart, oval or drawing, a glued-on floor's plug, an inset floor's panel and a drop-in lid were half the bit smaller all round than the opening (3 mm of play with a 1/4" bit), to clear the corners the bit rounds. They now follow the opening as the bit cuts it, the Clearance smaller, with only those corners rounded to match.
- **Drop-in lid** (Lid: **Drop-In**), the inset floor's mirror at the top: with a Stepped Glued-On Floor, a rabbet round the ring's top as deep as the Floor Board, and the lid a flat panel from that board, cut beside the bottom with Floor Only. It sits flush and lifts out by a finger notch, a scoop at the rabbet's edge. The ring is cut from its top only, so the top and bottom are opposites: picking Drop-In turns on a plug bottom (1/4" board), and picking an Inset floor turns a drop-in lid into a Solid lid. Guided Setup offers it as "A panel set in the top".
- **Guided Setup** (in the Start card): five questions (the kind of box, its shape, size and board, how it looks from outside, how the lid sits, finishing touches) set the box up with Auto Sizes on, so it fits together; the preview shows each answer. The last screen is the job: the board, each program in order with its zero, bits and minutes (one program with a tool changer or manual tool change set up in ncSender, else Edges Only, Corners Only and Floor Only after it), then the assembly. Apply keeps the job in the Start card until you change something; Cancel puts your settings back.
- **Thin in wood:** in wood, a note when the Lip Thickness, or the wall outside the lip, is under 2.5 mm: it cuts, but splits along the grain. Auto Sizes makes the wall at least 6 mm (1/4") in wood, so a small box's lip and rim are each about 3 mm.
- Fixed: an oval was refused ("Diameter must be more than 0") when the Diameter field was empty.
- **Inset floor**, a second kind of Glued-On Floor: the ring's inside is the lid's opening, cut through, with a rabbet round it on the face that's up. Turned over, a flat panel from the Floor Board is glued into the rabbet from below, out of sight: no joint shows from the outside. **Rabbet Width** and **Recess** (the panel a little up inside, so the box doesn't rock). The lip goes on the lid; no magnets, notches or sloped lip in the ring.
- **Lip Thickness follows the wall**, with Auto Sizes off too: half of it, or what magnets, an inset floor or a sloped lip need, until you type your own. A chain link by the field shows it; click it to link or unlink.
- Fixed: typing a fraction in **Height** or **Lid Height** (3/16", for example) was overwritten by the board's height at the "/".
- **Solid lid:** the lid left solid, its lip a plug under a flat top, quicker and from a thinner board. With an inset floor, both are flat panels.
- **Measure: Outside or Inside.** Inside, a round, rectangular or polygon box's sizes are what it holds, and the Height its inside; the outside follows from the wall, floor and top. Switching shows the same box the other way; the program's header gives the inside size too.
- **Height** in place of Base Height: the box closed. The **Lid Height** is its share, from the top to the seam where the halves meet; the base is the rest. The lip stands above the seam, from the same board. Settings saved before this come back as the same box, measured the new way.
- An empty Height or Lid Height shows how high the boards allow; one typed as that follows the stock when it changes, as an empty one does.
- When the lip's opening would reach the inside of its half, or come within 1 mm of it (the lid's top, or the base's floor), the Lip Height is made as deep as that inside, with a note: the opening and the inside are one flat pocket, with no step.
- Fixed: a small V-bit's Outside Seam beside a tall lip was refused ("would cut into the lip") though its axis is out in the air and clears it; the Inside Rim was refused for the step's edge even when that edge is left out.
- On an inch machine, problems and notes give their sizes in inches.
- A preset also resets the Slope Height and the Glued-On Floor's sizes.

## 0.3.5: Safer chamfers higher up the V-bit, a looser fit in wood

- Fixed: on a half with a lower Lid or Base Height, the Lead-In's V-bit could reach past the cleared area, into the waste or the other half's wall.
- Fixed: the Outside Seam on the half with the lip could plunge the V-bit's tip into solid waste beside the outline.
- Fixed: chamfers inside an oval with tight ends, or inside a glued-on bottom's ring, could cut into wood the box bit left; there they're cut as before, and a ring's inside edge the bit can't reach without touching its loose middle is left, with a note.
- The **Clearance** starts at 0.015" (0.4 mm) in wood, as worked best in pine tests; plastics and aluminum stay tighter.
- With the Outside Seam on by default (0.02"), the stock needed can be a little bigger when the lip half's seam is down at the shoulder.
- Presets keep the edge sizes Auto Sizes picks.

## 0.3.4: A glued-on bottom for big boxes, Base Height, cleaner chamfers

- **Glued-On Bottom**, quicker for big boxes: the base is a ring, its inside cut out through (the middle held by tabs) instead of pocketed, glued onto a bottom whose edge is stepped down round a plug that fits inside the ring and lines it up for the glue. The bottom comes from the stock, or from its own thinner board with the new **Cut: Bottom Only**. **Oversize** leaves the bottom a little bigger, to trim flush after the glue-up. About a third less time on a 250 × 180 × 38 mm box.
- **Chamfers cut higher up the V-bit's cone** where there's room beside the edge: the same chamfer, cut by a faster part of the bit, with less fuzz in pine (not on hearts and drawings).
- **Edges** start with the Outside Seam and Inside Rim at 0.02" (0.5 mm), just taking the fuzz off the rims; Edge Feed and RPM moved up under the bit. Where the step's inner edge can't be cut without the bit reaching the opening's wall, it's left with a note, and the lip's inner edge is still cut.
- **Base Height**, as Lid Height: a lower base is faced down first, its outline still cut through the stock.
- **Presets** for each main option: lip on the lid, chamfered and rounded edges, two notches, a sloped lip, rounded floor corners and a glued-on bottom.
- Fixed: the bit could cut straight across a drawing's ring between its loops (the joins now go to each loop's nearest point).

## 0.3.3: A sloped lip, two finger notches, bigger previews

- The outside size along X is now called **Width (X)** and along Y **Length (Y)**, as most people think of a width. Only the names changed: saved sizes stay as they were.
- **Finger Notches:** 1 to 4 evenly round, from a Start Angle (0 at the front). Two to start, opposite each other, so a tight lid lifts straight up instead of tipping. Boxes saved before keep their one notch. A notch turned toward the lid is checked against the Gap, and Auto Sizes picks a magnet count that misses the notches.
- More labels on the previews, each a tap away from its setting: Outside Seam, Lead-In, Slope Height, Inside Rim and Cove Radius in the side view (when they're on), Magnets and Notch in the top view.
- Easier to see in dark mode: buttons (Save, Delete, Open SVG or DXF, Edges Only…) and choices (Shape, Lip Stands Up On…) are filled with the darker background and outlined, as QuickCut's, instead of gray on gray.
- **Enlarge the previews:** a click on a blank spot of the top or side view (or ⤢ by its title) shows it over the whole window, to zoom in with the mouse wheel, a pinch or −, + and Fit, and drag around. Words stay readable. Esc, × or another click goes back.
- **Slope Height** for the Sloped Lip: only the lip's top that far is sloped, and the lip is straight below it, so the lid centers itself and still grips at the Clearance. The opening narrows to match at its floor in small steps of the box's bit. Empty slopes the whole lip, as before.
- Help: How the lid fits now lists the ways a lid can go on and what holds it: a straight lip, the Lead-In, a whole sloped lip (no grip: add magnets), a sloped top, and magnets.
- With Auto Sizes off, switching on an option that doesn't fit your sizes (Sloped Lip, Edges, Magnets, Finger Notch, Floor Corners) now changes just the sizes it needs, never the box's size, wall, stock or bit, and the note says what changed. A sloped lip gets thicker as far as the wall leaves room, then lower; edges and the notch get smaller; magnets fewer, or the lip thinner beside them; a rectangle's corners rounder.
- The side view no longer draws a sloped lip whose slant is wider than the lip as a shape that crosses itself: it comes to a point, as the V-bit would leave it. The sloped-lip problem now gives the slant and the Lip Thickness it needs.
- **Sloped Lip** (Edges, with a V-bit): the lip's outer side and the opening's wall cut at the V-bit's angle, so the lid centers itself as it closes, with the Clearance kept all the way down. It takes the Lead-In's place. Auto Sizes makes the lip thick enough and low enough for the V-bit, and Test Fit cuts the slopes too.
- The Finishing Pass card is gone: the finishing pass is always on, set by the Material as before. Settings saved with it off now get it too.

## 0.3.2: Your own shapes, cleaner steps, a tighter lip

- **Lip and opening:** the other half's opening is now cut just the Lip Height deep (it was Lip Height + Clearance), and the lip stands up the Clearance less, so the clearance no longer eats into the lid or base and the halves still close tight on the shoulder. A box closes the Clearance lower than before.
- **Drawing**: a new shape from your own SVG or DXF file (in a DXF, closed polylines with arcs, circles, ellipses and splines, or lines and arcs meeting end to end). Its biggest closed shape is the box's outline, stretched to the Length and Width (starting at the file's size when it gives one), with Keep its proportions. The Corner Radius rounds its outside corners for the lip; the lid is cut as its mirror image so it lands on the base. Outlines that cross themselves, or that the rounding cuts apart, are refused. The drawing is saved with your settings, and Test Fit and nested sets work with it (each nested box is the outline moved in, so it fits past inside corners).
- A box typed far too big no longer stalls the page while its outline is worked out.
- With the Finishing Pass, magnet holes in the half with the lip start on the shoulder as it was roughed, not 0.25 mm or so into wood that's skimmed later.
- Drawings: a drawing's Corner Radius no longer makes it smaller than its Length and Width, and its lid stays on the stock however lopsided it is; the finger notch sits on the outline even where the front is hollow; DXF arcs and polylines written from underneath (as some CAD programs do) are read the right way round; SVGs made of loose lines are joined; thousands of DXF lines are joined quickly.
- Floor Corners: the side view no longer draws a cove bulging the wrong way in the half without the lip when its inside is too shallow for it; the note says how much wall there is above the step and what to change.
- Finishing Pass: the steps' floors (the widened opening's, the shoulder round the lip) are roughed a little short too, then skimmed in one light pass; and all of a half's finishing comes after all its roughing (the floors, then the walls' laps), so later roughing no longer tears up a finished edge and a lap cuts off fibers the floor skim lifts over an edge. Less fuzz where the step meets the inside.

## 0.3.1: Oval and heart lids fit
- Oval and heart boxes with the Finishing Pass on (the default): the finishing lap round each pocket's wall was left out, so the opening for the lip came out about 0.3 mm smaller each side than planned, and the lid wouldn't go on. Each pocket now gets its lap, as round, rectangular and polygon boxes always did.

## 0.3.0: Nested sets, grain matching, presets, Magnet Bit
- Nested Set: 2 to 5 boxes, each fitting inside the one before, all in one program on one board, or one at a time from boards as thick as each needs.
- Cut the base or the lid on its own board (Layout → Cut), the lid's from a thinner Lid Board if you like.
- Grain Match: the base and the lid from the two leaves of a resawn board, the lid cut where it lands on the base, so the grain runs on across the seam.
- Start: presets to begin from (ring, trinket, keepsake with magnets, hexagon, oval, heart, nested set), and your own settings saved under a name. Picking one loads it right away; Delete asks for a second tap.
- Magnet Bit: with a tool changer, the magnet holes can be cut with a smaller end mill from the Tool Library, after a tool change once the outlines are cut, with starting feeds for its size.
- Magnet holes start at 5 mm across (were 1/4"), for common 5 mm magnets.
- Auto Sizes with magnets: the lip down to 1/4" thick rather than the wall twice what the magnets need (a 6" x 4" box with 7 mm magnets: a 5/8" wall, was 0.72"). It no longer thickens the wall for what a wall can't fix (a hole narrower than the bit, too deep, a drill).
- Finishing Pass: its allowance and direction come from the Material (conventional in wood, climb in plastics and aluminum); the card is just the switch.
- Easier to follow: three columns on a wide screen, two on a tall one, the cards ordered from most used to least; Fit right after Box; clearer names (Wall Thickness, Base Floor, Lid Top, Lip Thickness, Clearance Each Side, Gap Between, Edge Margin, Inside Rim...); shape icons.
- Labels on the previews: tap one to go to its field. A problem under the settings goes to its field when tapped. A tap in a field picks its text, to type over.
- Each shape gets a usable size (round inches on an inch machine) when its saved one is too small or doesn't make the shape (a heart could show 0.003").
- A base lower than the stock is faced down first, as a lower lid is.

## 0.2.1: Help, Stock button, taller lips
- Help (top right): getting started, how the lid fits, Test Fit and Auto Sizes, with your box's and its test fit's previews. The README has the same, with screenshots.
- Stock Thickness: a Stock button puts in Spoilboard Toolbox's stock thickness, when Spoilboard Toolbox is installed and on. Hidden otherwise.
- Auto Sizes sets the Lid Height to the stock's thickness, so none of the lid's stock is faced away. Typed lower, it stays; otherwise it follows the Stock Thickness.
- Auto Sizes: the Lip Width is half the Wall, and in wood (MDF, softwood, hardwood) the Lip Height is at least 1/4" when the box is deep enough. For edges it thickens the wall before lowering the lip. Before, edges could bring a lip down to about 3/32".
- Edges: no Outside Seam by default (Auto Sizes too), and a bigger Lead-In (1.5 mm, 1/16") so the lid finds its way on more easily.

## 0.2.0: Polygon, oval and heart boxes
- Polygon: 3 to 12 sides across the flats, rounded corners, a flat side to the front so the lid lines up turned over (odd sides too).
- Oval: an ellipse, its length along X and width along Y.
- Heart: across its lobes, from its point to the top, its point rounded (enough for the lip to fit); the point to the front. Its pocket comes apart into the lobes deep down, and each piece is cleared on its own.
- An oval's and a heart's walls and pockets are worked out from their outlines, to within 0.02 mm.
- Checks that the lip fits an oval's ends and a heart's point and notch; Auto Sizes picks a wall that does. Test Fit makes a small heart for a heart box.

## 0.1.0: Round and rectangular boxes
- A round or rectangular box (rounded corners) with a lid, carved side by side from one board: each half pocketed to its wall, floor and top, a lip on either half sliding into the other with the clearance you set, the outlines cut free with holding tabs.
- A lid lower than the stock (its area faced down first), magnet holes facing each other in both halves, a finger notch, and Test Fit: a small box with the same fit to try first.
- Auto Sizes (on for a first try): the wall, floor, top, lip, clearance (from the material), gap, margin, tabs, notch, magnet count and edges filled in for the box's size, stock and bit, made to fit each other; type in one to set it yourself.
- Finishing Pass (on by default): the roughing leaves an Allowance on the walls, then one lap round each, Conventional (the default) or Climb.
- Floor Corners: a ball or bowl bit rounds the pockets' floor corners.
- Edges: chamfers (a V-bit, with its flat tip allowed for) or roundovers on the outside seam where the halves meet, a Lead-In round the lip and the opening, and each Pocket Edge.
- The corner and edge bits are cut after the outlines, after a tool change when they're picked from the Tool Library and ncSender has a tool changer; otherwise with Corners Only and Edges Only, as their own programs.
- Every move sideways is at the machine's safe height (ncSender's Safe Z); the bit comes down quickly to 1 mm over the stock, then at the plunge rate.
- The Margin is wood left from the stock's edges to the outside of every cut.
- Bits picked from the Tool Library as in QuickCut: a list with a filter (T number, name, notes, size or slot); starting feeds from the bit and material.
- Lengths and feeds in mm or inches, mixed as you like (1/4", 6.35mm, 12mm + 1/8in, 60ipm); Up / Down step them.
- Checks before anything's cut: sizes that don't make a box, bits that don't fit, programs too big to load, a second bit with no speed or the wrong kind; a card switched off shows its header only.

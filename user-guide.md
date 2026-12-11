# Winfield's Lego Collection App: User Guide

Last updated Oct 19, 2026

This guide walks through every part of the app, tab by tab. It covers version v2026.12.11.1.

## Getting started

The app tracks a LEGO collection in one place: MOC builds, official sets, minifigures, and the drawers and bags the loose parts live in. For every build and set it knows what's needed, what's on hand, and what's still missing, and it builds shopping lists and reports from that.

**Opening it.** Open the site at [winfield01-lego.github.io/LegoInventory](https://winfield01-lego.github.io/LegoInventory/) in any browser, on a phone, tablet or computer. The app loads the collection from the site every time it opens.

**The tabs.** Seven tabs run across the top. Some have sub-tabs underneath:

| Tab | What it's for | Sub-tabs |
| --- | --- | --- |
| Overview | Totals, quick reports, and lists of builds and sets |  |
| MOC Collection | Your own builds and their parts | MOC Builds, MOC Parts |
| Shopping List | What to buy or find next, with checkmarks and a tally mode |  |
| Official LEGO Collection | Sets you own and their parts | Official Sets, Official Set Parts |
| Minifigures | Figures from your sets or added by hand |  |
| Drawers | Your physical storage, bags, and pull logs |  |
| Data & Tools | Connections, imports, backups, images and repair tools | Import, Images |

**Saving.** Every change saves automatically, first in the browser and then to the site a few seconds after you stop editing. Saving to the site needs the GitHub connection on the Data & Tools tab (see Data and tools). A device without it can view the collection but not save to the site.

**Lock.** The lock button stops accidental edits. While it's on, you can still search, filter, view and make reports, but quantities, names and other edits are blocked. Turn it off to make changes.

**Version badge.** The small badge in the bottom corner shows the app's version and when the data was last saved. Click it for sync details. When you've used another device, it also shows whether this browser and the site match.

**Find a part, Find a build and Collapse all.** **Find a part** in the header searches the whole collection for a part number or description. **Find a build** searches your MOC builds and official sets by name, set number (10497 or 10497-1 both work) or theme, with commas to look for several at once. Each result shows how many pieces you have; tap one, or press Enter for the top result, to open it. The menu next to the search limits it to MOCs or sets. **Collapse all** folds every open section on the current tab.

**Escape closes windows.** Pressing Escape closes the window on top, the same as its X button.

**Resizing windows (desktop).** Drag the handle in the bottom-right corner of a build, set or drawer window, or the Inventory a Bag window, to make it bigger. The size is remembered. Double-click the handle, or click the minimise button next to the X, to go back to the normal size.

**Bigger pictures.** On a phone or tablet, tap any part picture to see it large, with its part number and colour; **Change photo…** opens the photo window. On a desktop, part pictures in a window grow as you make the window wider.

**This guide.** The **Help** tab shows this guide inside the app. See Editing this guide at the end.

## Overview tab

The Overview tab is the home page. It shows how complete the collection is and holds the quick reports.

**Summary cards.** Five cards show totals and progress for MOC builds, official sets, minifigures, drawers, and bag inventory. The **Bag Inventory** card counts the pieces put away through Inventory a Bag, how many bags (and how many are still open), the batches, and the pieces in the last 30 days. Tap it to open the bag log. **Show all priority tiers** expands the MOC card to show progress for Short-term, Long-term and unranked builds separately.

**Quick reports.** Each report opens with **Browse the list** to look through it in the app. Each also offers **Generate CSV** and **Generate PDF** to save or print it. Shopping and reports explains the PDF options.

| Report | What it finds |
| --- | --- |
| Most Needed Parts | The parts your builds and sets are short on the most. Filter by priority tier and choose how many to show. |
| Almost Complete | Builds and sets close to done. Choose how that's counted: **Still to find (after drawers & bags)** (the default) takes off what your drawers and unfinished bags already hold, so a build missing 200 pieces with 190 of them in your drawers counts as 10. **Missing from the build itself** counts only what the build is short. Each row shows what's in bags and drawers, what's missing and what's still to find. Drawer and bag pieces are counted for each build separately, so two builds can count on the same pieces. **MOC priority** narrows the builds to Short-term, Long-term, both, Unranked, or none; official sets are always included. It remembers your choice, and the CSV, the PDF and the next report follow it. |
| Ready to complete from drawers & bags | Almost-complete builds and sets whose missing parts are all sitting in a drawer or a bag you're working through. It uses the Almost Complete settings and MOC priority; with **Still to find** counting, that's every build your drawers and bags can finish, however many pieces it's missing. |
| MOCs you can finish from your drawers | Builds, official sets, or both (choose in the dropdown) whose missing parts are all in your drawers, whatever the size of the gap. Each one lists the parts to gather and which drawer they're in, and flags any that share parts with another. |
| Drawer parts that could help your official sets | For each set that's short, drawer parts you could use for it instead of buying new. |

**Lists.** The **MOC Builds** and **Official Sets** sections list everything with its progress. Click any entry to open its summary window. A section for a storage location (for example **At Zorah's House**) lists the builds and sets kept there.

**Sets you can finish from your drawers.** The last list on the page names every official set whose missing pieces are all in your drawers, with how many pieces to gather. "Shares parts" means it needs some of the same pieces as another set on the list. Click a set to open it.

## MOC builds

MOC builds live on the **MOC Collection** tab. **MOC Builds** lists each build; **MOC Parts** is one big table of every part line across all of them.

### Add a build

1. On **MOC Builds**, type a name under **Add a build**. Add a theme and a storage location if you like.
2. Click **Add build**. It starts with no parts.
3. Add its parts list under **Upload parts for a build** (below), or add parts one at a time with **Add a part** in the build's window (or **Add part** on the **MOC Parts** tab).

To change a build's theme later, open its summary and edit the **Theme** box under the name, or edit the theme box on its card in the builds list. Both suggest the themes you already use as you type, or you can type a new one. Clear the box to remove the theme. The build moves to its new theme group straight away.

**Locations** opens the list of storage places (shelves, rooms, someone's house) offered for builds and sets.

### Import a parts list

Under **Upload parts for a build**, choose a build (or **+ New build**) and pick a CSV file.

- A full CSV works: Part Num, Quantity, Color, Description, elementId. **Download CSV template** gives you an example.
- Rebrickable's own parts-list export also works, even though it only has Element ID and Quantity.
- Choose several CSV files at once to import several builds. Each file is matched to a build by its file name, or starts a new build.
- Tick **Look up each part on Rebrickable** to fill in missing descriptions, element IDs and photos as it imports. This needs your Rebrickable key.

To start from an official set's parts list instead, see Official sets and minifigures.

### Your builds list

- **Group by** sorts builds into themes (the default) or Priority tiers, and remembers your choice. The theme buttons above the list always jump to that theme, switching back to theme groups if needed. Set each build's **Priority** to Short-term or Long-term; anything unranked is lowest. Reports can filter by these tiers.
- **Search builds** and **Show only builds still missing pieces** narrow the list.
- **Builds list (CSV)** downloads every build with its theme, location and progress.
- Click a build's **Summary** to open its summary window.

### The build summary window

The summary window holds everything about one build.

**Making room for the parts list (desktop).** Click the **Details, photo & totals** bar at the top to fold that part away; the totals stay on the bar. Drag the bar under the parts list to make the list taller or shorter, and double-click it to go back to the normal height. Both are remembered.

- **Details:** storage location, a short description, and instructions (paste a link, or **Upload PDF** to save the PDF to your site).
- **Photo:** choose a photo file to add one. **Push to site** saves it to your site so every device sees it. **Remove local copy** removes the copy saved in this browser.
- **Totals:** unique parts, pieces on hand out of needed, missing pieces, and percent complete.
- **Mark Complete** sets every line to fully on hand. **Clear All Quantities** sets every line's on-hand count to 0.
- **Recolour…** opens the Recolour tool (see Recolour and colour tools).
- **Missing pieces report** lists what's still short, as CSV or PDF, with the same filters, sorting and PDF layouts as the shopping list (see below). **Pull missing pieces** takes them from your drawers, your drawers and bags, or one bag, and logs them (see Drawers and storage).

### Adding a part to a build

In a build's window, **Add a part** (above the parts list) opens a short form:

1. Fill in the part number, colour, description and, if you have it, the element ID. Or click **Search parts**: the same search as Inventory a Bag opens, with your own parts first and the LEGO catalog a click away. Pick the part and its colour, press **Use**, and the form fills itself in.
2. Set **Need** (how many the build uses) and **On hand** (how many you already have for it).
3. Click **Add to this build**.

If the build already has that part in that colour, the numbers are added to the existing line rather than making a second one. The form stays open for the next part.

### Editing the parts list

Every line in the summary's **Parts list** can be edited:

- **Part #** and **Description:** type to change them.
- **Colour:** click the swatch and name to open the colour picker. Type to search, use the arrow keys, and press Enter to choose. The colours the part is actually made in come first, with how many sets each appears in; a large swatch previews the one you're on. If the colour isn't listed, choose **Use "…"** to keep your own name. Changing colour updates the element ID and picture. If the build already has that part in the new colour, it offers to combine the two lines.
- **Other colours** (the palette button next to the colour) opens a window of every colour the part comes in, with rarity, and switches the line with an Undo.
- **On hand / Needed:** type the numbers. A red **Missing** pill shows what's short.
- **Split** (the button above the bin) divides a line into 2 to 10 equal lines, for example 40 into 10 lines of 4. Leftovers go one each to the first lines, and the on-hand count is shared the same way. The new lines are exact copies, so you can then recolour each one on its own.
- **Delete** (bin icon) removes the line.

Click a column heading to sort. **Show only missing pieces** hides lines that are complete. The colour button next to it (it starts as **All colours**) filters the list to one colour. It lists every colour in the build or set with a swatch, how many pieces it has, and how many are missing, most-used first; type to search. The two filters work together, for example to see only the red pieces still missing. The totals at the top always count the whole build. The colour resets to All colours when you open a different build or set.

### The MOC Parts tab

This tab lists every line from every build in one table.

- Filters: **Missing only**, **Incomplete info** (lines missing a description, element ID or photo) and **No photo**.
- **Combine matching parts across builds** adds up the same part and colour from every build into one line.
- Each line has the same **Split** button as in the summary window.
- **Add part** adds a line to any build. **Search parts catalog** looks parts up on Rebrickable.
- **Fill incomplete info** looks up whatever is missing on the lines shown.
- **Priority labels** edits the labels offered in each part's Priority column.
- **Parts Master List** opens the master list (see Parts master list and part photos).

## Official sets and minifigures

Sets you own live on the **Official LEGO Collection** tab: **Official Sets** lists them and **Official Set Parts** shows every set's parts in one table. New sets are assumed complete until you mark something short.

### Add a set

1. Under **Add a set**, type the set number (for example 75192; the "-1" is added for you). Set how many copies you own (each copy becomes its own entry), and optionally a name and theme.
2. Click **Add set**.
3. Get its parts list, either way:
   - **From Rebrickable automatically:** click **Fetch parts and names for new sets**. This needs your Rebrickable key and also fills in the set's official name, theme, year and photo.
   - **From a CSV:** on Rebrickable, open the set's page, go to its Parts tab and download the CSV. Then upload it under **Official Set Parts Upload** on the Data & Tools tab. No account or key is needed.

Spare parts are left out automatically. The set's minifigures are added to the Minifigures tab with their own parts.

**Do you have the minifigures?** Once a new set's minifigures come in from Rebrickable, a window lists them with their pictures and asks which you have. It also asks when you add another copy of a set you already own.

- **One of a figure:** untick it if you don't have it. **Several of the same figure:** set how many you have.
- **Missing figures** stay on the Minifigures tab with their parts counted as missing, so they show up in the shopping list as something to find.
- **I have them all** (or **Save** with everything ticked) changes nothing.
- The question needs your Rebrickable key, because that's where the minifigure list comes from.

**Owning more than one of a set.** Each copy is its own entry, with its own parts list, missing pieces and location. The first copy keeps the plain number ("75324-1"), the second is "75324-1 #2", and so on.

- **On a set's card:** "Copy 2 of 2" shows which copy it is. **Another copy** adds one more, with all its parts counted as on hand; if it's missing pieces, lower those in its Summary.
- **Adding a set you already have**, or typing more than 1 under Add a set, makes the extra copies the same way. Each copy brings its own minifigures too.
- **Sets you'd already entered with a quantity of 2 or more** are split into copies automatically. Pieces you'd counted fill the first copy, then the next, so any shortfall shows on the last copy.
- **Lookups use the plain set number:** Rebrickable details, photos and minifigure lists, so every copy shares the set's photo.

### Your sets list

- **Group by** theme, release year or decade, and **Sort by** year, set number or name.
- **Show only sets still missing pieces**, **Sets list (CSV)** and **Sets report (PDF)**.
- **Sets missing pieces** is a report of every set that's short. See Shopping and reports.

### The set summary window

It works like the build summary. You can set a location, description, instructions and photo. You'll also see totals and the missing pieces report, and can pull parts from drawers or Recolour the set. In the parts list:

- **On hand** is the total across every copy you own.
- **Colour** uses the same colour picker as builds, so you can correct a line's colour.
- **Re-fetch parts from Rebrickable** replaces the list with Rebrickable's current one. Parts you'd marked short keep their shortfall.

### Deleting a build or set: put its parts away first

Deleting a MOC build (**Delete** on its card) or an official set (**Delete set**) opens a window that offers to put its on-hand pieces back into drawers first, so you don't have to count them again. It says how many pieces and parts that is, then gives three choices:

- **File them into drawers:** each part goes into the drawer that already holds the most of that part in that colour. Parts that aren't in any drawer yet go into one drawer you choose from the list. The banner afterwards names the drawers they went into.
- **Send them to a new bag:** starts a bag called "Put away — (name)" with every part listed and drawers suggested. You check it and put it away like any other bag, and can choose a drawer for each part.
- **Don't put anything away:** deletes it as before.

A set's minifigures aren't included. They're removed with the set unless another set has them or you added them yourself. **Cancel** leaves everything as it was.

### Turn a set into a MOC build

Use this to customise a set, for example to rebuild it in new colours or change parts, without touching the official set.

1. Open the set's summary and click **Make a MOC build…**. Or, for any set number (even one you don't own), go to **MOC Builds**, type it under **Start a build from an official set**, and click **Get the parts list**. A set you don't own is looked up on Rebrickable with your key.
2. Name the build. It defaults to "Set name (custom)".
3. Choose whether to **Include the minifigures' parts**.
4. Choose the **Pieces on hand**:
   - **None yet:** you'll gather the pieces.
   - **Same as the set:** you're using the set's own pieces.
   - **All of them:** only offered for a set you don't own.
5. Tick **Remove the official set from my collection** only if you're taking the set apart for this build.
6. Click **Create the build**. Its summary opens, ready to edit. The theme, location and photo come along, and the description notes which set it came from.

### Minifigures

The **Minifigures** tab lists every figure, each with its own summary, photo, parts list and missing-pieces tracking.

- Figures from your sets are added automatically. **Find minifigures in my sets** checks sets added before that was automatic.
- **Look up minifigures on Rebrickable** finds figures by name, set number or theme, so you can add ones you own on their own.
- **Minifigure parts in your MOC builds** finds heads, torsos, legs and headwear in your builds. It can move them into their own figure groups, with a Move back button.
- **Almost complete minifigures** is a report of figures missing only a few pieces. Tick **Only ones my drawers can finish** to narrow it.
- **Photos and parts lists** has tools to fetch details for hand-added figures, save figure photos to your site, and re-fetch parts lists.

### Fix Historic Data

This section at the bottom of Official Sets repairs sets added before a feature existed:

- **Fetch set photos and release years**.
- **Look up missing element IDs**.
- **Backfill missing photos**.
- **Check sets against Rebrickable** compares many sets' parts lists at once. It shows what would change, and **Apply** updates only the sets you leave ticked.
- **Mark all sets complete** sets every set to fully on hand. It can't be undone.

## Drawers and storage

The **Drawers** tab is an inventory of your physical storage drawers and bins, separate from builds and sets. Reports and shopping lists count drawer stock, so you know what you already have before you buy.

### Find a drawer

The **Find a drawer** box sits at the top of the Drawers tab. Start typing and matches appear as you type:

- **A drawer name** (such as A1) lists matching drawers, with each drawer's group, notes, and part and piece counts. Tap one to open it.
- **A part number or element ID** lists every drawer holding that part, with the colours and quantities in each. Tap a drawer to open it with that part's lines highlighted.

Press Enter to open the top match straight away.

The Drawers tab starts with **Find a drawer**, then **Inventory a bag**, then **Reports**. Reports holds three lists: Parts in more than one drawer, Empty drawers, and Rarest parts you have. Its heading shows how many drawers are empty and how many parts are split.

### Parts in more than one drawer

This report lists every part that's split across two or more drawers, with how many are in each. The number in its heading is how many there are.

- **Same part and colour** (the usual view) treats each colour separately. **Same part, any colour** groups all colours of a part, for example to see which drawers hold any 1 x 1 bricks.
- Filter by part number, description, colour or drawer, and sort by most drawers, most pieces, part number or description.
- Tap a drawer chip, such as "A5: 260", to open that drawer with the part highlighted.
- To put them all in one place, choose a drawer and click **Combine here**. You're asked to confirm first, and the quantities are added to the line already in that drawer. **Undo** puts them back, as long as you haven't changed the filter or settings since.

### Empty drawers

This section lists every drawer with nothing in it; the number in its heading is how many. Each shows its group, notes and when it last changed; tap one to open it.

- Sort by drawer, by group, or most recently changed first.
- **Count drawers whose lines are all at 0 as empty** is on by default, so a drawer that only has lines with a quantity of 0 counts as empty.
- **Report (CSV)** and **Report (PDF)** download the list.

### Rarest parts you have

This report lists the parts you have that appear in the fewest official sets, using Rebrickable's set counts. How many of a part you have doesn't change its place.

1. The first time, click **Look up set counts**. It fetches each part's colour list from Rebrickable, about one part a second, so a few minutes for a big collection. The status line shows its progress, and the same button becomes **Stop**. The counts are kept, so next time only new parts need looking up.
2. Choose how rarity is counted:
   - **Fewest sets in total (any colour)** ranks each part by its set count added up across all colours. A set that uses the part in two colours counts twice. Each line shows the colours you have.
   - **Fewest sets in the colour I have** ranks each part and colour separately. "In no sets" means Rebrickable lists no set with that part in that colour.
3. Choose how many to list (rarest 25, 50, 100, 250 or all). Tick **Include parts in my builds & sets, not just drawers** to rank those parts too.
4. For market value, pick how many of the rarest parts to price (top 10 to 50) and click **Get BrickLink price guides**. Each of those parts gets links to its BrickLink price guide, for the part and for each colour you have, showing average sold and for-sale prices. The app can't fetch the prices by itself (see below).
5. **Report (CSV)** and **Report (PDF)** download the list. The CSV includes the price guide links.

Parts Rebrickable doesn't recognise are left out, and the status line says how many.

**Why prices are links:** BrickLink's API doesn't allow requests from a web page, and Brick Owl's price data needs approval from Brick Owl. Fetching prices automatically would need a small server holding your own BrickLink API keys.

### Interchangeable parts

LEGO often makes more than one version of a part that does the same job, like 15712 and 2555 (1 x 1 tiles with a clip). A build may list one while your drawers hold the other. This report under **Reports** handles that:

- **Add pair:** type two part numbers and click **Add pair** to mark them as interchangeable.
- **Find pairs on Rebrickable:** checks each part your builds and sets still need against Rebrickable's alternates and other molds, about one part a second, and adds the pairs it finds. **Stop** ends it early; next time it skips parts checked in the last 30 days.
- **Needed parts you could swap for one you have:** every part still needed where you have the other version in the same colour, with how many and where. **Use #… in N builds** switches that part to the alternate in every build that still needs it. You're asked to confirm first, and **Undo** puts the builds back.
- **In a build summary**, tap the **Alt** chip next to "Missing" to switch just that line.
- **How switching works:** pieces you already have stay as the original part on their own line, and only the ones still needed become the alternate. If the build already has a line for the alternate in that colour, they're added to it. Official sets keep their own part.
- A pair you remove (×) stays removed, even if Rebrickable lists it.

Wherever a needed part shows, in Most needed, the shopping list and build summaries, an **Alt** chip (for example "Alt #2555 ×40") means you have an interchangeable version in that colour. Hover over it to see where.

### Set up drawers

Open **Manage Drawers & Add Parts**:

- **Add a drawer:** type a name (for example A1) and an optional group, then **Add drawer**.
- **Bulk add drawers:** paste a list of names, one per line, and optionally give them all one group.
- **Group existing drawers:** give every drawer whose name starts with a prefix the same group, so A1 to A60 become group "A" in one step.

### Add parts to drawers

- **Quick add:** **Search parts to add to a drawer** searches the full catalog. Pick a part, tick each colour you have, enter how many of each, choose a drawer, and add them all at once.
- **Add a part directly:** type a part number and colour (or just an element ID). The description and element ID fill in for you. If that part and colour is already in the drawer, the quantity is added to it.
- **Inventory a bag:** for a whole bag or lot of loose parts. See the next section.
- **Drawer Parts Upload** on the Data & Tools tab replaces a drawer's contents from a CSV, which is handy after a recount.

### Your drawers

Each drawer card shows its group and contents. Click one to open its window, where you can add parts, edit quantities and move parts out. The search box above the drawer's parts list narrows it as you type, by part number, colour, description or element ID. Sizes like "2 x 1" work, and commas search for several at once ("dark blue, black").

**Colours for a drawer.** If you keep some drawers for particular colours, tell the app: open the drawer's window and type a colour into **Add a colour** under the notes (it suggests your colours as you type), then press Enter. Add as many as you like, and click **×** on a colour to remove it. The drawer's card shows its colours.

- **What it does:** when you inventory a bag, a part you don't already have in that colour goes to the colour's drawer by default, marked **suggested (colour drawer)**. You can still pick another drawer.
- **What comes first:** a part and colour you already have stays with the drawer that holds it. A colour drawer comes next. If none of your drawers has that colour, the app suggests a drawer that holds the same part in another colour, as before.
- **Several drawers with one colour:** the one that already holds that part (in another colour) is suggested first. The colour's chip in the drawer window shows how many other drawers share it.

**Pins, axles & bars drawers.** Technic pins, axles and bars come in such big numbers that they can swamp your piece counts. Tag the drawers that hold them: tick **Pins, axles & bars** on the drawer's card, or in its window under the notes.

- **What it changes:** tagged drawers are left out of the drawer total and the collection total on the Overview, and each drawer group's heading shows them separately ("+ 843 pins, axles & bars").
- **Where they're counted:** the Overview's Drawers box has a **Pins, axles & bars** section, folded by default. Its heading shows the total. Open it for a split into pins, axles, bars and other parts in those drawers, sorted by each part's description, plus a button for each tagged drawer.
- **What it doesn't change:** the parts still count everywhere else. Builds, the shopping list and Find a part still see them.

**Move / combine / swap drawers** has two modes:

- **Move / combine:** move some or all parts from one or more drawers into another, new or existing. Matching parts are added together. You can also remove a source drawer if it ends up empty.
- **Swap two drawers:** exchange what two drawers hold. Each drawer keeps its own label and group. Tick the box to swap the notes too.

### Find & Manage Drawer Parts

Search any part by number, description or colour to see exactly which drawer it's in. From there you can remove it, or **Move to build/set**. That moves the quantity out of the drawer and adds it to a build's or set's on-hand count.

### Missing pieces report

Open a build's or set's summary and click **Missing pieces report**. The summary line counts what's missing, what your drawers and unfinished bags cover, and what's still to find.

- **Filters:** search, colour, part type (simple, complex, translucent), drawer status (still to find, partly covered, fully covered, some in drawers or bags, none in this colour, none of this part at all) and a minimum quantity missing, the same as the shopping list.
- **Sort by:** up to three levels, by description, part number, colour, quantity missing or quantity still to find.
- **Each line** shows how many are missing, how many are in drawers (and which), how many are in bags (and which), and what's still to find.
- **PDF:** the same choices as the shopping list PDF: PDF order, **Headings**, **New page per group**, **New column per group**, the five layouts (compact portrait, compact landscape with 2 or 3 columns, detailed table, detailed table landscape) and **Only what's still to find**. With that ticked, quantities are what's still to find after your drawers and bags; unticked, they're the full number missing. These settings are remembered.
- **CSV** includes the drawer and bag columns.
- The PDF and CSV follow the filters, or only the parts you've ticked when **Only picked parts** is on.

### Pull missing pieces for a build

1. Open a build's or set's summary and open **Missing pieces report**.
2. Choose where the pieces come from in the menu next to **Pull missing pieces**:
   - **from drawers:** only your drawers.
   - **from drawers, then bags:** your drawers first, then any unfinished bags in Inventory a Bag for whatever the drawers don't have.
   - **only bag: (name):** just that one bag, for example a lot you bought for this build. Your drawers aren't touched.

   Click **Pull missing pieces**. The app takes those pieces and adds them to the build's on-hand count. Pieces taken from a bag come off that bag's list; a bag line that's used up is removed, and the bag stays open.
3. Open the **Pull log** (also on the Drawers tab as **View pull log**). It lists each part and the drawer or bag it came from. Tick each line as you physically take it. Ticked parts drop out of the list right away and the list stays where you are, so you can work down it without scrolling back. **Show ticked** brings them back if you need to untick one. **Undo** puts the pieces back in the drawers or bag they came from.

The pull log can be printed as a CSV or PDF, and **Only pulls with parts still to grab** hides finished pulls.

## Inventory a bag

Use **Inventory a bag** (Drawers tab) to work through a bag or lot of loose parts. You list each part, then send it to drawers, all at once or in batches as you finish sorting. Parts in a bag you're partway through already count in reports, so nothing gets bought twice.

**Just looking?** With editing locked, **Inventory a bag** still opens, in view-only mode. You can switch between saved bags with **View**, see each bag's lines, stats and batch log, and open the bag log. Nothing can be added, changed, ticked or moved, and nothing is saved. Unlock editing to work on a bag.

### Add parts to the bag

1. Click **Inventory a bag**.
2. Click **Search parts**. The window lists every part you have in your drawers, one line per part number (colours come later), with how many you have and where. Type a description or part number to narrow the list as you type; sizes like "1x2" and "1 x 2" both work, and an element ID finds its part too. Tick **Include parts in my builds & sets** to also list parts your builds and sets use that aren't in a drawer yet. On a computer the pictures are bigger, and you can drag the window's bottom-right corner to make the window and its pictures larger still.
3. Pick a part to see the colours you have, with how many and which drawer. Tick the colours in the bag, set how many of each, and click **Add selected**, or use **Use** to add one. Need a colour you don't have yet? **Show every colour of this part from the LEGO catalog** adds the rest. After adding (or pressing Back), you're back at the same spot in the same results, with your search exactly as you typed it, so you can pick the next part straight away or change the search. Close the window and open **Search parts** again later, and your last search and its results are still there.
   - Can't find a part? Click **Can't find it? Search the LEGO catalog** to search Rebrickable for what you typed, then pick the part and its colours the same way. **Back to my parts** returns to your own list.
   - **Parts go to** (next to Search parts) sends everything you add to one drawer. Leave it on **Suggest automatically** to match each part to the drawer that already has it.
4. Check each line's quantity and drawer. Parts already in a drawer are matched automatically. "Suggested (diff. color)" means the same part sits in that drawer in another colour; change it if that's wrong. Each time you open the bag window or resume a bag, lines without a drawer are matched again, so drawers you've made since starting the bag are picked up. A drawer you chose yourself is never changed.
5. Give the bag a label, for example "eBay lot #4471".

The stats strip above the list shows lines, pieces, how many your builds need, parts new to your drawers, and lines still needing a drawer.

**Fun facts about this bag** sits under the stats strip; click it to open it (it stays open or closed the way you left it). It shows:

- **Top colours:** the five colours with the most pieces, with a swatch and their share of the bag.
- **Top parts:** the five parts with the most pieces, all colours added together.
- **Rarest part:** the part and colour that turns up in the fewest official sets, using Rebrickable's set counts. Parts not looked up yet are counted, and **Look up set counts** fetches them with your Rebrickable API key, about one part a second. The counts are shared with Rarest parts you have, so parts looked up in either place don't need looking up again.
- **Biggest part:** the part with the largest footprint in studs, read from the size in its name ("Plate 6 x 16" is 96 studs). Wheels and tyres are left out because their sizes are in millimetres.
- **Drawers that got the most:** once parts have been put away, the five drawers that received the most pieces from the bag.

**The whole bag.** Once you've moved a batch to your drawers, a **The whole bag** strip appears above the facts. It counts everything inventoried in the bag, put away and still in the list: pieces in all, pieces put away, batches, drawers filled, pieces still in the list, part lines, different parts and colours, and the dates it was put away. The facts then have a **Facts for** choice: the whole bag (the default), just what's still in the list, or just what's been put away.

On a desktop, drag the window's bottom-right corner to make it bigger. The saved bags list, and the bag's own list each have a grab bar underneath: drag it to make that part taller or shorter, or double-click it for the normal height. Sizes are remembered.

### Photo scan

**Photo scan** (next to Search parts) adds parts from a photo instead of searching for each one. It uses [Brickognize](https://brickognize.com), a free part-recognition service.

1. Spread the parts on a plain surface that contrasts with them, such as white paper for dark parts or a dark cloth for light ones. Leave a little space between pieces and take the photo from straight above, in even light.
2. Click **Photo scan**, then **Take or choose a photo**. On a phone this opens the camera.
3. The app finds each piece and draws a numbered box around it. It judges each part of the photo against the table around it, so uneven light, wood grain and a sheet of paper with the table showing at the edges are fine. Tap a box to leave that piece out, and tap it again to put it back.
   - **Missed a piece?** Move **Sensitivity** up. It's most needed for light parts on white paper or dark parts on a dark cloth, so a contrasting background helps most. Move it down if specks or shadows get boxed.
   - **Boxes still wrong?** Tap **Draw boxes** and drag a box around each piece yourself, then tap **Done drawing**. **Clear boxes** removes them all first, and **Find again** goes back to the automatic boxes.
   - **Best results:** lay the parts on a bright green or blue sheet, such as felt or poster board, then tap **Tap the background** and touch an empty spot. On a coloured sheet like that, the app compares colour rather than brightness, so shadows and uneven light are ignored and the boxes fit the parts tightly. It remembers the background until you press **×** next to "Background set". Tapping a white or wooden background helps a little, but a coloured sheet makes the real difference.
   - Pieces that touch can come out as one box, so move them apart and take another photo.
4. Click **Identify**. Each piece is sent to Brickognize, one at a time.
5. Check each line before adding it:
   - **Part:** the menu holds Brickognize's best matches with how sure it is. "Low match — check it" marks anything under 60%. If none of them is right, choose **Search for the right part…**. The bag's Search parts window opens with your last search, so you can search by description or part number, or search the LEGO catalog. Pick the part, then its colour, and press **Use**. It goes back to that line, colour and element ID included, instead of into the bag. **Type a part number…** is still there if you already know the number. BrickLink numbers are switched to Rebrickable's automatically when they differ, as long as your Rebrickable API key is set.
   - **Colour:** it's suggested from the photo, preferring colours you already have for that part. Lighting fools it easily, so check it. Pick from the menu, which lists the colours you have the part in, then the colours it comes in (when your Rebrickable key is set), then every colour. **Type another colour…** at the bottom is for anything else. The small square next to the menu shows the colour you picked, beside the one seen in the photo. The picture next to your photo crop shows the part in the colour you picked, from your own pictures or Rebrickable's, so you can compare them side by side. Change the colour and the picture changes with it.
   - **How many** and the tick box.
6. Click **Add ticked to bag**. Each line gets the element ID for its part and colour, taken from your collection or from Rebrickable when your key is set, so the bag shows the part in the right colour. Matching lines are combined with any already in the bag and get drawer suggestions like any other line. Then take the next photo, or click **Done**.

**Other ways to scan.** The menu next to the photo button has three modes:

- **Several parts in one photo:** the steps above.
- **One part per photo (pick many photos):** each photo is one part, with no boxes. Take a quick run of photos with your phone's camera, one part each, then pick them all at once. You get one line per photo.
- **Live camera, one part at a time:** no photos or boxes at all, and usually the quickest way through a pile.
  1. Prop the phone, or hold it steady, over an empty spot on the table, and tap **Start camera**.
  2. Wait for **Ready**. The app first learns what the empty spot looks like.
  3. Put down one part. Once it sits still the app captures it, says **Got it**, and identifies it while you take it away and put down the next.
  4. The same part in the same colour is counted on one line ("Seen 3 times"), so a run of identical bricks stays tidy.
  5. Tap **Learn the empty spot** if the light changes or the phone moves.
  6. Check the list as you go, then **Add ticked to bag**. The camera keeps running for the next batch, and **Done** turns it off.

The camera only works when the app is opened from your site (winfield01-lego.github.io). The browser asks for permission the first time. While the camera is on, the app asks the phone to keep the screen awake. If the phone still turns the camera off (you switch apps, or the screen locks), it comes back on when you return to the page.

**Your list is saved as you go.** Every change to the scan list is saved on the device straight away, including parts still waiting to be identified. If the page closes, reloads or the phone switches off, open Photo scan again and the list is back where you left off ("Picked up your saved list"), and any parts that were waiting are identified then.

- **Adding to the bag:** **Add ticked to bag** takes the ticked lines off the list. Unticked lines and any still being identified stay on it, and further photos add to the same list.
- **Discard list** (tap it twice) throws the whole list away.

**Scan on the phone, review on the laptop.** When your site is set up (Data & Tools), each scan list also syncs to it, with small pictures of each piece.
1. Scan on the phone. The line at the top of the list says it's saved and synced.
2. On the laptop, open a bag and then **Photo scan**. Under **Scans waiting**, click **Open** on the phone's list.
3. Check the parts, colours and counts with the bigger screen and the search, then **Add ticked to bag**.

Both devices can work on the same list. Each line keeps whichever edit was made last, and lines added to the bag on one device disappear from the other. The other device sees changes the next time it loads the app.

**If Photo scan can't connect.** The app talks to Brickognize directly from your browser. If you see "Your browser couldn't reach Brickognize" every time, even with a good connection, Brickognize is probably refusing requests from web pages. You can get around that with a free Cloudflare Worker as a relay:

1. Sign in at dash.cloudflare.com, open **Workers & Pages**, and create a Worker.
2. Replace its code with the code below and deploy it.
3. Paste the Worker's address (it looks like https://something.workers.dev) into **Connection settings** at the bottom of the Photo scan window, and click **Save**.

```js
export default {
  async fetch(req) {
    const cors = { 'Access-Control-Allow-Origin': '*', 'Access-Control-Allow-Methods': 'POST, OPTIONS', 'Access-Control-Allow-Headers': '*' };
    if (req.method === 'OPTIONS') return new Response(null, { headers: cors });
    const path = new URL(req.url).pathname;
    if (req.method !== 'POST' || !path.startsWith('/predict/')) return new Response('Not found', { status: 404, headers: cors });
    const r = await fetch('https://api.brickognize.com' + path, { method: 'POST', body: req.body, headers: { 'content-type': req.headers.get('content-type') } });
    return new Response(r.body, { status: r.status, headers: { ...cors, 'content-type': r.headers.get('content-type') || 'application/json' } });
  }
};
```

The relay only passes photos on to Brickognize; it never sees your collection or any keys. Empty the box and click Save to connect directly again.

### Save and come back

- The bag saves itself a moment after every change: adding parts, changing a quantity or drawer, ticking or removing a line, or renaming it. A note next to the label shows "Saved automatically" with the time. Saved bags are listed at the top with **Resume** and delete buttons, so you can finish later on any device.
- **New Bag** saves the current one and starts a fresh list.
- **Clear all** empties the list of waiting parts. A bag that already has batches stays open.

### Put away part of a bag

You don't have to finish a bag before putting anything away.

1. Tick the lines you've sorted. **All** and **None** tick or clear everything. **With a drawer** ticks every line that has a drawer chosen and unticks the ones still waiting for one. **Tick everything going to…** ticks every line headed for one drawer or drawer group.
2. Sorted only some of a line? A ticked line with more than one piece shows "move \[\_\_\] of N" in place of its quantity box. Enter how many to put away now; the rest stay in the bag. To change how many are in the bag, untick the line first.
3. Click **Move ticked**. Those pieces go into their drawers as one batch, and the rest of the bag is saved automatically under the same label.
4. Keep adding parts and repeat. A note shows how much has gone so far, for example "Already put away from this bag: 58 pieces in 2 batches."

**Move all to drawers** puts away everything that's left as one more batch. The bag still stays open, even with nothing waiting in it, so you can keep adding to it later.

### This bag's batch log

Once anything has been put away from a bag, a **Batch log for this bag** panel appears in the bag window, under the "Already put away" note. Click it (or **See batches**) to open it:

- Each batch is listed newest first, with its date, line count and piece count.
- Click a batch to see every part in it, how many went, and which drawer each went to.
- **Open in the full bag log** opens the main Bag Inventory Log, searched to this bag, where you can also export a PDF.

### Close a bag

A bag stays on your list of open bags until you click **Close bag**. Closing takes it off the list; its batches stay in the bag log. If lines are still waiting in the bag, you're asked first, and those lines are dropped (nothing comes out of your drawers).

To pick a closed bag back up, open the bag log, expand one of its batches and click **Reopen this bag**. It comes back with its count of pieces already put away. **See batches** in the bag window shows every batch from the current bag.

### Bag log

At the top of the bag log, a summary shows the total pieces inventoried and since when, the number of bags (open or closed, plus pieces still waiting in open bags), batches and average batch size, different parts and part numbers, drawers filled, and pieces this month and in the last 7 days. Below it, your bags are listed largest first with pieces, batches and dates; tap one to show its batches along with a summary of the whole bag: pieces, batches, drawers filled, part lines, different parts, colours and the dates it was put away, plus its fun facts (top colours and parts, rarest and biggest part, and the drawers that got the most). For a bag that's still open, what's waiting in it is counted too. Click **×** to close the summary. **Show all** lists every bag. When you search, a line shows how many batches and pieces match.

**View bag log** lists every batch moved to drawers, with its label and date. Each move is logged as "Label (batch 1)", "Label (batch 2)" and so on. Search by label, part number, description or colour to find which bag a part came from, or **Export PDF**.

## Shopping and reports

The **Shopping List** tab turns what your builds and sets are missing into a list to take shopping. The reports turn the same information into CSVs and PDFs.

### Build a shopping list

1. Pick which builds, sets and minifigures to include. Builds are listed in priority order (Short-term, Long-term, Unranked, then Completed), the same priorities as the MOC list. **Short-term**, **Long-term** and **Unranked** tick every build of that priority. Use **Select all** or **Clear**, or a quick pick: **Top 20 Most Needed** or **Almost Complete** (builds, sets and minifigures missing no more than the number you set).
2. Choose how the list is worked out:
   - **Only show parts still needed**.
   - **Combine matching parts across builds into one list**.
   - **Subtract drawer & bag stock from amount needed**, so you only buy what you can't find at home.
   - **Hide parts fully covered by drawer & bag stock**.
3. Narrow it down if you like: the **Priority** filter shows just Short-term, Long-term, Unranked or Completed builds, or just sets and minifigures (any part priority labels you use are listed there too). **Sort by** includes **Build priority**. Drawer and bag stock goes to Short-term builds and sets first, then Long-term, then Unranked, as in Most Needed.
4. To see only what you still have to hunt for, set the drawer status filter to **Still need to find (after drawers & bags)**. It hides parts your drawers and bags fully cover, whatever the checkboxes above are set to. The same filter also offers **Partly covered by drawers & bags** and **Fully covered by drawers & bags (just pull them)**. Drawer and bag stock is shared out in list order, the same way the "still needed" numbers are worked out.
5. Tick parts off as you find them. Checkmarks are saved, so you can stop and carry on later. **Clear checkmarks** starts over.

**Shopping mode** opens the current shopping list full screen, made for a phone in the store or at the parts bin. It shows exactly what your filters show, so set them first (for example **Still need to find**).

- Each part is a large card with a big picture, the colour, how many you need, and which drawers already hold some.
- Tap the big **✓** when you've found them all, or use **−** and **+** to count as you go. Reaching the number needed ticks the card automatically.
- Not looking for a part right now, or it's not a priority? Tap **Later**. The card moves to a **Later** section at the bottom; it isn't cleared or ticked. Tap **Back up** to return it to its normal place. Later parts stay at the bottom until you move them back, and that carries over to your other devices.
- The bar at the top shows parts done and pieces found. **Hide found** clears finished cards out of the way, and **Find in list** searches (commas work here too).
- Your checkmarks and counts are the same ones the normal list and Tally Mode use, so you can switch between them and nothing is lost. **Done** (or Esc) goes back to the normal list.

**Add found pieces to your builds.** When you've tallied what you found, in Shopping mode or Tally Mode, press **Add to builds** (in Shopping mode) or **Add found to builds** (in Tally Mode). Each counted piece is added as On Hand to a build or official set on the list that still needs it, Short-term builds first, and never more than a line needs. You see a summary of how many pieces go to each build before anything changes. Pieces beyond what's needed stay in your tally, so **File to Drawers** can put them away. Added parts drop off the shopping list because they're no longer needed, and **Undo** next to the buttons puts the builds and your tally back.

**Send found pieces to a new bag.** If you'd rather put what you found away in drawers than add it to builds, press **To a new bag** (in Shopping mode) or **Send to a new bag** (in Tally Mode). A new bag, "Shopping finds" plus the date, opens in **Inventory a Bag** with every tallied part, its count, and suggested drawers. Put the pieces away in batches like any other bag, and the bag log records them. Any bag you already had open is saved first. Counts and ticks for those parts are cleared from the shopping list, and your builds' On Hand counts don't change.

**Tally Mode** switches to a counter view for counting pieces as you find them.

- **Reset Tally** zeroes the counts, and **Show completed parts** brings back parts you've finished.
- **File to Drawers** puts the found pieces into their drawers. The **Drawer picker** narrows the drawer choices to one group.
- Filing to drawers doesn't change how many pieces your builds show as still needed. Use **Pull missing pieces** for that (see Drawers and storage).

On a computer, the part pictures in the list are larger, so they're easier to recognise.

**Getting the list out:** **Shopping list report (PDF)**, **Export CSV**, or **Export to BrickLink Wanted List**. **PDF order**, next to the PDF button, sets how the report is ordered. The choices are the same order as the list, colour, part number, description, most needed first, build, parts already in your drawers first, or part type. With **Headings** ticked, the report adds a heading row with a part and piece count each time the colour, part number, build, drawer status or part type changes. **New page per group** starts each of those groups on a fresh page: one page (or more) per colour when the order is Colour, per part when it's Part number, and so on. It has no effect with "Same as the list" or the other orders without groups.

**Export to BrickLink Wanted List** copies the list to your clipboard in BrickLink's Wanted List XML format and shows it in a box with **Copy XML**, **Open BrickLink's upload page** and **Save as a file**. BrickLink only accepts this format pasted as text, not uploaded as a file. On BrickLink, go to Want → Upload, choose the **Upload BrickLink XML format** tab, pick the wanted list to add to, paste, and click Proceed to verify. If you save the file, open it in a text editor (Notepad, TextEdit or Notes) to copy it: a web browser shows only the values without the tags. BrickLink sometimes numbers a part differently from Rebrickable, so the export first looks up each part's BrickLink number on Rebrickable (this needs your Rebrickable API key) and uses that, telling you which numbers it changed. Parts BrickLink has no listing for are named so you know why BrickLink rejects them. The numbers it finds are remembered, so later exports are quicker. Colours BrickLink doesn't recognise are skipped and listed.

**Layout** has five choices, and the report remembers your settings:

- **Compact portrait** (the default) fits the most on a page. It uses the same style as the Overview's quick reports: two columns down the page, each part as its picture, its quantity, its colour, and its description with the part number. A part several builds need is one line, with their quantities added together. **Only what's still to find** works with every layout. Ticked (the default), each quantity is what's still to find once your drawers and bags are counted, and parts they fully cover are left out; the detailed table's column is then headed **To find**. Unticked, each quantity is everything still needed, with nothing taken off for your drawers and bags. For a long list it's roughly a third to an eighth of the pages of the detailed table.
- **Compact landscape (2 columns)** is the same report turned sideways, with more room for each description.
- **Compact landscape (3 columns)** fits three columns across a sideways page. To make room, the part number comes first, then the description.
- **Detailed table** has one part per row, with the build column and the drawer and bag counts.
- **Detailed table (landscape)** is the detailed table turned sideways, with wider columns.

In all three compact layouts, **New column per group** (on unless you turn it off) starts each colour (or part, build, and so on) in its own column, so no column mixes two colours. If a colour is short, the rest of its column stays blank and the next colour starts at the top of the next column. Untick it to run the colours on one after another, which uses fewer pages; with **Headings** on, each colour still gets its heading row where it starts. Tick **New page per group** to put each one on its own page instead.

The pictures in the PDF are downloaded six at a time, and the button shows **Loading pictures 340/1234…** while that happens, so a long list can take a few minutes. A picture that fails is tried once more. Pictures already downloaded are reused for the next PDF until you reload the page.

### The reports

| Report | Where | What it lists |
| --- | --- | --- |
| Most Needed Parts | Overview | Parts short across the most builds and sets, by priority tier |
| Almost Complete | Overview | Builds and sets missing only a few pieces |
| Ready to complete from drawers & bags | Overview | Almost-complete builds your drawers and bags can finish |
| MOCs you can finish from your drawers | Overview | Builds your drawers alone can finish |
| Drawer parts that could help your official sets | Overview | Drawer parts that would fill a set's gaps |
| Sets missing pieces | Official Sets | Every set that's short, part by part |
| Almost complete minifigures | Minifigures | Figures missing a few pieces |
| Missing pieces report | A build's or set's summary | What one build or set is still short |

### Choosing what goes in a report

- **Browse the list** opens the report in the app first.
- **Pick the key parts.** In Browse the list, or in a summary's missing pieces report, tick the parts you want. Then tick **Only picked parts in the PDF & CSV** to print just those, which is handy to take shopping. In Most Needed Parts and the sets report, **Pick all shown** ticks every part the list is showing (so set **Show top** to how many you want first), and you can then untick the few you don't want. **Clear picks** starts over.
- **Show** and **Sort** choose which parts appear and in what order (for example by colour or by part).
- **Sets in this report** (Sets missing pieces) chooses which sets to include, with All, None and a filter.
- **New page for each set** starts every set on a fresh page when a report covers several sets.

### PDF layouts

- **Portrait** is one column, grouped by set or build where the report covers several.
- **Landscape** fits two columns per page. It reads down the left column, then the right, then on to the next page. A set's name heads its parts, and a group that runs onto a new column is marked "(continued)".
- Every PDF and CSV starts with a **Settings** line recording the filters and sorting used, so a printout says how it was made.

## Recolour and colour tools

**Recolour** swaps a build's or set's colours to a theme or your own palette. It checks that every part is actually made in its new colour, then makes a new build with the new colours. The original stays as it is.

### Recolour a build or set

Open the build's or set's summary and click **Recolour…**.

1. **Pick a colour scheme.** There are 39 built-in schemes, in three groups:
   - **Classic Space themes:** Classic Space, Blacktron, Blacktron II, Futuron, M:Tron, Ice Planet 2002 and more.
   - **Other looks:** Imperial gray, Desert, Ocean, Castle stone, Steampunk, Neon and others.
   - **Special:** All translucent.

   Your own palettes appear at the top. The build's most-used colour becomes the scheme's first colour, the next most-used the second, and so on. **Keep light & dark bluish gray** and **Keep metallic accents** leave those alone.
    **All translucent** (under Special) turns the whole build see-through. Each colour becomes the translucent colour closest to it: Red to Trans-Red, Blue to a trans blue, White and light colours to Trans-Clear, dark colours to Trans-Black. Untick the grey and metal options to make those translucent too. When you check the parts, any part not made in its translucent colour gets the closest translucent colour it *is* made in, and parts that don't come in any translucent colour keep their original colour.
    **Randomise** gives each colour a random new one; press it again for another mix. Choose where the colours come from: the scheme's own colours, any common colour, or any colour at all. Grays and metallics stay as they are while those boxes are ticked.
2. **Check each colour swap.** Every colour in the build is listed with its piece count and its new colour. Change any of them from the dropdown.
3. **Preview on the photo** (optional). See below.
4. **Check the parts on Rebrickable.** Choose when a part counts as too rare (not made in that colour, or in fewer than 5 or 20 sets). Then choose what happens: try the scheme's other colours, keep the original, or use it anyway and flag it. Click **Check parts**. Each line gets a badge: common, uncommon, rare, not made, or unchanged.
5. **Save it.** Name the copy and click **Create recoloured copy**. **Plan (CSV)** downloads the swap plan. **Save as my palette** turns these swaps into a palette for other builds.

### Photo preview

**Preview on the photo** repaints the build's photo with the new colours, with a slider to compare before and after.

- It uses the build's own photo, the one on your site, or for sets Rebrickable's picture. **Use another photo** tries any picture just for the preview.
- **Colour matching** widens or narrows what counts as each colour. Raise it to catch shadows and glare, and lower it if colours bleed.
- **Leave the background alone** stops a plain backdrop being repainted.
- **Save image** downloads the "after" picture.

It's a guide, not an exact render: every part of one colour changes together, and white on a white backdrop or black next to dark gray can blur together.

### Palettes

In the Recolour window, **New palette**, **Copy to edit** and **Edit palette** open the palette editor:

- Name the palette and list up to 8 main colours in order. Move each up or down, or remove it.
- Choose what transparent parts (windows, lights) become, or keep them as they are.
- A large preview shows the colours together: a band sized by how much of a build each will cover, a big tile per colour, and a small brick wall in those proportions.

**Manage palettes** (in Recolour, or under **Recolour Palettes** on the Data & Tools tab) lists every palette:

- **Your own palettes:** Edit, Copy or Delete.
- **Built-in palettes:** **Edit** changes the built-in palette itself and marks it "edited". **Reset** puts it back to the original. **Hide** takes it out of the Recolour list, and **Show hidden palettes** brings hidden ones back. **Copy** starts a palette of your own from it.

Palettes are saved with your collection, so every device has them.

### Other colours of a part

The palette button beside a colour in a build's parts list opens **Other colours**. It lists every colour the part is made in, with how many sets use it, and whether your drawers or collection already have it. Filter and sort the list, then pick a colour to switch the line; **Undo** reverses it. The colour picker described under MOC builds also shows which colours a part comes in.

## Parts master list and part photos

### Parts master list

The master list keeps one record for each part and colour. Every build, set, minifigure and drawer takes that part's description, element ID and photo from it. When an import or lookup finds better details, they're saved here and passed to every line that uses the part.

Open it with **Parts Master List** on the MOC Parts tab, or **Open Parts Master List** on the Data & Tools tab.

- **Search and filter** by part, colour or description. The **Find a part** button at the top of the app opens the same list. A search matches every word you type, in any order, and sizes work with or without spaces: "1 x 1 clip" or "1x1 clip" finds "Plate Special 1 x 1 with Clip". Filters pick out parts with no photo, no description, no element ID, or not refreshed recently, or one part type. **Exclude minifigures** hides figure parts.
- **Totals:** each part shows how many you have across the whole collection. **Where** breaks that down by drawer, build and set, and jumps to any of them.
- **Refetch** one part's details, element ID and photo from Rebrickable. This is much quicker than a full refetch when only a few parts need it.
- **Change a colour everywhere:** switch a part's colour on every line that uses it, in one step.
- **Check photos** compares each part's photos with Rebrickable's. It finds photos of the wrong part, element IDs that belong to another part or colour, and photos in the wrong colour. Lines with no element ID show the one photo saved for the part number, whatever its colour; when that photo is a different colour from the line, it offers to give the lines that colour's element ID (or Rebrickable's picture of the part in that colour). **Fix all** fixes everything listed; **Photo is right** / **Mine is right** keeps yours.

### Part types: Simple, Complex and Translucent

Each part has a type, shown as a small chip:

- **Simple:** plain plates, tiles, slopes and bricks.
- **Complex:** anything with a special shape, side features or a print. The app decides Simple or Complex from the part's name; tap the chip in the Parts Master List to change it.
- **Translucent:** a see-through colour. This depends on the colour, so a Trans-Clear 3023 is Translucent while a Red 3023 stays Simple.

To tag them, open **Translucent Parts** on the Data & Tools tab and click **Tag translucent parts**. It tags every part in a translucent colour (Trans-Clear, Trans-Red, Glitter Trans and so on) across your drawers, bags, builds, sets and parts list; run it again after adding new parts. To untag one, tap its Translucent chip in the Parts Master List; the tool then leaves it alone. **Remove all Translucent tags** undoes everything.

Every part-type filter (Most needed, the clean report, the shopping list, set reports and the Parts Master List) offers **All parts**, **Simple parts only**, **Complex parts only**, **Translucent parts only**, and **Simple & complex (no translucent)**.

### Part photos

Click any part's picture to open its photo window. There you can enter the element ID for that part and colour, even a retired one, so the photo is filed under it. You can also upload your own photo, or remove one you uploaded.

The **Images** sub-tab on Data & Tools manages photos in bulk:

- **Host images with your site** (recommended). **Generate download script** saves part images into your site's images/ folder, and the app uses them first. Re-run it after adding parts; it skips images you already have.
- **Automatically save part photos to my site** (under GitHub Connection on the Import tab) does the same in the background while the app is open, about one photo a second.
- **Cache in this browser** is the fallback. It stores images in this browser only, which holds about 5 to 10 MB. **Use a public image proxy** lets that caching work, but it means a third-party service sees which images you request.
- **Add images yourself:** upload image files named by element ID, for example 6269079.jpg.
- **Check for missing images** lists every part image your site doesn't have yet. **Export list (CSV)** downloads that list.
- **Clear all cached images** empties the browser cache.

The **Storage locations** list, also on the Images sub-tab, edits the locations offered for builds and sets.

## Data and tools

The **Data & Tools** tab (its **Import** sub-tab) holds the connections, imports and safety tools. Each is a section you click to open.

### One-time setup on each device

Each browser needs these entered once. They're saved only in that browser.

1. **GitHub Connection:** enter the repo, branch and a token, then click **Test connection**. Use a fine-grained token scoped to just this repository, with only "Contents: Read and write" permission. Create it at github.com under Settings, then Developer settings, then Fine-grained tokens. This is what lets the device save to your site.
2. **Rebrickable Connection:** paste a free API key from rebrickable.com/api. It powers parts searches, autofill, fetching sets, colour lists and the rarity checks in Recolour. Tick **Use public CORS proxy if direct fails** if lookups are blocked. **Clear saved catalog lookups** forgets remembered lookups if a part's details look out of date.

Keep your GitHub token private. Anyone with it can change your site's data.

### Saving, syncing and backups

- **Publish Whole Collection to Site:** your site's data file is the master copy. Changes save to it automatically a few seconds after you stop editing. **Save to site now** and **Reload from site** are for doing that by hand.
- **Data Sync Status:** **Check for differences** compares this browser with the site without changing anything. Then choose **Use the site's version** or **Use this browser's version**. Do this if you're not sure which device has your latest work.
- **Backups:** **Create backup now** saves a dated snapshot in your repo's data/backups/ folder; backups don't include images. **Show available backups** lists them to restore. Restoring replaces everything, so set a restore password to guard against doing it by accident.

### Imports

| Section | What it does |
| --- | --- |
| MOC Inventory Upload | Adds parts lists from CSV files to builds. Nothing is overwritten. Only Part Num, Quantity and MOC Name are required. |
| MOC On-Hand Update | Sets on-hand counts across all builds from a spreadsheet of what you own, such as a Rebrickable or BrickLink export. It overwrites matching on-hand numbers. |
| Official Set Parts Upload | Imports a set's or minifigure's parts CSV downloaded from Rebrickable. |
| Drawer Parts Upload | Replaces a drawer's contents from a CSV. |

Each has **Download CSV template** to show the expected columns.

### Repair and clean-up tools

- **Fill In Missing Part Details:** fills blank descriptions, element IDs, photos, and part numbers and colours (from element IDs) across builds, sets and drawers. **Check what's missing** first shows how much there is. **Refetch everything** replaces existing details with Rebrickable's current ones, not just blanks. **Pick individual parts…** limits it to chosen parts, and **Still incomplete (CSV)** lists what couldn't be filled.
- **Store Part Details Only in the Master List:** makes the site's data file much smaller by writing each part's details once. Open the site on every device you edit from first, so each shows **Up to date** in the device list.
- **Merge Part Numbers:** combines two part numbers for the same piece. The old number is switched to the new one everywhere, and duplicate lines are combined.
- **Undo a merge:** enter the same two numbers the same way round, then **Find the merge**. It uses your site's saved history to put each line back, keeping changes made since.
- **Recolour Palettes:** opens the palette manager (see Recolour and colour tools).

## Tips and troubleshooting

**Searching for several parts at once.** Any list with a search box takes several part numbers separated by commas, for example `3023, 3024, 15712`, and shows all of them. That covers the shopping list, the MOC Parts and set parts lists, the drawer parts table, Find a drawer, the Parts Master List, the bag's Search parts, the bag and pull logs, and the drawer reports. With a comma, each item has to match a whole part number or word, so 3023 won't also bring up 13023 or 3023b. Element IDs and drawer names work too.

**The mouse wheel doesn't change quantities.** Turning the scroll wheel over a number box scrolls the page instead of changing the number, so a quantity can't change by accident. Type the number, or use the arrow keys.

| Problem | What to do |
| --- | --- |
| A red "Something didn't load correctly … Script error." banner | Older versions showed this for errors from a browser extension or another website's script, which the browser won't describe. Since v2026.11.24.1 those are ignored, because they can't affect your data. If a red banner still appears, it names the real problem; send a screenshot. |
| Changes aren't reaching other devices | Check the GitHub Connection on this device (**Test connection**). Then use **Data Sync Status** to see which copy is newer. |
| A device shows old data | Refresh the page; the app loads from the site when it opens. If it still differs, use **Data Sync Status**. |
| Can't edit anything | The lock is on. Turn it off with the lock button. |
| "Rebrickable is busy" or lookups seem slow | Rebrickable allows about one request a second. The app sends one request at a time, at least 1.1 seconds apart, from every part of the app at once. If Rebrickable still refuses one, the app waits, tries again, and runs slower (one every 2.5 seconds) for a minute. Big jobs like Look up set counts take a little longer, but shouldn't trip the limit. |
| Rebrickable lookups fail | Check the key under **Rebrickable Connection**, and tick **Use public CORS proxy if direct fails**. For sets, the CSV upload always works. |
| A part shows the wrong picture | Click the picture to upload the right one or set its element ID. **Check photos** in the master list finds mismatches. |
| The same piece appears under two part numbers | Use **Merge Part Numbers**. If you merge by mistake, use **Undo a merge**. |
| A set's parts list looks out of date | Use **Re-fetch parts from Rebrickable** in its summary, or **Check sets against Rebrickable** for many sets. |
| Worried about a big change | Click **Create backup now** first. |

**Good habits**

- Set up drawers and groups before inventorying bags. The app can then match parts to drawers automatically.
- Give builds a Short-term or Long-term priority, so reports and shopping lists focus on what you'll build next.
- Use picks to print short, focused lists to take shopping.
- Make a backup before big imports, merges or the "mark all complete" tools.

## Editing this guide

The guide is a Markdown file, docs/user-guide.md, kept in your GitHub repository with the rest of the site. There are two ways to change it:

- **In the app:** on the **Help** tab, click **Edit guide**. Change the text on the left; the preview on the right updates as you type. Click **Save to site**. This needs the GitHub Connection on the device.
- **On GitHub:** open docs/user-guide.md in your repository, click the pencil icon, edit, and commit. The site picks up the change within a minute or two.

Markdown basics: `## Heading`, `### Smaller heading`, `**bold**`, `*italic*`, `- bullet`, `1. numbered step`, `[link text](https://example.com)`, and tables written with `|` between columns. Leave a blank line between paragraphs.


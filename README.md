# Reloading Tracker

Keep your components and loads together. Plan charge workups, log each batch with a lot number, print box labels, import chronograph readings, analyze targets, and see what each round costs.

![Workflow diagram: From the bench to the range.](./images/workflow.svg)

Use it in your browser or as a desktop app. It works as a load log and can replace your reloading spreadsheet.

### Get started

| Option | What you get |
|--------|--------------|
| **[Try it in your browser](https://fmalpartida.github.io/reloading-tracker/)** | No account or installation needed. |
| **[Download for desktop](https://github.com/fmalpartida/reloading-tracker/releases/latest)** | Get it for Windows, macOS, or Linux from GitHub Releases. |
| **[Browse earlier releases](https://github.com/fmalpartida/reloading-tracker/releases)** | Find older desktop versions and downloads. |

Both apps use the same export format. Use [import and export](#13-import--export) to move your data between them. The web app stores data in your browser and does not upload it.

If Reloading Tracker saves you time at the bench or helps replace a spreadsheet, you can [buy us a coffee with PayPal](https://paypal.me/pacomalpartida). It supports new features and bug fixes.

[![Support via PayPal](https://img.shields.io/badge/Donate-PayPal-0070ba?logo=paypal&logoColor=white)](https://paypal.me/pacomalpartida)

# User guide for version 2.22.0

### Highlights

One screen for each step of the [Recommended Workflow](#recommended-workflow), from the bench to the range:

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="#3-my-components"><img src="./images/highlight-components.png" alt="My Components library: powders grouped with price, stock on hand and lot for each"></a>
      <br><sub>STEP 1</sub><br><b>My Components.</b> Add your powders, primers, bullets and brass once, with what you paid and how much you have on hand.
    </td>
    <td width="50%" valign="top">
      <a href="#4-firearms-registry"><img src="./images/highlight-firearms.png" alt="Firearms tab: firearm cards grouped by caliber with rounds fired, barrel, twist and optic"></a>
      <br><sub>STEP 2 · OPTIONAL</sub><br><b>Firearms.</b> Keep each gun with its caliber, barrel, twist and optic, so every range session is tied to the right one.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="#21-adding-a-reload-entry"><img src="./images/highlight-ammo.png" alt="Load editor: ammo information form next to a live cost-per-round preview"></a>
      <br><sub>STEP 3</sub><br><b>My Ammo.</b> Build each load from your components. The live preview shows the cost per round as you type.
    </td>
    <td width="50%" valign="top">
      <a href="#25-charge-workup-load-development"><img src="./images/highlight-workup.png" alt="Charge Workup panel: charge ladder table with velocity and group size charted against charge"></a>
      <br><sub>STEP 4 · OPTIONAL</sub><br><b>Charge Workup.</b> Plan a charge ladder, press it, shoot it, and let the velocity and group curves show you the best charge.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="#5-reloading-journal"><img src="./images/highlight-journal.png" alt="Reloading Journal: lots with numbers, dates, loads, quantities and rounds remaining"></a>
      <br><sub>STEP 5</sub><br><b>Journal.</b> Log every pressing session. Each lot gets its own number, and rounds remaining stay up to date as you shoot.
    </td>
    <td width="50%" valign="top">
      <a href="#53-printing-a-lot-label"><img src="./images/highlight-label.png" alt="Print Ammo Labels dialog: label preview with lot, components and charge, and an Avery sheet layout"></a>
      <br><sub>STEP 6</sub><br><b>Lot Label.</b> Print a label for every box, filled in from the lot, so every box on your shelf traces back to it.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="#61-logging-a-range-session"><img src="./images/highlight-range-log.png" alt="New Range Session form: date, firearm, distance and lots fired from the Journal with velocity and group fields"></a>
      <br><sub>STEP 7</sub><br><b>Range Log.</b> Log the firearm, distance and lots you shot. Paste or import chronograph data and print a range report.
    </td>
    <td width="50%" valign="top">
      <a href="#71-target-analysis-sub-tab"><img src="./images/highlight-targets.png" alt="Target Analysis: two colour-coded groups marked on a target photo, with a statistics table"></a>
      <br><sub>STEP 8 · OPTIONAL</sub><br><b>Targets.</b> Mark the impacts on a target photo (or let the application do it for you) and get ES, mean radius, CEP50 and offsets right away.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="#8-performance"><img src="./images/highlight-performance.png" alt="Performance tab: summary tiles and every load ranked with bars for velocity, SD and group size"></a>
      <br><sub>STEP 9 · OPTIONAL</sub><br><b>Performance.</b> Compare every load you've fired side by side, and pick the one worth pressing again.
    </td>
    <td width="50%" valign="top">
      <a href="#9-cost-analysis-break-even"><img src="./images/highlight-cost.png" alt="Break-Even Analysis: cost and savings tiles above a cumulative cost chart comparing factory ammo with reloading"></a>
      <br><sub>STEP 10 · OPTIONAL</sub><br><b>Cost Tools.</b> See the cost per round, how much you've saved, and when reloading pays for your equipment.
    </td>
  </tr>
</table>

## ⚠️ IMPORTANT SAFETY DISCLAIMER ⚠️

> **Warning: Do not use the load data in this guide.**
>
> Any load recipe shown in this guide (powder charges, bullet weights, COALs, or any other reloading data) is for **illustration purposes only**. These values are **not safe for use** in actual reloading.
>
> Use reliable, published reloading data from powder makers, bullet makers, or established reloading manuals. Never copy load data from screenshots, examples, or guides like this one.
>
> Improper reloading can result in serious injury, death, or property damage.

---

## Table of Contents

1. [Overview](#1-overview)
   - [Recommended Workflow](#recommended-workflow)
   - [Tabs at a Glance](#tabs-at-a-glance)
2. [My Ammo](#2-my-ammo)
   - [Adding a Reload Entry](#21-adding-a-reload-entry)
   - [Adding a Factory Ammo Entry](#22-adding-a-factory-ammo-entry)
   - [Managing Entries](#23-managing-entries)
   - [Load Status](#load-status)
   - [Default Taxes & Fees](#24-default-taxes--fees)
   - [Charge Workup (Load Development)](#25-charge-workup-load-development)
   - [Shotshells](#26-shotshells)
3. [My Components](#3-my-components)
   - [Adding a Component](#31-adding-a-component)
   - [Managing Components](#32-managing-components)
   - [Linking Inventory to Loads](#33-linking-inventory-to-loads)
   - [Price History and Restock](#34-price-history-and-restock)
4. [Firearms Registry](#4-firearms-registry)
   - [Adding a Firearm Profile](#41-adding-a-firearm-profile)
   - [Managing Firearm Profiles](#42-managing-firearm-profiles)
   - [Filtering and Searching](#43-filtering-and-searching)
   - [Card and Table Views](#44-card-and-table-views)
   - [Firearm Datasheet](#45-firearm-datasheet)
   - [Maintenance Log](#46-maintenance-log)
   - [Firearm Log Report](#47-firearm-log-report)
5. [Reloading Journal](#5-reloading-journal)
   - [Logging a Session](#51-logging-a-session)
   - [Managing Journal Entries](#52-managing-journal-entries)
   - [Printing a Lot Label](#53-printing-a-lot-label)
   - [Journal Statistics](#54-journal-statistics)
   - [Printing the Reloading Log](#55-printing-the-reloading-log)
6. [Range Log](#6-range-log)
   - [Logging a Range Session](#61-logging-a-range-session)
   - [Managing Range Sessions](#62-managing-range-sessions)
   - [Starring Sessions](#63-starring-sessions)
   - [Range Log Statistics](#64-range-log-statistics)
   - [Field Sheet](#65-field-sheet)
   - [Scan Box](#66-scan-box)
7. [Targets](#7-targets)
   - [Target Analysis](#71-target-analysis-sub-tab)
     - [Creating a Target Record](#711-creating-a-target-record)
     - [Uploading and Calibrating the Image](#712-uploading-and-calibrating-the-image)
     - [Marking Impacts and Point of Aim](#713-marking-impacts-and-point-of-aim)
     - [Statistics Panel](#714-statistics-panel)
     - [Working with Groups](#715-working-with-groups)
     - [Aggregate View](#716-aggregate-view)
     - [Linking to a Range Session](#717-linking-to-a-range-session)
     - [Printing a Target](#718-printing-a-target)
     - [Aggregating Groups Across Targets](#719-aggregating-groups-across-targets)
   - [Target Generator](#72-target-generator-sub-tab)
     - [Creating a Target Sheet](#721-creating-a-target-sheet)
     - [Configuring Rings](#722-configuring-rings)
     - [Layout, Page Size, and Grid](#723-layout-page-size-and-grid)
     - [Annotations](#724-annotations)
     - [Managing Target Sheets](#725-managing-target-sheets)
     - [Printing a Target Sheet](#726-printing-a-target-sheet)
8. [Performance](#8-performance)
9. [Cost Analysis (Break-Even)](#9-cost-analysis-break-even)
   - [Load Selection](#91-load-selection)
   - [Equipment Costs](#92-equipment-costs)
   - [Reading the Chart & Stats](#93-reading-the-chart--stats)
10. [Cost Comparison](#10-cost-comparison)
11. [Guided Tour](#11-guided-tour)
12. [Settings & About](#12-settings--about)
13. [Import & Export](#13-import--export)
14. [Tips & Notes](#14-tips--notes)

---

## 1. Overview

### Recommended workflow

The steps work together: set up components, build and develop loads, press and label lots, log range sessions and targets, then compare results to decide what to press next.

![Workflow diagram: at the bench, My Components feed My Ammo, then the Journal and Lot Label; at the range, the Range Log feeds Targets and Performance, which point back to the next load to press. Charge Workup, Firearms and Cost Tools are optional side steps.](./images/workflow.svg)

Main app navigation.

![Reloading Tracker: main application and navigation tabs](./images/header-tabs.png)

**Step 1: Add components**

Open **My Components** and add the powders, primers, bullets, and brass you use. Enter what you paid for each. Add how much you have on hand if you want to track stock. See [My Components](#3-my-components).

Your loads use these components. When a price changes, update it here once. Every linked load updates too.

> For cost features, enter the price before tax and add the shipping you paid. Taxes are added in My Ammo (see [Default Taxes & Fees](#24-default-taxes--fees)), so adding them here would count them twice.

**Step 2 (optional): Add firearms**

Open **Firearms** and add each gun with its caliber, barrel, and optic. See [Firearms Registry](#4-firearms-registry). You can skip this step. If you type a new firearm in the Range Log, it is added with basic details that you can fill in later.

**Step 3: Define your loads**

In **My Ammo**, click **Add Ammo**. For a reload, pick each component from your list and enter the charge and COAL. For factory ammo, enter the box price and the rounds per box.

You can type a component instead of picking it. Picking is better: linked components update prices and stock and show the **Missing** badge.

If you use Cost Analysis or Cost Comparison, add at least one factory ammo entry. It gives your reloads a cost to compare against.

**Step 4 (optional): Work up a new load**

Set the load to **In Development**, then open **Charge Workup** from the ladder icon. Plan the charges, log what you press, and record range results. When you find the best charge, promote it to the load. You can also work up COAL or CBTO after the charge is settled. See [Charge Workup](#25-charge-workup-load-development).

**Step 5: Log what you press in the Journal**

Each time you press ammo, open the **Journal** and add an entry. Pick the load, date, and number of rounds. The app gives the lot a number.

Shortcut: in **My Ammo**, click **Log to Journal** (the journal icon) on a reload. The entry opens with that load already picked.

If the load uses linked components, click **Deduct from stock** to remove what you used from My Components.

Over time, the Journal records what you made, when, and how much. It also feeds Cost Analysis.

**Step 6: Print lot labels**

Click **Print** on the journal entry. The label opens with the lot number and quantity filled in. Print it and stick it on the ammo box.

**Step 7: Log your range session**

After a range trip, open the **Range Log** and add a session. Choose the firearm, date, distance, and lots you shot. Each lot has its own round count, charge, COAL, and notes.

From the **Journal**, click **Log to Range Log** on a lot. For factory ammo, use the target icon on its card in **My Ammo**.

For velocity, paste a shot string, or import it from a Garmin Xero, a Xero CSV or a ShotView Excel (.xlsx) export. The app calculates average, ES, and SD.

Click a session to open its range report. Star sessions with good results so you can find them when you choose what to reload next.

> **The bench-to-range loop.** The Journal tells you what you made. The Range Log tells you how each lot shot. Together they show which loads are worth pressing again.

**Step 8 (optional): Analyse your targets**

Open **Targets**. In **Target Analysis**, add a target photo, set the scale, and mark each shot. Review extreme spread, mean radius, and offset from your aim point. Link the target to its range session.

Before you go, you can design and print your own target sheets in **Target Generator**.

**Step 9 (optional): Find your best load**

Open **Performance** to compare every load you have fired. Filter by caliber, firearm, or type, or select the loads to compare. See [Performance](#8-performance).

For one load, click its name in My Ammo. Its data sheet shows its results by charge.

**Step 10 (optional): Review your costs**

Once you have journal entries, open **Cost Analysis** and switch to **Rounds** mode. Your journal rounds are added automatically. The chart shows your break-even point and savings.

Use **Cost Comparison** to see which load is cheapest, or whether a factory box would have cost less.

---

Log each session to keep a complete record of what you pressed and how it shot.

---

### Tabs at a glance

The top bar has eight main tabs:

| Tab | Purpose |
|-----|---------|
| **My Ammo** | Library of all your ammo entries: reloads and factory |
| **My Components** | Global catalog of reloading components: powders, primers, bullets, and brass, plus hulls, wads, shot, and slugs for shotshells |
| **Firearms** | Registry of your firearm profiles: type, caliber, action, barrel, and twist data, plus a photo, serial number, price, and mounted optic details |
| **Journal** | Log pressing sessions with auto-incrementing lot numbers, dates, quantities, and notes |
| **Range Log** | Record range sessions: firearm, distance, lots fired, round counts, performance notes |
| **Targets** | Two sub-tabs. **Target Analysis**: upload target photos, mark impacts, and measure groups. **Target Generator**: design and print target sheets. |
| **Performance** | Every load you have fired side by side, with bars for velocity SD, group size and mean radius |
| **Cost Tools** | Two sub-tabs. **Cost Analysis**: when reloading pays off after your equipment costs. **Cost Comparison**: side-by-side costs for the loads you pick. |

An **Editor** tab appears when you add or edit an ammo entry.

The top bar also has **About** and **Settings**. About shows the version and links to this guide, and starts the guided tour. Settings has display options such as theme, currency, and cost precision.

**Customizing the tab bar**

A **Customize Tabs** pencil button is next to the tabs. It lets you:

- Reorder tabs with their grip handles or up and down arrows.
- Hide tabs you do not use. At least one tab must stay visible.
- Select **Reset to Default** to restore the original order and visibility.

Your tab layout is saved automatically. A tab added in an update, such as **Performance**, appears next to where it sits by default, so your own order is kept.

![Reloading Tracker: main application and navigation tabs](./images/header-tabs.png)

![Reloading Tracker: Customizing tabs](./images/custom-tabs.png)

---

## 2. My Ammo

The **My Ammo** tab is your ammunition library. Reloads come first, then factory ammo, each sorted by name, A to Z. Each group's header has a **+** button to add an entry of that type. Inside each group, entries are split into **Handgun**, **Rifle**, and **Shotgun**, with anything else under **Uncategorized**.

![Screenshot: My Ammo tab showing reload and factory cards](./images/my-ammo.png)

### 2.1 Adding a Reload Entry

Click **Add Ammo** in the top-right corner, or the **+** button in the **Reloads** section header. The Editor opens with **Reload** already selected. Fill in these sections:

**Ammo Information**
- **Name**: identifies the cartridge. Required.
- **Load Type**: Reload or Factory.
- **Ammo Class**: Metallic Cartridge or Shotshell. Picking Shotshell switches the form to shotshell components, see [Shotshells](#26-shotshells).
- **Category**: groups the entry in My Ammo and narrows the caliber list to that category. Cartridges are **Handgun** or **Rifle**, and the category fills in from the caliber until you pick one yourself. Shotshells are always **Shotgun**.
- **Status**: the development state of the load. See [Load Status](#load-status) below.
- **Caliber**: the cartridge designation (e.g. *9mm Luger*, *.308 Win*). This is added when defining the bullet.
- **COAL**: cartridge overall length for this load. Printed on the lot label.
- **Notes**: optional free-text field for dates or any other reference.
- **Photo**: optional. Upload a photo of your rounds. iPhone HEIC photos are converted automatically. It shows as a thumbnail on the card and in table view (see [2.3](#23-managing-ammo-entries)). Click **Remove** to clear it.

**Powder**
- Powder name, measurement system (Imperial grains or Metric grams), price per lb/kg, and charge weight per round.

**Primers**
- Primer name, price, and the quantity that price covers (default 100).

**Bullets / Projectiles**
- Bullet description, weight, diameter, caliber, price, and quantity (default 100).
- The diameter is a number with an **in / mm** unit. Switching the unit converts the value. Picking a caliber fills in its usual diameter. Change it to match your bullet.

**Brass / Cases**
- Brass description, price, quantity, and how many times each case will be reloaded before replacement. The cost per round is divided by this reuse count.

**Stock**
- Rounds in hand come from the Journal. Each lot you press for this load adds rounds, and rounds you log against those lots in the Range Log are taken off. Archived lots don't count. The only field here is **Alert Below (rounds)**: when rounds in hand fall to or below this number, the stock pill turns orange.

**Sales Tax**
- The sales tax percentage applied to your total component cost.

A **Live Preview** panel on the right updates as you type. It shows the cost per round and totals for 50, 100, and 1000 rounds.

![Screenshot: Load editor: Reload Data form with live preview](./images/load-editor.png)

Click **Save Load** or **Update Load** when done. The entry shows up in My Ammo right away and is available in Cost Comparison and Cost Analysis.

### 2.2 Adding a Factory Ammo Entry

Click **Add Ammo** or the **+** button in the **Factory** section header. The Editor opens with **Factory Ammo** pre-selected. **Ammo Information** is the same as for reloads, including **Photo** (see [2.1](#21-adding-a-reload-entry)). The form then shows:

**Stock** *(optional)*
- Tracks how many rounds of this ammo you have left. Enter the boxes you bought in **Add Boxes** and click **Add**, or just save. Boxes add up in the **Lifetime total** below the field. To fix a mistake, enter a negative number and click **Add**. The total never goes below zero.
- **Alert Below**: optional. Pick **Boxes** or **Rounds** with the switch next to the label. When what's left reaches this number, the stock pill turns orange.
- Tracking starts the day you first add boxes. Rounds left = *Lifetime total × Rounds per Box*, minus the rounds of this ammo you log in the Range Log from that day on. Earlier sessions don't count, so start with the boxes on your shelf today. A session dated that same day does count.
- Ammo that tracked stock before 2.17.1 still counts every session, so its numbers stay the same.
- While stock is tracked, the **Live Preview** shows the boxes and rounds in hand, with a **Low** badge when you're below your alert. It updates as you type, before you save.
- To skip stock tracking for this ammo, leave **Add Boxes** empty. Stock stays hidden until you add at least one box.

**Base Factory Price**
- Price per box and rounds per box.
- Rounds per box starts at the usual box size: 50 for handgun, 20 for rifle, and 25 for shotshells. It follows the category you pick until you type your own number.

**Factory Taxes**
- Sales tax (%), State excise tax (%).

**Additional Fixed Cost**
- A flat fee spread over a number of rounds, useful for background check fees (e.g. $25 over 500 rounds = $0.05/rd extra) if applicable in your State.

![Screenshot: Load editor: Factory Ammo Data form](images/factory-ammo.png)

### 2.3 Managing Ammo Entries

Each card leads with what sets the load apart. The header shows the name and caliber. Below it, the top row shows the **Bullet** and its weight, the **Powder** and its charge, and the **COAL** or **CBTO**. Amounts are in bold. A smaller grey line under it lists the primer and brass, which are often the same across loads. Shotshells show the shot or slug instead of the bullet, and the wad on the grey line. Factory ammo shows the bullet and its shell specs.

A card without a photo shows a colored **caliber tag** in its place, for example *9mm* or *45 ACP*. Each caliber gets its own color, in the order your calibers first appear. Up to eight calibers never share a color. Every card also has a thin left edge in its caliber color, photo or not. To turn the edge off, use **Caliber Color Edge** in Settings.

The bottom line shows stock, the last time you used the load, and the cost per round. It might say *Shot 12 days ago* or *Pressed Mar 3*. This comes from your Journal and Range Log. A note appears as a short preview. Hover over it to read the full text.

On a card, the **⋯** button is always visible. The other action buttons appear when you hover over the card. In table view, they appear in the row:

| Button | Action |
|--------|--------|
| 📓 Log to Journal | Reloads only. Opens a short dialog to log a pressing session. See below. |
| 🎯 Log to Range Log | Factory ammo only. Opens a short dialog to log rounds fired. See below. |
| ✏️ Edit | Opens the entry in the Editor tab |
| 🖨 Print | For reloads, lets you print a label or the data sheet. Factory ammo opens its data sheet straight away. |
| ⋯ More | **Performance**, **Pin to top** (or **Unpin**), **Duplicate** (useful for variants of the same load), **Set to** another status, and **Delete**. |

**Logging from My Ammo**

Click 📓 **Log to Journal** on a reload to record a pressing session without leaving My Ammo. Enter the **Rounds pressed** and pick the **Brass** (or **Hull** for shotshells). The dialog shows the lot number it will use. The lot is dated today and appears in the Journal like any other.

Click 🎯 **Log to Range Log** on factory ammo to record rounds fired today. Enter the **Rounds fired**, then check the **Firearm** and **Distance**. Both start from the last session that used this ammo. The firearm list shows only firearms of the same caliber. If you track stock for it, the dialog shows how many rounds are left and won't log more.

The buttons don't appear on retired or draft ammo.

Delete asks you to confirm and names the load. If the load has Journal history, the dialog also offers **Retire instead**. This hides the load but keeps its history.

Click the **⌄** chevron at the right of the stock line to expand a card and see the full component cost breakdown and volume costs. Click the small arrow at the left of the **Reloads** or **Factory** header to collapse that whole section; the app remembers it.

**Finding ammo**

Use **Search** to find loads by name, caliber, type, or component name. Type several words to narrow the list. A load must match all of them. A number matches a whole number, so *124* won't find *1240*. Your search words are highlighted on cards and in the table.

The row under the page title holds the count and the **filter chips**. Click a chip to turn it on; click it again to turn it off. Each chip shows how many loads it matches.

| Chip | Shows |
|------|-------|
| **Low stock** | Ammo at or below its alert, or out of stock. Appears only when something needs pressing or buying. |
| **In stock** | Only ammo with rounds in hand. It hides used-up ammo, reloads with no Journal lots, and factory ammo with no boxes added. The app remembers it. |
| **Active**, **In Dev**, **Draft** | Ammo with that status. Turn on several to see any of them. A chip appears only when some ammo has that status. |
| **Has workup** | Ammo with a charge or seating workup, or in development. |

When the **Reloads** or **Factory** section holds more than one caliber, **caliber chips** appear in its header bar, each with a count. Click a caliber to show only that caliber; click it again, or **All**, to go back. Each section filters on its own: you can show only your 6.5 Creedmoor reloads and still see all factory ammo. All chips work together with search. If nothing is left to show, click **Clear Filters** to reset the search and all the chips.

**Pinned ammo**

Pick **Pin to top** in a load's **⋯** menu to keep it at the top of its section. A small pin shows before its name. Pinned ammo stays on top whatever the sort, in cards and in the table. Pick **Unpin** to put it back in order.

**Cards and table**

Switch between **Cards** and **Table** with the buttons next to the search box. Table view is denser and easier to scan when you have many entries. Long bullet, powder and primer names end in **…**; hover to see the full name. The action buttons stay at the right edge while the table scrolls sideways. In the table, rows without a photo show the caliber tag in the Photo column.

Both views start sorted by name, A to Z. In card view, the sort menu picks both the field and the direction, for example **Price: low to high**. **Recently used** puts the ammo you pressed or shot most recently first; ammo you never used goes last. In table view, click a column header to sort. Switching views goes back to A to Z.

**Stock display**

Ammo with stock tracking shows a **stock pill** on the card and a **Stock** column in table view. Factory ammo shows rounds and boxes left, for example *250 rds · 5 boxes* on a card or *250 rds (5 boxes)* in the table (see [2.2](#22-adding-a-factory-ammo-entry)). Reloads show rounds left in active Journal lots, for example *240 rds*. This matches the Journal's **Remaining** column (see [2.1](#21-adding-a-reload-entry)). Ammo without stock tracking shows a grey **Not tracked** pill.

On the card, the pill sits on the line under the recipe. Its color shows where you stand: **green** while you have stock, **orange** at or below your **Alert Below** threshold, and **red** at zero. Draft and retired ammo show zero in grey. The table view shows the same pill. Hover over it to see how the number is calculated.

![Screenshot: Expanded ammo card showing component breakdown](images/ammo-viewer.png)

**Missing components**

A reload shows an orange **⚠ Missing** badge next to the stock pill when a linked component can't cover even one round. For example, you're out of primers, or you have less powder than one charge. It also shows when a linked component was deleted from My Components; the tooltip marks it *(deleted)*. Hover over the badge to see which components. In table view, a small **⚠** sits next to the name instead.

Only components linked from My Components (see [3.3](#33-linking-inventory-to-loads)) are checked. Stock is checked only when **Stock on hand** is set. To clear a *(deleted)* warning, link the load to another component in the Editor.

![Screenshot: Component missing to build load badge.](./images/load-component-missing.png)

**Value on hand**

Each section header (**Reloads**, **Factory**) shows what your ammo on hand is worth: rounds left × cost per round. The **Total** at the right end of the filter row adds both sections. Retired loads never count. Search and the **Low stock** tag don't change the totals; a section's caliber filter does.

**Photo thumbnails**

Ammo with a photo (see [2.1](#21-adding-a-reload-entry)) shows it as a thumbnail on the card and in the table's Photo column. Hover over the thumbnail to see the ammo's name, caliber, weight, and cost per round, plus the price per box for factory ammo or the powder, charge and primer for a reload, just like firearm thumbnails (see [4.4](#44-card-and-table-views) and [4.5](#45-firearm-datasheet)).

![Screenshot: My Ammo card and table showing a factory ammo photo thumbnail](./images/ammo-photo-thumbnail.png)

![Screenshot: Ammo photo hover popup showing name, caliber, weight, price, and cost per round](./images/ammo-datasheet-popup.png)

**The printed Data Sheet**

Click the ammo's name on its card or table row to open its **Data Sheet**. You can also click the print button and choose **Data Sheet**. It sums up one load on a single page when it fits; with many sessions or Journal lots it prints at full size over several pages. It's in the same style as the range report (see [6.2](#62-managing-range-sessions)). The dialog shows it exactly as it prints. The **Binder** switch adds room for punched holes (see [6.2](#62-managing-range-sessions)).

- At the top: the ammo's photo on the left of its name, with the caliber, type and status below. The cost per round sits on the right.
- When you've shot it, a strip with rounds fired, average velocity with SD, and the best group.
- **Recipe** (or **Ammo** for factory) next to **Cost per round**: the parts of the cost and the price for 50, 100 and 1,000 rounds. A reload shows photos of its linked powder, primer, bullet and brass when they have one (see [3.3](#33-linking-inventory-to-loads)).
- **Performance**, once you've shot it. Factory ammo gets one row covering every session; a reload gets one row per charge, with average velocity, SD, ES, group, mean radius and 2σ radius, each with a bar like the Performance tab (see [8](#8-performance)). When a charge has several lots or groups, the row shows their average, with the min–max under each bar. Groups average in the highlighted unit. The current charge is in bold and highlighted. The best group and lowest SD are in blue.
- **Charge workup**, a chart of the ladder, when there's development data (see below).
- **Performance by COAL** (or **CBTO**) and a **Seating workup** chart, when the load has a seating ladder (see below).
- **Velocity & group by charge**, for a reload without a workup that you've fired at two or more charges: the same chart as the Charge Workup panel, from your Range Log lots.
- **Range sessions**, a **By lot** table and **Journal lots**, when printed from the Range Log statistics. With range sessions, the sheet is titled **Ammo Range Report**; opened elsewhere it's the **Ammo Datasheet**.

The options sit above the preview, as in the range report. The top row sets how the sheet reads: **Units** (Imperial or Metric, for velocity, groups and distances), **Highlight** (inches or MOA first, mm/cm or MIL in metric, shown when there's a group) and **Binder**. **Include**, below, picks what it shows: **Range sessions**, **By lot**, **Journal lots** and **Photos**. Range sessions, By lot and Journal lots start off, so the report stays short; tick them to add them. **Units** starts at your Settings choice. The app remembers all these choices for next time. A long sheet shrinks to fit one page when printed.

![Screenshot: Printed load data sheet showing the reload component photo strip in the Components section](./images/datasheet-component-photos.png)

### Load Status

Every ammo entry has a **status** that shows where it is in your development cycle. Draft, In Development and Retired cards show it as a tag on the top edge. The table shows it as a softly colored pill in the Status column. In Development rows are also tinted blue, and retired rows are dimmed.

| Status | Meaning |
|--------|---------|
| **Draft** | Entered for cost estimation only; not yet range-verified. Cards show a dashed border as a visual reminder. |
| **In Development** | Actively being worked up at the bench or range. Eligible for Journal logging. Unlocks the **Charge Ladder Setup** section in the Editor and the **Charge Workup** panel on the load card. |
| **Active** | Proven load, ready to press. Eligible for Journal logging. |
| **Retired** | Recipe superseded or no longer in use. Hidden from default views but preserved in all history and journal entries. |

**Changing the status**
- In card or table view: open the **⋯** menu and pick **Set to** a status.
- In the Editor: the Status field appears in the Ammo Information section next to the load type.

![Screenshot: Load Editor showing expanded load status](images/load-editor-status.png) 

**Retired loads**
Retired entries are hidden by default. When a section has retired entries, a **"N retired"** link appears in its header bar. Click it to show them; click **"hide retired"** to hide them again. If every load is retired, the page says so and offers a button to show them.

![Screenshot: Ammo card showing expanded load status](images/load-card-status.png)

> **Status changes never affect the Journal or Range Log.** A retired load keeps its full history; it's only hidden from the library.

### 2.5 Charge Workup (Load Development)

The **Charge Workup** panel is the built-in load development workflow. Plan a charge ladder, log pressing sessions from the panel, record velocity and group size for each step, and promote the winning charge to your load. Then tune the seating depth the same way.

#### Setting up a charge ladder

A reload that is **In Development** shows a **ladder icon (⟑)** on its card and in the table's action column. You can start the ladder from the panel or from the Editor.

**From the panel**

1. Click the ladder icon. With no ladder yet, the panel offers **Start charge ladder** and **Start seating ladder**.
2. Click **Start charge ladder**. Fill in **Lowest**, **Highest**, **Step** and **Rds/step**. They start two steps either side of the current charge.
3. Click **Start ladder**.

**From the Editor**

1. Create or edit a reload entry and set **Status** to **In Development**.
2. A **Charge Ladder Setup** section appears at the bottom of the Editor form. Fill in:

| Field | Description |
|-------|-------------|
| **Min charge** | Starting charge in your ladder (e.g. 38.0 gr) |
| **Max charge** | Upper bound of the ladder (e.g. 42.0 gr) |
| **Step size** | Increment between each step (e.g. 0.5 gr) |
| **Rounds per step** | How many rounds to press at each charge weight (e.g. 20) |

3. Save the load.

![Screenshot: load card showing the ladder workup icon in the action buttons](./images/workup-ladder-icon.png)

A dot on the ladder icon shows the seating workup: **orange** while it or a charge retune is open, **green** once it's done.

#### The Charge Workup panel

Click the ladder icon to open the **Charge Workup** panel. It contains three main areas:

**Load info bar**

Shows the load name, caliber, and ladder range (e.g. *38.0–42.0 gr · step 0.5 gr · 20 rds/step*). While the load is In Development, a pencil button lets you edit the min, max, step, and rounds right in the bar. A promoted charge shows a green *Promoted: X gr* badge.

**Charge ladder table**

Each ladder step is a row, whether it's still planned or already fired.

| Column | Description |
|--------|-------------|
| ☐ | Checkbox to include this charge in the next batch log |
| **Charge** | The charge weight; a ✓ badge marks the promoted charge |
| **Lot(s)** | Lot number chips for each journal entry at this charge |
| **Qty** | Total rounds pressed at this charge |
| **Sessions** | Number of range sessions that include these lots |
| **Avg fps** | Average muzzle velocity across all sessions for this charge |
| **Avg SD** | Average standard deviation |
| **Best Group** | Best (smallest) group size recorded at this charge |
| **Promote** | Promotes this charge as the final load. Shown when the charge has data and the load is In Development. |

Rows with data are lightly tinted. The promoted row is green.

To drop a charge you haven't loaded yet, click its 🗑 **Remove charge** button. The button only shows on charges with no lots, while the load is In Development. Charges you've already loaded stay, because their lots live in the Journal.

![Screenshot: Charge Workup panel, charge ladder table with planned and fired rows, promoted row highlighted](./images/workup-panel-table.png)

**Logging entries from the workup panel**

Charges you haven't loaded yet are checked. Charges that already have a lot start unchecked; check one to press another lot. Uncheck any you won't press this time, then click **Log N Entries**. The app creates one Journal entry per checked charge, dated today, using the rounds per step and the current lot numbers of the load's linked components.

> You can also add a **one-off charge** outside the ladder: type it in the *Add charge* field below the table and click **Add**. The new row is checked for the next batch log; no journal entry is written yet.

**Performance chart**

Once at least two steps have results in the Range Log, a chart appears below the table:

- **Avg fps** (grey line, left axis): average velocity per charge. The axis fits the readings.
- **Lot fps** (pale grey dots): the velocity of each lot.
- **Best group** (blue line, right axis): the best group at each charge. Lower is tighter.
- **Lot group** (pale blue dots): each lot's group size. A lot with several targets gets one dot per target.
- A dashed line marks the load's **current** charge.

On the printed data sheet, dashed lines show the slowest and fastest shot at each charge, with the band between them shaded. A charge on its own shows them as a small range bar. They need a shot string. Charges sit on a true scale, so uneven gaps show. A charge needs a velocity in the Range Log to show on the speed line; with no velocities at all, only the group line is drawn. Hover over a point to see its value, or over a dot to see which lot it belongs to. The printed data sheet uses the same chart.

![Screenshot: Charge Workup panel, performance chart showing velocity and group curves with individual lot markers](./images/workup-panel-chart.png)

#### Promoting a charge

When the data shows a clear node (a charge with low velocity SD and small groups), click **Promote** on that row and confirm.

Promoting a charge:
- Sets the load's **powder charge** to the promoted value.
- Changes the load's status to **Active**.
- **Stars** all Journal entries for the promoted charge so they are easy to find in the Journal and Range Log.
- **Removes the star** from entries promoted for a previous charge.

The load is now an active recipe, and the panel switches to a history view of the full development record.

#### Starting a new development cycle

To refine the load further, open the workup panel and use the **In Dev / Active** toggle in the footer. The load goes back to In Development and keeps all its data. You can then change the ladder, add steps, or press more lots.

![Screenshot: Charge Workup panel footer, status toggle and Log Entries button](./images/workup-panel-footer.png)

#### Seating depth workup (COAL or CBTO)

Once the charge is settled, tune the seating depth with a seating ladder. It follows the load: it uses **CBTO** when the load has one, and **COAL** otherwise.

The charge must be settled first. If the load has a charge ladder, promote a charge before you start. Without a charge ladder, the load's charge is used.

1. Open the workup panel and click **Start seating ladder**.
2. Fill in **Longest**, **Shortest**, **Step**, **Unit** (mm or in) and **Rds/step**. Longest starts at the load's current length.
3. Click **Start ladder**.

> **Shorter seating raises pressure.** Start long, work down, and stay within your load data.

Every lot from the seating ladder is pressed at the settled charge. The charge stays the same even if you change the recipe later.

The seating ladder works like the charge ladder. Log lots, add or remove values, record range results, and read the chart. Click **Promote** on the best length. It becomes the load's COAL or CBTO, the load becomes **Active**, and its lots are starred.

When a load has both ladders, use the **Charge** and **Seating** switch at the top of the panel to move between them.

#### Retuning the charge after seating

A new seating depth can change the velocity. After you promote a seating value, the panel shows **Retune charge**.

1. Click **Retune charge**.
2. Fill in the ladder. It starts two steps either side of the current charge.
3. Click **Start ladder**.

The retune ladder runs at the promoted seating depth. It shows *at COAL 29.4mm* (or CBTO) in its range. Only lots pressed at that length count in the table and chart. Lots from earlier depths stay in the Journal and the Range Log.

The retune replaces the earlier charge ladder in the panel. The load goes back to **In Development** until you promote a charge.

![Screenshot: Charge Workup panel in Seating mode, COAL ladder table with the Charge and Seating switch and the Retune charge strip](./images/workup-seating-panel.png)

#### Workup data in the printed data sheet

When you print a load's **Data Sheet** from My Ammo, it includes the Charge Workup card if there's development data: the ladder summary and the chart. The figures for each charge are in the **Performance** card above it. In the preview, hover over a charge on the chart to see its figures. The chart uses the sheet's **Units**.

Until you promote a charge, the recipe's Powder line shows the current charge and the workup range, for example *Win. 231 · 4.3 gr · workup 4–4.4 gr*.

With a seating ladder, the sheet adds a **Performance by COAL** (or **CBTO**) card and a **Seating workup** chart. Until you promote a length, the COAL or CBTO line shows the seating range, for example *29.6mm · workup 29.2–29.6 mm*.

![Screenshot: Printed load data sheet, Charge Workup section with charge table and performance chart](./images/workup-datasheet-print.png)

---

### 2.4 Default Taxes & Fees

The default taxes are the tax values filled in on every new entry. The **Taxes** button in the filter row of My Ammo shows the reload (**R**) and factory (**F**) rates. Hover over it to see them all. Click it to open the editor below it. Click **Done**, press Escape, or click anywhere else to close it.

- **Reload**: sales tax percentage applied to reload component costs.
- **Factory**: sales tax %, excise tax %, fixed fee amount, and the number of rounds that fee covers.

Click **Apply to All** to apply the current defaults to every existing entry. You'll be asked to confirm, with the number of loads it will change.

![Screenshot: Default Taxes panel](images/default-taxes.png)

To reset a single entry, use the **Reset to defaults** link in the Editor.

### 2.6 Shotshells

Set **Ammo Class** to **Shotshell** for shotgun reloads or factory shells. The **Caliber** field changes to **Gauge** (*12 ga*, *20 ga*, *.410 bore*, and so on). You can also enter **Shell Length** (for example *2-3/4"* or *70 mm*) and **Projectile** (**Shot**, **Buckshot**, or **Slug**).

**Reloaded shotshells**

The reload form swaps the cartridge sections for shotshell ones:

- **Powder** and **Primers** work exactly as for metallic loads.
- **Shot / Buckshot**: description, material (lead, plated lead, steel, bismuth, tungsten), shot size, pellet count for buckshot, price per lb or kg, and the **Payload** per shell. Payload is in ounces (Imperial) or grams (Metric), matching US and European manuals.
- **Slug**: description, weight in grains, price, and the quantity that price covers.
- **Wads**: description, type (plastic, fiber, custom), price, and the quantity that price covers.
- **Hulls**: replaces Brass / Cases, with the same price, quantity, and times-reloaded fields.
- **Crimp** and **Published Velocity** are optional recipe notes. COAL, CBTO, and the Charge Ladder don't apply to shotshells and are hidden.

Hulls, wads, shot, and slugs can be picked from My Components like any other component (see [3.3](#33-linking-inventory-to-loads)). Hulls, wads, and slugs saved with a gauge only appear for loads of that gauge. The cost breakdown lists the shot, wad, and hull cost per shell.

**Factory shotshells**

Factory entries take the same gauge, shell length, and projectile, plus optional payload, shot material and size, pellet count, slug weight, **Dram Equivalent**, and **Velocity**. Pricing, taxes, and stock work as for any factory ammo (see [2.2](#22-adding-a-factory-ammo-entry)).

> Shotshell recipes are tested as an exact combination of hull, primer, powder, wad, and payload. Don't swap any one of them without published data for the new combination.

---

## 3. My Components

**My Components** is your catalog of reloading components. Define each component once, then pick it from a list when you edit a reload, instead of retyping names and prices. When a price changes, update it here and every linked load updates. Log each purchase with **Restock** to keep a price history (see [3.4](#34-price-history-and-restock)).

![Screenshot: My Components tab showing grouped components with filter tags](./images/my-inventory.png)

There are eight component types: **Powder**, **Primer**, **Bullet**, and **Brass** for cartridges, plus **Hull**, **Wad**, **Shot**, and **Slug** for shotshells. Each type has its own section, with a colored edge that matches its icon.

The row under the page title shows the count, the **filter tags** and the grand total. Filter tags narrow the list to one type. Click a tag to filter; click it again to clear. When anything is at or below its alert, or out of stock, a **Low stock** tag appears too. Click it to see only what you need to buy.

![Screenshot: My Components: filter tags and grouped sections](./images/inventory-filter-tags.png)

Use the **Search** box to find components by name or notes. The words you typed are highlighted on the cards and in the table.

The **Bullets**, **Brass**, and **Hulls** sections get **caliber chips** in their header bar (gauges for hulls) once they hold more than one caliber. Each chip shows a count. Click a caliber to show only that caliber; click it again, or **All**, to go back. Each section filters on its own, and its cash total follows the selected caliber.

Bullets, brass and hulls without a photo show a colored **caliber tag** in place of the type icon, in the same color as your ammo of that caliber. Their cards also get a thin left edge in that color. To turn the edge off, use **Caliber Color Edge** in Settings.

Like My Ammo, My Components has **Cards** and **Table** views. Click the small arrow at the left of a section header to collapse it; the app remembers it.

### 3.1 Adding a Component

Click **Add Component** in the top-right corner, or the small **+** in a section header to start with that type selected.

The form has labeled sections: **Specs** for bullets, wads, shot and slugs, **Basics** for brass and hulls, and **Consistency & Fit** and **Annealing** for brass. Every type ends with **Pricing**, **Stock**, **Notes** and **Price History**, in that order.

**Component Type**  
Pick one of the eight types at the top of the form. The type can't be changed after saving; to use a different type, create a new component and delete the old one.

**Name / Description** *(required)*  
A descriptive label, e.g. *Titegroup*, *CCI 500 Small Pistol*, *124gr FMJ RN*, *Mixed once-fired 9mm*.

**Photo** *(optional)*  
Upload a photo of the component. iPhone HEIC photos are converted automatically. The photo is resized for storage and shown as a thumbnail on the card or in the table's Photo column (see [3.2](#32-managing-components)). Click **Remove** to clear it.

**Price** *(required)*  
What you paid, before tax and with shipping added. Taxes are applied in My Ammo, so don't include them here. For powder and shot, this is the price per pound (Imperial) or per kilogram (Metric). For everything else, it's the total price for the quantity below. Once the component has a price history, this field and the quantity follow the newest purchase (see [3.4](#34-price-history-and-restock)).

**Quantity / Weight** *(required)*  
- *Powder, Shot*: the weight the price covers (lb or kg). A 1 lb jug at $28.99 and a 4 lb jug at $89.99 both work out to the right price per pound in a load.
- *Primer, Bullet, Brass, Hull, Wad, Slug*: the number of units the price covers (e.g. 100 primers for $15.99).

**Measurement System** *(powder and shot)*  
Select **Imperial (lb)** or **Metric (kg)**. Loads linked to this component use the same system.

**Shotshell specs** *(optional)*  
- *Hull*: **Gauge**, **Shell Length**, and **Times Reloaded** (required, same as brass).
- *Wad*: **Gauge** and **Wad Type**.
- *Shot*: **Material** and **Shot Size**.
- *Slug*: **Gauge** and **Weight (grains)**.

A hull, wad, or slug with a gauge set only appears in the Editor for loads of that gauge.

**OAL (Overall Length)** *(bullet only, optional)*  
The bullet's overall length, with an **in** / **mm** unit next to it. The unit starts at your Imperial/Metric setting. Switching it converts the number, e.g. *1.169 in* becomes *29.6926 mm*.

**OAL and Case Capacity** *(brass only, optional)*  
- **OAL (Overall Length)**: the case length, with an **in** / **mm** unit. Switching the unit converts the number, as for bullets.
- **Case Capacity (water)**: how much water the case holds, in **gr** or **g**. Switching the unit converts the number, e.g. *56.2 gr* becomes *3.642 g*.

**Times Reloaded** *(brass only)*  
How many times each case can be reloaded before you replace it. The brass cost is spread across that many rounds.

**Consistency & Fit** *(brass only, optional)*  
Fields for precision reloading, where case-to-case consistency matters:
- **Case Weight (gr)**: average case weight, useful for checking a lot's consistency or comparing a new batch.
- **Weighed Cases (gr)**: type or paste the weight of each case you weighed, separated by spaces or commas. The form shows the count, average, lightest to heaviest, spread and SD as you type, and the average fills **Case Weight**.
- **Dedicated Firearm**: pick one of your firearms. Use it when brass is fire-formed to one chamber (common with tight-neck or custom chambers) and shouldn't be mixed with brass for another rifle in the same caliber.
- **Shoulder Bump**: the shoulder bump you aim for when full-length sizing this brass, e.g. *0.002*. It has the same **in** / **mm** unit as OAL, and switching converts the number.

**Annealing** *(brass only, optional)*  
- **Annealer**: the machine or method used, e.g. *AMP Press*, *torch*.
- **Annealer Settings**: free text for your process, e.g. *PID 4, 5.5s dwell*.

**Stock on hand** *(optional)*  
How much you have now. The unit depends on the type:
- *Powder, Shot*: weight in lb or kg (matching the measurement system you selected)
- *Primer, Bullet, Brass, Hull, Wad, Slug*: individual count

Leave it blank to skip stock tracking. The card and table then show a grey **Not tracked** pill. Only components with stock set can be deducted from the Journal.

**Alert below** *(optional)*  
A low-stock threshold, in the same unit as **Stock on hand**. At or below it, the stock pill turns orange. It's only a reminder; nothing is blocked.

**Lot #** *(optional)*  
The manufacturer's lot code for the batch you have on hand, e.g. *VG-2291*. New Journal entries record it automatically (see [5.1](#51-logging-a-session)), so update it when you open a new jug of powder or box of primers.

**Notes**  
Optional free text for suppliers or any other reference. Press Return to start a new line.

**Price History** *(optional)*  
Your past purchases of this component. Add old ones here to backfill the history. See [3.4](#34-price-history-and-restock).

Click **Save**. The card appears in its section right away.

![Screenshot: Add/Edit component form panel](./images/inventory-add-form.png)

Each component card shows:
- The photo (or type icon) and name, with a one-line spec summary under the name, e.g. *124 gr · .355 · 9mm Luger · OAL 1.169 in* for a bullet, or *9mm Luger · 5× reloads* for brass
- **Stock**: a pill, if you track stock. It's **green** while you have stock, **orange** at or below your alert, and **red** at zero, the same as My Ammo. Powder and shot show the decimals set in **Decimal Places** in Settings (two to start); hover over the pill for the exact amount and your alert level.
- **Value on hand**: what that stock is worth, next to the pill. With a price history, it uses the average cost.
- **Stock bar**: shown when you set an alert. The bar is your stock and the tick is your alert, on the same scale. With plenty in stock, the bar is full and the tick sits near the start. When stock drops below four times your alert, the tick stays a quarter of the way along and the bar shrinks toward it.
- **Price**: the cost per unit (e.g. *$22.50/lb*, or *$0.16 ea* for a primer). Prices per pound or kilo always show two decimals. The form keeps the price and quantity you entered; the card and table show only the per-unit cost.
- **Avg Cost**: the average price you paid per unit, shown once the component has a price history. See [3.4](#34-price-history-and-restock).
- **Lot**: the lot number on hand, shown only when one has been entered.
- **Journalled** and **Deducted**: how much the Journal has used. See below.
- Notes (if any), as a one-line preview at the bottom. Hover over a long or multi-line note to read it all.

Brass with **Consistency & Fit** or **Annealing** data shows a **Details** entry with an icon for each: a ruler for Consistency & Fit, a flame for Annealing. Hover over an icon to see the details.

![Screenshot: Inventory card showing price and per-unit fields](./images/inventory-card.png)

### 3.2 Managing Components

Click a card to edit it. On a card, the **⋯** button is always there. The other action buttons appear when you hover over the card. In table view they're all in the row. These are the actions:

| Button | Action |
|--------|--------|
| 🛍️ Restock | Logs a new purchase, and can add it to stock. Not shown on archived components. See [3.4](#34-price-history-and-restock). |
| ✏️ Edit | Opens the component for editing. The type can't be changed. |
| 📦 Archive | Retires the component without deleting it. Becomes **Restore** on an archived component. See below. |
| ⋯ More | **Duplicate** makes a copy with *(copy)* added to the name, handy when a component comes in several package sizes. The copy starts with an empty price history. **Delete** removes it for good; linked loads keep their last values but are no longer linked. |

![Screenshot: Inventory card action buttons](./images/inventory-card-actions.png)

**Archive a component**

When you stop using a component, such as a powder you won't buy again, archive it instead of deleting it. You'll be asked to confirm. Archived components are hidden from the list, left out of the cash totals, and no longer offered in the Editor's inventory lists or the Journal's brass and hull lists. Loads already linked to one stay linked.

When anything is archived, the count at the start of the filter row ends with an **"N archived hidden"** link, and each section header shows **"N archived"**. Click either to show archived components, and click **hide archived** to hide them again. Archived cards are dimmed and tagged **ARCHIVED**; table rows get a red edge and an **Archived** tag. Click **Restore** to make one active again.

![Screenshot: Archived components, showing archived component tag and link to hide them at the top.](./images/archived-components.png)

In **Table view**, the **Stock** column shows the same colored pill, with its unit (*primers*, *rounds*, *cases*, *hulls*, *wads*, *slugs*, *lb*, or *kg*), or **Not tracked** if not set. The **Level** column shows the same stock bar as the card, for components with an alert set. Hover over it for the amount and your alert. The **Used** column shows the Journal usage: the journalled amount on top, the deducted part under it.

**Journal usage**

Each component shows how much of it your Journal lots have used:
- **Journalled**: everything pressed with it, across all Journal lots.
- **Deducted**: the part of that you took out of stock with the Journal's stock button (see [5.2](#52-managing-journal-entries)).

Amounts use the component's stock unit: primers, rounds, cases, lb or kg. Hover over the Journalled figure to see how many lots it covers. A lot counts toward the components its load links to, and an overridden brass counts toward that brass. Archived components keep their figures, so you can see how much of an old lot you used. Components no lot has used show nothing. The **Lot #** column shows the lot number, or a dash.

For brass, an **Info** column holds the same Consistency & Fit and Annealing icons as the cards.

**Sort components**

In **Card view**, the sort menu orders components by name, price, or stock, in either direction (for example **Stock: low to high**), or **None** (the order you added them). It starts on **Name: A–Z**.

In **Table view**, click the **Name**, **Price**, or **Stock** column header instead. The table starts sorted by name, A to Z. Each click cycles through ascending, descending, and no sort. Switching views goes back to A to Z.

**Photo thumbnails**

Components with a photo (see [3.1](#31-adding-a-component)) show it as a thumbnail in place of the type icon on the card, or in the table's Photo column. Components without a photo show their type icon there instead, or the caliber tag for bullets, brass and hulls. Hover over the thumbnail or icon, or tab to it and press Enter, to see the name, type, price, average cost (with a price history), stock, lot number, and key specs.

For brass, the popup also shows the OAL, case capacity, annealer and its settings. With two or more weighed cases, it shows the weight range, spread and SD.

![Screenshot: My Components card and table showing a photo thumbnail and hover popup](./images/inventory-photo-popup.png)

**Cash-in-hand totals**

Each section header shows the total value of that section's stock: the sum of each card's value on hand (stock × price per unit, or × average cost for components with a price history). A grand total sits at the top of the page. Archived components never count. Search and filter tags don't change the totals, but a section's caliber filter does: pick .308 Win in Bullets and you see only the value of your .308 Win bullets, and the grand total follows.

### 3.3 Linking Inventory to Loads

When you create or edit a reload in the **Editor**, each component section (Powder, Primers, Bullets, Brass, and for shotshells Shot, Slug, Wads, Hulls) has a **Select from inventory** dropdown. Pick an item and its fields fill in, and a **linked badge** appears. Bullets and brass show their caliber and hulls their gauge, so similar names are easy to tell apart.

![Screenshot: Load editor with inventory dropdown and linked badge](./images/inventory-link-badge.png)

**What the linked badge means:**  
A small inventory icon means the component values come from My Components. If you edit a value in that section, the link is removed. The load keeps its own copy of the value.

You can also click the **×** on the badge to unlink without editing anything.

**Auto-update behaviour:**  
When you change a component in My Components, such as a new powder price, every reload still linked to it recalculates right away.

For a component with a price history, linked reloads use the **average cost** instead of the current price. See [3.4](#34-price-history-and-restock). When you open such a load in the Editor, its prices show rounded to the cent; the load keeps the exact average.

> **Tracking cost changes across batches.** Each journal entry locks in its cost per round when you log it, using the prices at that moment (see [5.2](#52-managing-journal-entries)). Changing a price later doesn't change what past lots cost.
>
> You can still duplicate a load and link the copy to a different inventory item if you want two recipes side by side, for example to compare batches in Cost Analysis. You don't need to do it just to keep old costs accurate.

**Inventory badge in My Ammo:**  
In My Ammo's expanded card, components linked to My Components show a small inventory icon next to their name.

![Screenshot: Expanded ammo card showing inventory link badges on components](./images/inventory-badge-card.png)

### 3.4 Price History and Restock

Each component can keep a list of your purchases: when you bought it, what you paid, and how much. The app uses it to work out the average price you paid and to show how the price has changed.

When you add a new component with a price, its price, quantity and lot becomes its first purchase, dated today. Later restocks are added after it, so the first price is kept. Components added before 2.22.0 start with an empty history; backfill it as described below.

**Restock: log a new purchase**

Click 🛍️ **Restock** on a card or table row. The **Restock** dialog opens with these fields:

| Field | Description |
|-------|-------------|
| **Date** *(required)* | The purchase date, up to today. Starts at today. |
| **Vendor** | Optional. Where you bought it, e.g. *Midway*. |
| **Price Paid ($)** *(required)* | The total you paid for the quantity. The hint under it shows the price per unit as you type. |
| **Quantity** or **Weight** *(required)* | How much you bought. Powder and shot use lb or kg, the component's measurement system. Everything else is a count. It starts at the component's usual pack size. |
| **Lot #** | Optional. The manufacturer's lot code. |
| **Notes** | Optional, e.g. *sale, hazmat fee incl.* |

The **Add … to stock** switch adds the quantity to **Stock on hand**, e.g. *Add 1,000 primers to stock*. It's on when the component tracks stock. Turn it on for a component that doesn't, and stock tracking starts at that quantity.

Click **Restock** to save. If it's your newest purchase by date:
- the component's **Price** and quantity change to what you just paid
- a **Lot #** you entered becomes the component's lot

![Screenshot: Restock dialog for a primer, with Date, Vendor, Price Paid, Quantity, Lot # and the Add to stock switch on](./images/restock-dialog.png)

**Backfill and edit past purchases**

Open the component and scroll to **Price History**, after **Notes**. Click **Add Past Purchase** to enter an old purchase. It has the same fields as Restock, without the stock switch, so it never changes your stock.

The section shows:
- **Average**: the average price per unit over all purchases, e.g. *Average $0.08 ea over 4 purchases*. Ammo costs use it.
- A small trend line of the price per unit, once there are three or more purchases.
- A table of purchases, newest first: **Date**, **Paid**, **Qty** (or **Weight**), **Per Unit**, and **Vendor · Lot**. Hover over the Vendor · Lot cell to read the notes.

Use the pencil to edit a purchase and the bin to delete it. After any change, **Price** and the quantity in **Pricing** follow the newest purchase. Changes are saved when you click **Update**; **Cancel** throws them away.

![Screenshot: Edit Component dialog scrolled to the Price History section, with four purchases, the average and the trend line](./images/price-history-editor.png)

**How the average works**

The average is weighted by how much you bought: the total you paid, divided by the total quantity. For example, 100 primers for $10 and 900 for $72 make $82 for 1,000 primers, or $0.082 each. A big purchase counts more than a small one.

Powder and shot bought in the other unit are converted, so a 1 kg purchase counts correctly for a component priced per lb.

**Where the average is used**

- **Ammo costs**: every reload linked to the component uses the average cost per unit. That covers My Ammo, new Journal lots, Cost Tools and Performance. A component with no purchases logged uses its current price.
- **Value on hand** on the card, and the section and grand totals.
- **Journal lots** keep the cost they were logged with. A new purchase only changes the cost of lots you log from then on.

**On the card**

The **Avg Cost** entry shows the average per unit and the change from your first purchase to your latest, e.g. *$0.07 ea ▲ 138%*. A rise is red and a drop is green. Hover over it to see the number of purchases, the exact change since the first purchase date, and your three most recent purchases with their price per unit and vendor.

![Screenshot: Component card showing the Avg Cost spec with its trend and tooltip](./images/inventory-avg-cost.png)

---

## 4. Firearms Registry

The **Firearms** tab is your catalog of the firearms you own and shoot. Every firearm here appears in the Range Log's firearm list, so your sessions stay tied to a known gun instead of a typed name. A profile holds the details that matter for load development (caliber, action, barrel length, and twist rate), plus a photo, serial number, price, and the mounted optic. It also tracks barrel life, cleaning and the recoil spring from the rounds you log in the Range Log, keeps a maintenance log, and prints a **Firearm Log** report.

![Screenshot: Firearms tab showing firearm profiles in card view, grouped by caliber, with caliber filter chips](./images/firearms-overview.png)

### 4.1 Adding a Firearm Profile

Click **Add Firearm** in the top-right corner. The dialog has two tabs: **Firearm**, with the details below, and **Maintenance** (see [Maintenance tab](#maintenance-tab)). The tabs stay at the top while the form scrolls. If you don't track maintenance, you can ignore the second tab.

The **Firearm** tab has a **Firearm** section and an optional **Optics** section.

**Firearm**

| Field | Required | Description |
|-------|----------|-------------|
| **Name** | Yes | A name for the firearm, e.g. *Remington 700 SPS*, *Glock 17 Gen 5*. |
| **Caliber** | No | The cartridge it's chambered in, e.g. *.308 Win*, *9mm Luger*, *12 ga*. The list follows the Firearm Type. Used for grouping and the caliber filter chips. |
| **Firearm Type** | No | Broad category: **Rifle**, **Handgun**, **Shotgun**, or **Other**. |
| **Action Type** | No | Operating mechanism: **Bolt**, **Semi-Auto**, **Lever**, **Pump**, **Single Shot**, **Revolver**, or **Other**. |
| **Barrel Length** | No | Free text, e.g. *24 in*, *16.5"*. |
| **Twist Rate** | No | e.g. *1:10*, *1:8*. Matters for bullet stability. |
| **Serial Number** | No | For your own records. |
| **Price** | No | What you paid for the firearm. |
| **Photo** | No | Upload a photo (iPhone HEIC photos are converted automatically). It's shown as a thumbnail wherever the firearm appears (see 4.4 and 4.5). Click **Remove** to clear it. |

**Optics** *(optional)*

Fields for the scope or sight mounted on the firearm:

| Field | Description |
|-------|-------------|
| **Manufacturer** | e.g. *Vortex*, *Leupold*. |
| **Model** | e.g. *Razor HD Gen III*. |
| **Type** | **Scope**, **Red Dot**, **Holographic**, **Prism**, **LPVO**, **Iron Sights**, or **Other**. |
| **Magnification** | Free text, e.g. *4.5-27x56*, *1x*. |
| **Focal Plane** | **FFP** or **SFP**. |
| **Reticle** | Free text, e.g. *EBR-7C MOA*, *TMR*. |
| **Turret Units** | **MOA** or **MRAD**. |
| **Zero Distance** | Free text, e.g. *100 yd*. |

The Optics section starts closed; click it to open. It opens by itself when you edit a firearm that already has optic details. Leave it blank if there's no optic, and the app hides optics for that firearm.

**Notes**

Any other reference: known issues, purchase date, etc.

Click **Save**. The firearm shows up in the list and in the Range Log's firearm list right away.

![Screenshot: Firearm form dialog showing the Firearm section (Name, Type, Action, Caliber, Barrel, Twist, Photo, Serial, Price) and the Optics section (Manufacturer, Model, Type, Magnification, Focal Plane, Reticle, Turret Units, Zero Distance)](./images/firearm-form-dialog.png)

#### Maintenance tab

The **Maintenance** tab tracks wear from the rounds this firearm fired in the Range Log. Every field is optional. Leave an interval empty and the app uses a typical value, shown in the field as e.g. *250 (typical)*.

**Recoil Spring** *(Semi-Auto action only)*

| Field | Description |
|-------|-------------|
| **Replace Every** | Rounds between recoil spring changes. Typical: 3,000 for a handgun, 5,000 for a rifle or shotgun. |
| **Fired Before Logging** | Rounds the original spring fired before you started using the Range Log. Greyed out once you've logged a new spring. |
| **Current Spring** | *Original spring*, or *Fitted* and the date of the latest spring change. **Replace Spring…** opens the maintenance log with **Recoil spring replaced** picked. |
| **On This Spring** | Rounds on the current spring against the interval, with a bar and a percentage. The hint shows about how many rounds are left, or *Due for a new recoil spring*. |

**Barrel Life**

| Field | Description |
|-------|-------------|
| **Expected Life** | Rounds the barrel is expected to last. Leave it empty to use the typical life for the caliber, e.g. 3,000 for 6.5 Creedmoor or 10,000 for .308 Winchester. With no known caliber, it uses the type: 25,000 for a handgun, 5,000 for a rifle, 100,000 for a shotgun. |
| **Fired Before Logging** | Rounds the original barrel fired before you started using the Range Log. Greyed out once you've logged a new barrel. |
| **Current Barrel** | *Original barrel*, or *Fitted* and the date of the latest barrel change. **Replace Barrel…** opens the maintenance log with **Barrel replaced** picked. |
| **Barrel Used** | Rounds through the current barrel against its expected life, with a bar and a percentage. The hint shows about how many rounds are left, or how far past its expected life it is. |

**Maintenance**

| Field | Description |
|-------|-------------|
| **Clean Every** | Rounds between cleanings. Typical: 250 for a rifle, 500 for a handgun or shotgun. |
| **Since Last Cleaning** | Range Log rounds after the last logged cleaning, against the interval. The hint shows the last cleaning date, *No cleaning logged yet*, or *Due for cleaning*. |

How the counts work:
- A new barrel or spring counts from the start of its day: rounds logged that same day go on the new part.
- A cleaning counts from the end of its day: rounds logged that same day count as before the cleaning.
- **Replace Barrel…** and **Replace Spring…** appear only when you edit a saved firearm.

![Screenshot: Firearm form on the Maintenance tab, showing the Recoil Spring, Barrel Life and Maintenance sections](./images/firearm-form-maintenance.png)

### 4.2 Managing Firearm Profiles

Click a card to edit it. On a card, the action buttons appear when you hover over it. In table view they're always in the row. These are the actions:

| Button | Action |
|--------|--------|
| ✏️ Edit | Opens the profile for editing. If you rename the firearm, its past Range Log sessions follow the new name. |
| 🔧 Maintenance | Opens the firearm's maintenance log. See [4.6](#46-maintenance-log). |
| 📄 Firearm Log | Opens the Firearm Log report for this firearm. See [4.7](#47-firearm-log-report). |
| ⋯ More | **Archive** retires the firearm without deleting it; on an archived firearm it's **Restore**. See below. **Delete** removes the profile for good. Past Range Log sessions keep the firearm's name. |

You're asked to confirm before deleting.

**Archiving firearms**

Sold a rifle or put one away for good? Archive it to keep its record without cluttering the list. You'll be asked to confirm. Archived firearms are hidden from the list, the Range Log's firearm list, the Target Generator's firearm list, and the **Dedicated Firearm** list on brass. Past range sessions keep their firearm, and brass already dedicated to it stays linked. A saved target sheet that already names an archived firearm keeps it.

When anything is archived, the count under the page title ends with an **"N archived hidden"** link, and each caliber group shows **"N archived"**. Click either to show archived firearms, and click **hide archived** to hide them again. Archived cards are dimmed and tagged **ARCHIVED**; table rows get a red edge and an **Archived** tag. Click **Restore** to make one active again.

### 4.3 Filtering and Searching

**Caliber filter chips**

When at least one firearm has a caliber, **caliber filter chips** appear below the page header, each with a count. Click a chip to show that caliber; click it again to clear it. You can turn on several chips at once.

![Screenshot: Firearms tab caliber filter chips with two chips active, narrowing the visible profiles](./images/firearms-caliber-chips.png)

**Search**

The **Search** box filters by name, caliber, type, action, serial number, optic make and model, and notes. The count below the title shows how many match.

Search and chips work together: the list shows the firearms that match both.

### 4.4 Card and Table Views

The **Cards** / **Table** buttons switch the layout. The tab remembers your choice. Click the small arrow at the left of a caliber group to collapse it.

**Card view** (default): each firearm is a compact tile. The header shows its photo (or a firearm icon), the name, and the type and action, e.g. *Rifle · Semi-Auto*. The body leads with the rounds fired: the rounds logged with this firearm in the Range Log, and the date you last shot it. Under it, a thin **Barrel** bar shows how much of the barrel's expected life is used, e.g. *Barrel 42%*. It turns orange at 80% and red, with a **!**, at 100% or more. Hover over it for the rounds used, the expected life and about how many are left. **Cleaning due** and **Spring due** pills appear when they're due; click one to open the maintenance log. Below that, a small grid shows only the fields you filled in: Barrel, Twist, Price, Optic, and Serial. Long notes are shortened; hover over the note to read it all.

**Table view**: one row per firearm, with columns for **Name** (with its photo), **Type** (type and action, e.g. *Handgun · Semi-Auto*), **Barrel**, **Twist**, **Optic**, **Rounds** (rounds fired and the last range date, or *Not fired*), **Barrel Life** (the same bar as the card), and **Service** (the **Cleaning due** and **Spring due** pills, or *Up to date*). Serial number and price are on the card. Notes show as a short preview under the name; hover over it to read it all. On a narrow screen the table scrolls sideways and the Name column stays in view.

**Optic**: on a card, the Optic entry shows the optic's name, or its type when no make or model is set. In the table, a scope icon appears in the Optic column. Hover over either to see the manufacturer, model, type, magnification, focal plane, reticle, turret units, and zero distance.

**Photo thumbnails**: hover over a firearm's thumbnail to see its full datasheet (see 4.5).

In both views, profiles are grouped by caliber. Firearms without a caliber appear in an **Uncategorized** group at the bottom. If every firearm is archived, the page says so and offers a button to show them.

![Screenshot: Firearms tab table view showing rows grouped by caliber, with Optic column and notes preview under the name](./images/firearms-table-view.png)

### 4.5 Firearm Datasheet

Hover over a firearm's photo thumbnail, in card or table view, to open its **datasheet**: the full photo, name, Type and Action badges, Barrel, Twist, Serial, and Price, the **Optics** section (if set), and Notes. It also shows a bar each for **Barrel life**, **Cleaning** and, on semi-autos, **Recoil spring**, as *used / limit rds*, marked **Due** when due. It's read-only. Move the pointer away to close it.

![Screenshot: Firearm datasheet popup showing photo, badges, specs, Optics section, and notes](./images/firearm-datasheet.png)

### 4.6 Maintenance Log

Click 🔧 **Maintenance** on a firearm, or a **Cleaning due** or **Spring due** pill, to open its maintenance log.

The top shows where the firearm stands: **Cleaning** (rounds since the last cleaning against the interval) and, on semi-autos, **Recoil spring**. Each has a bar and a note: the last date, or *Due for cleaning* / *Due for a new spring*. An interval you didn't set reads *(typical)*.

**Add an entry**

| Field | Description |
|-------|-------------|
| **Date** *(required)* | When the work was done. |
| **Type** | **Cleaning**, **Lubrication**, **Inspection**, **Part replaced**, **Recoil spring replaced**, **Barrel replaced**, **Repair / gunsmith**, **Upgrade**, or **Other**. |
| **Part** | Shown for Part replaced, Repair / gunsmith and Upgrade, e.g. *extractor*. |
| **Round Count** | The firearm's round count at the time. Leave it empty to use the Range Log count on that date. |
| **Cost** | Parts, supplies or gunsmith fees. |
| **Notes** | What was done, what you noticed. |

Click **Add Entry**. What each type changes:
- **Cleaning** restarts the cleaning count.
- **Barrel replaced** restarts barrel life on that date.
- **Recoil spring replaced** restarts the spring count on that date.

The list below shows every entry, newest first: **Date**, **Type**, **Rounds**, **Cost** and **Notes**. Use the pencil to edit an entry (**Cancel Edit** drops the change) and the bin to delete one.

![Screenshot: Maintenance dialog with the Cleaning and Recoil spring bars, the entry form and the list of entries](./images/maintenance-log.png)

### 4.7 Firearm Log Report

The **Firearm Log** is a printable report of how you've used your firearms. Open it two ways:
- **Firearm Log** in the page header, for all firearms
- 📄 **Firearm Log** on a firearm's row or card, for that firearm

The options sit above the preview:

| Option | Choices |
|--------|---------|
| **Firearm** | **All firearms**, one firearm, or several. The list has a search box. With none ticked, the report covers all of them. Archived firearms are listed as *(archived)*. |
| **Period** | **3 mo**, **6 mo**, **1 yr**, **3 yrs**, **5 yrs** or **All**. |
| **Units** | **Imperial** or **Metric**. |
| **Groups** | Which group unit leads: **MOA** or **in** (**MIL** or **cm** in metric). |
| **Include** | **Shooting history**, **Analytics**, **Maintenance** and **Detail tables**. All but Detail tables start ticked. |
| **Binder** | Room for punched holes, as in the other reports (see [6.2](#62-managing-range-sessions)). |

The app remembers your choices. Click **Print Log** to print.

**One firearm**

The report shows **Sessions**, **Rounds fired**, **Last outing** and **Loads fired**, then a **Condition** table: barrel, recoil spring (semi-autos) and cleaning, each with a bar, *x of y* rounds and a status. Then the parts you included:
- **Analytics**: **Tightest group**, **Best single group**, **Lowest SD** and **Velocity range**, then charts of **Average velocity**, **Velocity SD** and **Group size** over time. Each load has its own line, colour and marker shape, up to 8 loads. With **Detail tables**, a **Loads fired** table follows, tightest group first.
- **Shooting history**: a chart of rounds fired per session. With **Detail tables**, a table of every session follows.
- **Maintenance**: the maintenance log for the period, with **Date**, **Work done**, **Round count**, **Cost** and **Notes**.

**Several firearms**

The first page is an overview: **Firearms**, **Sessions**, **Rounds fired** and **Need attention** (a worn barrel, or cleaning or a spring due). A table lists each firearm with its sessions, rounds, barrel life, service, last outing, and with Analytics its best average group and lowest SD. A chart shows the rounds fired by every firearm. Then each firearm gets its own chapter, starting on a new page, with the same content as a one-firearm report.

In the preview, hover over a point on a chart to see its values.

![Screenshot: Firearm Log dialog for one firearm, with the Condition table and the analytics charts](./images/firearm-log-report.png)

---

## 5. Reloading Journal

Use the **Journal** to record each pressing session. Add the load, number of rounds, and date. Each entry gets the next **lot number**, which you can print on a box label.

![Screenshot: Journal tab showing the session list, add row at the bottom, and the summary panel](./images/journal-overview.png)

### 5.1 Logging a Session

Click **Log Entry** at the top right of the entries card. Fill in:

| Field | Description |
|-------|-------------|
| **Date** | The date of the session (defaults to today). Required. |
| **Load** | Select from your Active or In Development reload entries. Required. |
| **Qty** | Number of rounds produced. Required. |
| **Charge override** | Optional. Only if this batch used a different charge than the recipe. Overrides are highlighted in the journal row. |
| **COAL override** | Optional. Per-lot cartridge overall length if it differs from the recipe. |
| **Brass override** | Optional. The brass you used, if different from the recipe. |
| **Powder / Primer / Bullet / Brass lot** | Optional. The manufacturer lot codes of the components you used. New entries fill these in from the load's linked components in My Components (see [3.1](#31-adding-a-component)); change them if you used a different lot. Picking a different brass fills in its lot. |
| **Notes** | Optional, e.g. seating depth. |

The next lot number is shown at the top of the dialog and assigned when you save. Click **Save Entry**; the new entry appears at the top of the list.

For a shotshell load, COAL and CBTO are hidden, **Brass override** becomes **Hull override** (picked from your hulls), and the lot fields become powder, primer, shot (or slug), wad, and hull.

Component lots only fill in automatically for new entries. Older entries stay blank, since today's lots may not be the ones you used then; edit an entry to add them if you know them.

![Screenshot: journal edit dialog showing the charge, COAL, and brass override fields](./images/journal-editor.png)

**Set the starting lot number**

![Screenshot: Next lot chip in the Reloading Logs header, and its edit mode](./images/journal-next-lot.png)

The **Reloading Logs** header shows **Next lot #N** with a pencil. Click it to change the starting number. The app uses the first unused number at or above that value. For a new series at 100, set it to 100. The app never uses a lot number twice. Use this to continue a numbering system or start a new project or caliber.

### 5.2 Managing Journal Entries

The search, the caliber filter, **Starred** and **Show archived** stay set when you switch tabs. They clear when you clear them, or when the app restarts. **View in Journal** from another tab shows just that lot; when you leave, your own search and filters come back.

Click the ammo's name in a row to open its **Data Sheet** (see [2.3](#23-managing-ammo-entries)). Close it to carry on where you were, or click **Show in My Ammo** to go to that ammo in My Ammo, where it's briefly outlined.

Each entry row has action buttons on the right:

| Button | Action |
|--------|--------|
| ☆ Star | Marks the entry as a reference lot (starred entries show a coloured accent) |
| 🎯 Log to Range Log | Opens a short dialog to log rounds fired from this lot today. Shown on lots with rounds left. |
| ✏️ Edit | Opens the entry for editing; the lot number is fixed and cannot be changed |
| 🖨 Print | Lets you print the lot's label, pre-filled with the lot number and quantity, or a [Field Sheet](#65-field-sheet) with the lot's recipe to take to the range |
| 📦 Archive | Moves the entry out of the main list. Nothing is lost, and you can restore it any time. |
| ⋯ More | **Duplicate** copies the entry with the next lot number and the same component lots, handy for pressing another batch at the same settings. **Delete** removes it for good. |
| 📦 Deduct from stock | Shown only when the load has a linked component with stock set. See below. |

**Logging a lot to the Range Log**

Click 🎯 **Log to Range Log** on a lot to record rounds fired today. Enter the **Rounds fired**, then check the **Firearm** and **Distance**. Both start from the last session that used this load. The firearm list shows only firearms of the same caliber. You can't log more rounds than the lot has left.

**Deducting inventory stock from a journal entry**

When a reload is linked to components that have **Stock on hand** set, an inventory icon appears on the journal row. Click it to take the lot's usage out of stock:

| Component | Amount deducted |
|-----------|----------------|
| Powder | Weight used: `(rounds × charge in grains) ÷ 7000` lb, or `(rounds × charge in grams) ÷ 1000` kg for metric. A charge override is used if the entry has one. |
| Shot | Weight used: `(shells × payload in oz) ÷ 16` lb, or `(shells × payload in grams) ÷ 1000` kg for metric. |
| Primer, Wad | 1 per round (`quantity`) |
| Bullet, Slug | 1 per round (`quantity`) |
| Brass, Hull | 1 per round (`quantity`). If the entry has a **Brass** or **Hull override**, the item is matched by name. |

After deducting, the button becomes a **✓ Stock** badge. Click it to put the stock back, for example to fix a mistake.

If you **edit** an entry that already had stock deducted and change the round count, charge override, or brass override, the app puts back the old amount, deducts the new one, and re-locks the cost (see below).

Stock deduction is not available for archived entries.

**Cost is locked in when you log an entry**

Component prices change: last year's powder price isn't today's. So each lot's cost per round is **frozen when you log it**, using the prices at that moment. Changing a price in My Components afterward doesn't change what the lot cost. This happens for every entry, whether or not you use Deduct from Stock. The **Cost Summary** panel shows these locked-in costs, and hovering over a lot's **✓ Stock** badge shows its rate.

Changing only an entry's quantity keeps its rate. Changing its load, charge override, or brass override recalculates the rate at today's prices.

This only affects how past lots are *recorded*. **Cost Analysis** (section 9) always uses today's prices, because it answers "at current costs, how many rounds until my equipment pays for itself?", not "what did I spend?"

If you used the app before this feature, existing entries lock at the first prices available when you open the Journal. The app cannot know what you paid earlier.

**Component lots**
Entries with component lots show a tag icon in the Notes column. Hover over it to see the powder, primer, bullet, and brass lots used for that batch.

![Screenshot: journal entry row showing all action buttons (star, edit, duplicate, print, archive, delete) and the Remaining Rounds column](./images/journal-entry.png)

**Remaining rounds**
The **Remaining** column shows how many rounds of each lot are left. The Range Log lowers this number as you log rounds. When nothing is left, the lot is marked **Depleted**.

Depleted lots are shown by default. Click the **depleted filter** button in the header (the empty box) to hide them. The page description then ends with an **"N depleted hidden"** link. Click it, or the button again, to show them. The app remembers your choice.

**Archive or restore an entry**
Click **📦 Archive** to move a lot out of the active list without deleting it. Archived entries stay in your history and still count in the Journal statistics, but their unfired rounds no longer count toward the load's stock in My Ammo. When any entries are archived, the page description ends with an **"N archived hidden"** link. Click it (or the archive filter button in the header) to show them, and click **hide archived** to hide them again. Archived rows are dimmed and tagged **Archived**. Click **Restore** on a row to make it active again.

Use the **Search** box to find entries by any of their fields: lot number, date, rounds, notes, component lots, and the load's name, caliber and components. Type one or more words, in any order. An entry shows when it holds every word, for example *n320 124* or *lot 108*. A number matches a whole number, so *108* finds lot 108 but not 1081. Dates work as typed or written out, such as *2026-12-20* or *december 2026*. For example, search a primer lot code to list every batch pressed with it.

![Screenshot: caliber chips in the Reloading Logs header with two calibers selected](./images/journal-caliber-chips.png)

When your journal holds more than one caliber, **caliber chips** appear in the **Reloading Logs** header, after **Next lot**. Each chip shows how many lots it has. Click a chip to show only its lots. Click more chips to add calibers. Click an active chip again to remove it, or **All** to show every caliber. With more than 6 calibers, a dropdown takes the place of the chips. Tick the calibers you want in it. It works with search and the starred, depleted, and archived filters, and **Select all** for batch printing only picks the entries shown.

**On phones and tablets**
On narrow screens, each entry stacks its lot, date, load, quantity, remaining rounds, and notes, with the action buttons alongside. Charge, COAL/CBTO, brass, and fired count are hidden; open the entry to see them.

### 5.3 Printing a Lot Label

Click **Print** on any journal entry and pick **Print Label**. The label dialog opens with **LOT** and **QTY** filled in. Check the label and print it. The same Print button also offers a **Field Sheet** for the lot (see [6.5](#65-field-sheet)).

![Screenshot: Journal Print dialog with Print Label and Field Sheet](./images/journal-print-options.png)

If the entry changes the recipe's charge, COAL, CBTO, or brass, those values print in **blue**, so they stand out on the box. The preview shows them in the same blue, on a white label like the one you'll print.

You can review and change every field before printing:

- **Load name and caliber**, taken from the linked reload entry
- **LOT**, pre-filled with the entry's lot number
- **QTY**, pre-filled with the number of rounds logged
- All other label fields (powder, primer, bullet, brass, COAL, notes) are pulled from the load definition

You can also print from any card in **My Ammo** with its print button. LOT and QTY are then left blank.

Labels print a small Reloading Tracker credit with the app's address. To leave it off, turn off **Credit on Printouts** in Settings (see [Section 12](#12-settings--about)).

While a load has an open charge workup (see [2.5](#25-charge-workup-load-development)), labels printed from My Ammo leave the charge blank, so you can write it in. Labels printed from the Journal always show the lot's charge.

![Screenshot: print label dialog showing LOT and QTY pre-filled from a journal entry.](./images/label-print.png)

**QR labels**

A label can print as text or as a QR code:
- **Text** prints the load, to read by eye.
- **QR** prints a QR code beside a large lot number, so **Scan Box** in the Range Log can read it (see [6.6](#66-scan-box)).

In the label dialog, pick **Text** or **QR** in **Place as**, then click the positions on the Avery 5160 sheet (3 × 10). Click a position again to clear it. You can mix both kinds on one sheet. QR positions are marked **QR**, and the footer counts them, e.g. *4 labels selected · 2 QR*.

A QR label shows, from top to bottom:
- **LOT** and the lot number in large type, with the rounds at the top right
- the caliber
- values that differ from the recipe, in blue and shortened (**PWD**, **CSE**, **COAL**, **CBTO**)
- the date
- the app's web address, when **Credit on Printouts** is on

The QR code holds the lot number, the load name, the bullet, the powder and charge, and the COAL or CBTO. A phone camera can read it too. Printed from My Ammo, with no lot, the code holds the load instead.

![Screenshot: Print Ammo Labels dialog with Place as set to QR and a mix of text and QR positions on the label sheet](./images/label-qr.png)

To print several labels at once, tick the checkbox at the start of each journal row you want, then click **Print N Labels** at the top of the list. The dialog previews each selected label on the left, three across like the label sheet, with changed values in blue. On a smaller window the previews show two across, or one. On the right, pick the **Label style** (**Text** or **QR**, for every label in the batch), the number of copies of each, the fields to print, and where to start on the sheet.

### 5.4 Journal Statistics

The **summary panel** on the right of the Journal tab sums up the lots in view. It follows the search, the caliber chips and the starred, depleted and archived filters. Clear them to see every lot. It shows:

- **Pressed Over Time**: two small charts of the rounds and the cost you've pressed, added up over time. Rounds are on top and cost below, on the same dates. Hover over a point to see the date, its lots, what was pressed that day and the totals so far. Click a point to scroll the list to that lot; it's highlighted for a moment. If your filters hide the lot, the list shows just that lot. Click the enlarge button for a bigger view with a key. If you don't track costs, only the rounds chart is shown. The chart appears once two or more lots are in view.

- **Rounds by Load**: total rounds produced for each reload, sorted by volume
- **In hand**: under each load, the rounds you still have: pressed minus fired in the Range Log. Archived lots are left out.
- **Total cost per load**: rounds multiplied by the cost per round for that load
- **Rounds in Hand**: the in-hand rounds of every load added up
- **Grand total rounds** and **grand total cost** across all entries

![Screenshot: Pressed Over Time chart in the Journal summary panel, with a tooltip](./images/journal-pressed-over-time.png)

![Screenshot: Journal with a search typed and the summary panel showing only the lots in view](./images/journal-summary-filtered.png)

These totals update as you add entries. Each lot is costed at its locked-in rate (see [5.2](#52-managing-journal-entries)).

### 5.5 Printing the Reloading Log

Click **Print Report** at the top of the Journal to print your reloading log. It prints the lots the Journal shows, so set the search, caliber chips and filters first.

The **Reloading Log Report** dialog has these options:

| Option | Description |
|--------|-------------|
| **From** / **To** | The date range. It starts from your first lot in view up to today. **All dates** puts that range back. |
| **Contents** | How many lots are in range, and *as filtered in the Journal* when filters are on. |
| **Binder** | Room for punched holes (see [6.2](#62-managing-range-sessions)). |
| **Include: Components used** | Adds a card with the components the lots used, and how much of each. On to start. |

The report starts with **Lots**, **Rounds loaded** (and how many loads) and **Cost**, with the cost per round. Each lot follows with its number, date, load, caliber, rounds and cost, and the powder, bullet, charge, COAL, CBTO, primer and case it used. Filters in use are listed at the top. Click **Print Report** to print it. The button is greyed out when no lots are in range.

![Screenshot: Reloading Log Report dialog with the From and To dates and the Components used card](./images/journal-report.png)

---

## 6. Range Log

Use the **Range Log** to record what happens after the ammo leaves the bench. Add a session with the firearm, date, distance, and lots you fired. You can use lots from the Reloading Journal, reload batches you enter by hand, or factory ammo.

![Screenshot: Range Log tab showing the session list](./images/range-log-overview.png)

### 6.1 Logging a Range Session

For a quick entry with one load, use 🎯 **Log to Range Log** on factory ammo in My Ammo (see [2.3](#23-managing-ammo-entries)) or on a lot in the Journal (see [5.2](#52-managing-journal-entries)). At the range, you can also scan a box's QR label with **Scan Box** (see [6.6](#66-scan-box)).

Click **+ Log Session** at the top of the Range Log. Fill in:

| Field | Description |
|-------|-------------|
| **Date** | The date of the range trip (defaults to today). Required. |
| **Firearm** | Pick one from the **Firearms** tab (see [Section 4](#4-firearms-registry)), or type a new name. Required. A new name is added to the Firearms tab as a basic profile you can fill in later. |
| **Distance** | The distance at which you shot, with a unit selector (yd / m) |
| **Temperature / Wind** | Optional session conditions |
| **Notes** | Optional: conditions, impressions, or anything else |

Then add one or more **lots** under **Lots fired**. Each lot row has three modes:

| Mode | When to use |
|------|-------------|
| **From Journal** | Ammo you logged in the Reloading Journal. Pick the lot; charge and COAL fill in. Rounds start at the lot's unfired count, and you can't log more than that. Depleted lots aren't listed. |
| **Reload** | A reload batch you didn't log in the Journal. Enter an optional lot number, pick the recipe, and override charge or COAL if needed. |
| **Factory** | Factory ammo, picked from your factory entries. There are no charge or COAL fields. If the entry tracks [stock](#22-adding-a-factory-ammo-entry), the list shows the rounds available and you can't log more than that; empty entries aren't listed. Entries without stock tracking have no limit. |

![Screenshot: Range Log add/edit form showing the lot mode toggle (From Journal / Reload / Factory) and lot entry fields](./images/range-log-add-form.png)

For every lot you can also record how it performed:

| Field | Description |
|-------|-------------|
| **Rounds** | Number of rounds fired from that lot |
| **Avg fps** | Average muzzle velocity |
| **ES** | Extreme spread (fps) |
| **SD** | Standard deviation (fps) |
| **Group** | Group size with unit (in / cm / MOA / MIL) |
| **Shots** | Number of shots in the group |
| **Cold bore** | Cold bore rounds fired |
| **Fouling** | Fouling shots fired before recording |
| **Shot string** | Optional. Each shot's velocity from your chronograph, separated by commas or spaces, e.g. *2810, 2815, 2798*. Or import it from a Garmin Xero, a CSV or an Excel file. See below. |
| **Notes** | Per-lot observations |

**Entering a shot string**
Paste the shot string from your chronograph. The app calculates **Avg fps**, **ES**, and **SD** and fills in those fields for you. SD uses all the shots (population SD), the same way the Garmin Xero does. Sessions saved before 2.18.3 keep their SD until you edit them. Clear the shot string to enter the numbers yourself. The session report shows the shots as a chart with the average and spread.

**Importing from a Garmin Xero**
Plug the Garmin Xero into your computer with its USB cable. It shows up as a drive named **GARMIN**.

- **Desktop app**: an **Import from Xero** button appears next to the shot string as soon as the Xero is connected.
- **Chrome or Edge**: click **Import from Xero**. The first time, pick the **GARMIN** drive. The browser remembers it, so later it only asks for permission.

![Screenshot: Import from Garmin Xero when chrono plugged into computer](./images/range-log-import-option.png)

A list of the sessions on the Xero opens. Sessions are grouped under a header for each day, newest first. The range session's own date comes first, marked **Same day as this range session**. The header stays at the top while you scroll. Each session shows its time, shot count, Avg, ES, SD, Min and Max. A thin chart below shows the shots in the order fired. The dashed line is the average and the dotted lines are one SD either side. The slowest shot is red and the fastest is green. Tick one or more sessions, then click **Import**. The button shows how many sessions and shots you picked. Their shots fill the shot string, oldest session first. The app only reads the Xero; it never changes it.

A session whose shots are already in the app says where under its date: the date, firearm and lot of that range session. The app finds it from the shots themselves, so it works for sessions imported from a CSV too. It still finds it if you deleted a few shots afterwards, up to one in five.

- **Already in this range session**: a green **In this session** pill, and the session is ticked. The list opens on the first one in the lot row you clicked Import on, or else the first in this range session. Untick it and click the button to take its shots out of the shot string. Other shots in the field stay. If no shots are left, Avg, ES and SD are cleared too.
- **In another range session**: an orange **Imported** pill, a dashed border and a grey check. The session is folded to one short row: its time, shot count, average, and where it is. It can't be ticked, so its shots aren't added twice. Click it to show or hide its stats and chart. To change it, open that range session.

![Screenshot: Import from Xero dialog with shot charts and the In this session and Imported pills](./images/range-log-xero-import.png)

**Naming a session**
Sessions read from the Xero over USB have no name, only a time. To tell them apart, name them in the list:

1. Click the pencil next to the session's title.
2. Type a name, e.g. the charge, *4.3*, or the lot, *108*.
3. Press **Enter**, or click away. Press **Esc** to cancel.

The name becomes the session's title, with its time below. The app keeps the name on this computer, so the session shows it the next time you import. Clear the name to go back to the time. The name is only kept in the app; the Xero is not changed.

![Screenshot: Import from Xero list with a session being named](./images/range-log-xero-rename.png)

**Importing into several lots at once**
When the range session has more than one lot row, you can fill them all in one import. Each ticked session shows a row picker, e.g. **Row 2 · Lot 108**. A session you tick goes to the row you clicked Import on. Pick another row to send it there. Click **Import**. Each row gets the shots of its sessions, and its Avg, ES and SD are worked out again.

![Screenshot: Import from Xero list with each ticked session sent to a different lot row](./images/range-log-xero-rows.png)

**Importing a CSV**
Without a connected Xero, or in another browser, use a CSV instead. Export the session from the Garmin Xero app as a CSV. Then click **Import File** next to the shot string and pick the file. The speed of every shot fills the shot string. Speeds are converted to fps or m/s to match your unit setting. Importing adds the shots after the ones already in the field, so you can import several sessions for one lot. If every shot in the file is already there, nothing is added and a note says so. If the file has no shot table, a message says so and the field is left as it was.

**Importing a ShotView Excel file**
The Garmin ShotView app can export several sessions at once as one Excel file (.xlsx). Each tab in the file holds one session.

1. Export the sessions from ShotView as an Excel file.
2. Click **Import File** next to the shot string and pick the .xlsx file.
3. A list of the sessions in the file opens, newest first. It is the same list as for a connected Xero, titled with the file name.
4. Tick one or more sessions, then click **Import**.

The name you gave a session in ShotView is its title, in bold, with its time below. Sessions read from the Xero over USB have no name, so their time is the title until you name them. You can also rename a ShotView session in the list, and send sessions to different lot rows, as described above. The shot count, Avg, ES, SD, Min, Max and the shot chart work as described above. So do the **In this session** and **Imported** pills: a session already in a range session can't be added twice. Untick a session that is in this range session to take its shots out. The **Import** button stays greyed out until you tick or untick something.

Speeds are converted to fps or m/s to match your unit setting. Tabs without shots are skipped. If the file has no sessions, a message says so and the field is left as it was.

![Screenshot: Import dialog listing the sessions of a ShotView Excel file, each with its name, stats and shot chart](./images/range-log-xlsx-import.png)

In the desktop app, **Import File** is hidden while a Xero is plugged in. Unplug it to import a CSV or Excel file.

**Charting a shot string**
Once a lot has a shot string, a **Chart** button appears next to **Import File**. Click it to open the chart.

A table above the chart shows the shot count, Avg, ES, SD, CV and Median. CV (coefficient of variation) is the SD as a percentage of the average. It lets you compare consistency across loads with different speeds: lower is more consistent.

When the lot has **Cold bore** rounds, the table has a second row, **Without cold bore**. It leaves the first shots out, as many as the Cold bore field says. That shows how much the cold bore shots change your numbers.

The chart plots every shot in the order fired:
- The dashed line is the average. The shaded band is one SD either side.
- The slowest shot is red and marked **Min**. The fastest is green and marked **Max**.
- Cold bore shots are hollow circles.

Hover over a point to see that shot's speed and how far it is from the average.

![Screenshot: Shot string chart with the stats table and a cold bore shot](./images/range-log-shot-chart.png)

Use the **⧉** button on a lot row to copy it when you fired several similar lots. At least one lot needs ammo selected before you can save.

Click **Save Session** when done.

**Unit system**
The **Imperial / Metric** toggle in the page header switches how velocity, group size, and distance are shown in the Range Log (including the form) and the Target Comparison table. Both places share the setting, and it's remembered. Only the display changes; your recorded numbers stay as entered.

### 6.2 Managing Range Sessions

Sessions are listed newest first. Search, starred filters, and statistics selections stay in place when you switch tabs. They clear when you clear them or restart the app. Each lot chip shows average speed, SD, and group size. Hover over a chip to see its shots. Click a chip to open the ammo **Data Sheet**. Click **Show in My Ammo** to open the ammo in My Ammo. Click a row to open the **range report** below. It shows the ammo, velocity, shot string, and targets for every lot.

**Best group marking**: for each firearm, the lot with the smallest group gets a gold bullseye on its lot badge. It moves when you add a better group.

Each session row has action buttons on the right:

| Button | Action |
|--------|--------|
| ★ Star | Marks the session as a reference (see [Starring Sessions](#63-starring-sessions)) |
| ✏️ Edit | Opens the session for editing, including adding and removing lots. Linked targets stay on their lot. A removed lot's targets are unlinked. |
| 🎯 Target | Opens the linked target in the Targets tab. When the session has several targets (for example one per lot), it opens a menu to pick one. Shown only when a target is linked. |
| ↗ Journal | Opens the Journal at the session's lot. Shown only when a lot came from the Journal. With several, it opens the first. |
| Range report (a page with a chart) | Opens the range report (see below). It lights up when you point at the row, since clicking the row opens it too. |
| ⋯ More | **Print report** opens the range report, ready to print. **Duplicate** copies the session, handy for regular outings with the same firearm at the same place. **Split by lot** turns a session with several lots into one session per lot (see below). **Delete** removes the session and all its lots for good. Its linked targets stay in Targets, unlinked. |

**Range report**

The range report sums up one session on a single page. It opens in a dialog, drawn exactly as it prints. Click **Print Report** to print it.

At the top: the firearm and its specs, the date, distance, rounds, conditions and session notes. Then one card per lot:
- The load name, with its lot number, type (Reload or Factory) and status.
- Average velocity, SD, ES and group size. The average shows how sure it is: *± 7.8 fps at 95%* means the true average is very likely within 7.8 fps.
- **Lot ammo**: the recipe used for this lot, with ✱ next to values changed from the recipe. Next to it: the lot number, when the lot was pressed, its size, and the rounds fired today. Range, Journal and load notes follow.
- **Velocity**: pick the view with the **Velocity** switch at the top of the dialog. **Per shot** plots each shot in the order fired, which shows drift, such as speed climbing as the barrel heats. **Distribution** shows one dot per shot along the speed axis, which shows how the speeds spread. Both show the average as a line and one SD either side as a shaded band. The speeds are listed below, numbered in the order fired. In both views, the slowest shot is red and the fastest is green, on the chart and in the list. In the preview, hover over a shot to see its number, its speed and how far it is from the average. When the lot has **Cold bore** rounds, those first shots are hollow on the chart and marked **CB** in the list. Without a linked target, a line below gives the shot count, Avg, ES and SD **Without cold bore**. The report prints the view you picked.
- **Target analysis**: when a target analysis is linked to the lot, the same layout as the target report (see [7.1.8](#718-printing-a-target)). The photo is drawn exactly as Target Analysis shows it, with its stats table and scale, and sits on the left. Beside it: where the group hit, the bullet diameter and target notes, and **Velocity details** (shots, slowest, fastest, median and CV) when the lot has a shot string. When the lot has **Cold bore** rounds, Velocity details shows two columns side by side: **All** shots and **No cold bore**, with Avg, ES and SD added. That shows how much the cold bore shots change your numbers. The full group statistics follow.

The options sit in a panel above the preview, each with its name on top. How the report reads is on the left, **Binder** on the right, and **Include** on a row below. Only the preview scrolls; the options stay in view. The report prints as you set it:
- **Units**: **Imperial** or **Metric**. It starts at the Range Log setting, and a change here becomes the Range Log setting too. It converts everything at once: velocities (fps or m/s), distances (yd or m), and groups (in or mm/cm, MOA or MIL). Targets are measured again in the chosen units, whatever units they were saved with.
- **Highlight**: which group figure leads, the size on paper (**Inches** or **mm / cm**) or the angle (**MOA** or **MIL**). The other one follows in grey. It applies to the Group tile, the target summary and the statistics.
- **Velocity**: **Per shot** or **Distribution**, see above.
- **Target photos** (Include row): untick it to leave the photos out. The app remembers this choice.
- **Binder**: leaves room to punch 3 holes for a binder, with the holes faintly marked on every page. **Single-sided** puts them on the left of every page. **Double-sided** puts them on the left of odd pages and the right of even pages; also turn on two-sided printing in your print dialog. **Off** prints with normal margins. Every report has this switch, and your choice is kept for all of them.

Cold bore factored in.

![Screenshot: Velocity section of a range report with a cold bore shot](./images/range-report-cold-bore.png)

Binder settings for printing.

![Screenshot: range report preview with page labels and the Binder switch](./images/range-report-preview.png)

Second page when there are more targets linked to the session.

![Screenshot: Range report page for the second target of a lot](./images/range-report-second-target.png)

The preview shows the report as the pages it prints, each labelled *Page 1 of 3*, so you can see where pages break before choosing one- or two-sided. A report a little too long for one page is shrunk to fit it. A longer one runs over several pages at full size, and a long table breaks between rows with its header repeated. Reports are laid out for the **Paper Size** in Settings; pick the same paper in your print dialog.

The app remembers your **Units**, **Highlight** and **Velocity** choices for next time. **Highlight** is shared with the other reports and the Performance tab.

Offsets read as a size and a direction, e.g. *1.09 MIL low*. A long report shrinks to fit one page when printed.

Use the **Search** box at the top of the page to find sessions by any of their fields: date, firearm, distance, conditions, notes, and each lot's number, notes, velocity, group and load. It works like the Journal search: a session shows when it holds every word you typed, for example *walther n320 december*.

**Printing several sessions at once**

Tick the checkbox at the start of each session you want, or the one in the column header to tick every session the search and filters show. A **Print N Reports** button appears in the page header. Click it.

The dialog prints everything in one go:
- **Range reports**: one per session, in the order of the list.
- **Ammo range reports**: one per load fired in those sessions. A load shot in several sessions prints once.

![Screenshot: Print Reports dialog for several sessions](./images/range-log-batch-print.png)

Untick either kind in the **Include** row to leave it out; the app remembers what you picked. The **Units**, **Highlight**, **Velocity**, **Target photos** and **Binder** options apply to every report. Ammo range reports include the sections you last picked in the Ammo Range Report. Each report starts on a new page and keeps its own page numbers. With **Double-sided** binder printing, each report starts on the front of a sheet, with a blank back added when needed. That way you can take any report out of the binder on its own.

**Combining sessions**

Logged each lot as its own session on the same trip? Combine them into one range session.

1. Tick the sessions you want to combine.
2. Click **Combine N** in the page header.
3. Check the message and click **Combine Sessions**.

The lots of every session move to the first one in the list, in list order. The other sessions are deleted. Linked targets move with their lots, so the range report still shows each lot's target. Notes are joined. The combined session is starred if any of them was. If their conditions differ, the first session's are kept, and the message says so.

Only sessions from the same day, with the same firearm, at the same distance can be combined. Otherwise the button is greyed out. Point at it to see why.

![Screenshot: Range Log with three sessions ticked and the Combine button](./images/range-log-combine.png)

**Splitting a session**

To do the reverse, open ⋯ **More** on a session with several lots and click **Split by lot**. Click **Split Session** to confirm. You get one session per lot. Each keeps the date, firearm, distance, conditions and notes. The first lot stays in the original session, with its star. Linked targets move with their lots.

![Screenshot: More menu with Split by lot](./images/range-log-split.png)

### 6.3 Starring Sessions

Click the **star** (☆ / ★) on a session row to mark it as a reference. Starred sessions get a coloured left edge.

Starring a session also **stars the journal lots** it used in **From Journal** mode, so your best lots are flagged in the Journal too.

Click the **starred filter** (☆) in the page header to show only starred sessions, handy when you're choosing what to press again.

![Screenshot: Range Log with starred sessions highlighted and the starred filter button active](./images/range-log-starred.png)

### 6.4 Range Log Statistics

The **statistics panel** at the top of the Range Log sums up your sessions. When you search or pick a firearm, it sums up only the sessions in view. Click the bar to expand it.

![Screenshot: Range Log statistics panel expanded, showing KPI tiles and Rounds by Load cards with fps, SD, and group data](./images/range-log-stats.png)

The panel has two sections:

**Key Performance Indicators**: a row of summary tiles across the top:

| Tile | Meaning |
|------|---------|
| **Sessions** | Number of range sessions logged |
| **Rounds Fired** | Total rounds fired across all sessions |
| **Firearms** | Number of distinct firearms used |
| **Best Group** | Smallest group recorded, in inches. Click it to jump to that session. |
| **Starred** | Number of starred sessions (shown once you have at least one) |

**Rounds by Load**: a scrollable row of cards, one per distinct load or factory entry. Each card shows:

- Load name and caliber, with total rounds fired
- Average fps and average SD (if velocity data was recorded for that load)
- Average group size and best group size (if group data was recorded for that load)

The load with the best (smallest) group **for its caliber** gets the same gold bullseye, so your standout recipe in each caliber is easy to spot. The cards also help during load development: you can see which recipes group best or hold the most consistent velocity.

### 6.5 Field Sheet

The **Field Sheet** is a page to print and take to the range. You fill it in by hand while you shoot, then log the session from it. It is laid out like the range report, so the numbers go back into the app in the same order.

Click **Field Sheet** in the Range Log header. Or, right after pressing a lot, click the lot's **Print** button in the Journal and pick **Field Sheet**: the sheet opens with that lot already added. On the left, fill in what you already know. Anything left empty prints as a line to write on.
- **Session**: date, distance and range.
- **Firearm**: pick one from the Firearms tab, or **None** for blank lines. Its caliber, barrel, twist, optic, zero and turrets fill in. Change any of them for the day; a changed value prints with ✱. **Changes for this session** is for notes such as *suppressor on*.
- **Ammo**: add a Journal lot, a load from My Ammo, or **Blank ammo**. The recipe fills in as pressed. Change any value for the day, and it prints with ✱. **Shots** sets how many rows its shot log has, 10 at most (10 to start). Use the arrows to reorder.

![Screenshot: Field Sheet dialog with form and preview](./images/field-sheet-dialog.png)

The top of the sheet is your plan; below it is what you note at the range.

**The plan**
- **Session**: date, time, range, distance, position or rest, and shooter.
- **Firearm**: its details and the round count.
- **Ammo**: each ammo's name, lot and recipe.

**Range Data**, one card per ammo, headed by the ammo's name (a blank ammo's card is numbered to match its line in the plan, e.g. *Range Data · Ammo 2*):
- Boxes for average velocity, SD, ES and group.
- **Barrel & Sights**: cold bore and fouling shots, elevation and windage dialled.
- **Pressure signs** to tick: flat or cratered primer, ejector mark, heavy bolt lift, sticky extraction, split case.
- A **grid** to mark the impacts as you shoot. The + in the middle is the aim point; write each shot's number at its hole. Pick what one square stands for with **Grid square** (½ in, 1 in or 1 MOA; in metric 1 cm, 2 cm or ½ MIL).
- A **shot log** beside the grid: shot number, velocity, your call and notes, with Avg, SD and ES rows below.

With one ammo, the whole sheet fits on one page, shrunk a little if needed. With more, each ammo card gets its own page at full size. After the last one:
- **Conditions**: temperature, humidity, pressure, altitude, wind, gusts and light. A small clock face lets you draw where the wind comes from; 12 o'clock is the target.
- Lines for **Notes**.

![Screenshot: a printed Field Sheet](./images/field-sheet-printed.png)

With no ammo picked, the sheet has one blank ammo card. **Copies** prints up to 5 copies of the sheet, each starting on a new page, so you have spares for a long day. With **Double-sided** binder printing, the copies run back to back with no blank pages between them. The preview shows the pages as they print, and the **Units** and **Binder** switches work as in the other reports.

### 6.6 Scan Box

**Scan Box** logs rounds fired by reading the QR code on a box label (see [5.3](#53-printing-a-lot-label)). It's handy at the range: scan the box you shot from instead of looking up the lot.

1. Click the **Scan Box** button (a QR code icon) in the Range Log header.
2. Hold the label's QR code inside the frame and keep it still. On a front camera, the picture is mirrored like a mirror.
3. When the code reads, the frame flashes green and the **Log to Range Log** dialog opens with the load and lot filled in.
4. Enter the **Rounds fired**, check the **Firearm** and **Distance**, and save, as in [5.2](#52-managing-journal-entries).

No camera, or the code won't read? Click **Use a Photo** and pick a photo of the label. The photo needs the whole QR code in view.

If the code can't be used, the dialog says why:
- *This code is not a Reloading Tracker box label.*
- *Lot N is not in your Journal.*
- *The load on this label is not in your loads.* (a label printed from My Ammo)
- *No QR code found in this photo.*

You can drag the dialog by its title bar to see what's behind it. The desktop app asks for camera access the first time.

![Screenshot: Scan Box dialog reading a QR box label with the camera](./images/scan-box.png)

---

## 7. Targets

The **Targets** tab has two sub-tabs:

- **Target Analysis**: upload a photo of your target, set the scale, mark the impacts, and get group statistics right away (extreme spread, mean radius, CEP50, windage and elevation offset, and more). If you shot several loads at the same aiming point, put the impacts in colour-coded groups to compare each load.
- **Target Generator**: design and print your own target sheets: scoring rings, colours, sizes, several targets per page, grid overlays, and load and firearm details for each target.

![Screenshot: Targets tab showing the Target Analysis and Target Generator sub-tab buttons](./images/targets-subtabs.png)

---

### 7.1 Target Analysis sub-tab

![Screenshot: Targets tab, target list panel, annotated image canvas, and configuration/statistics sidebar](./images/targets-overview.png)

The Target Analysis sub-tab has three panels:
- **Left**: your saved targets, each with a thumbnail, name, date, shot count, and best group.
- **Centre**: the canvas where you upload the image and place or review impacts.
- **Right**: the Configuration panel (calibration, bullet size, distance, notes, and range session link) and the Statistics panel.

> **Unsaved changes.** Changes are kept only when you click **Save**. If you leave a target with unsaved changes, you're asked to confirm. Click **Discard & Leave** to lose them, or **Cancel** to stay. Opening another target, starting a new one, opening an aggregate, and changing tabs all count as leaving. A blank new target you haven't changed closes without asking. Closing the app or reloading the page doesn't warn you, so save first.

#### 7.1.1 Creating a Target Record

Click **+ New** at the top left. A blank record opens, using your Imperial or Metric setting. Give it a name and date in the toolbar above the canvas.

Each target in the list shows:
- A thumbnail of the photo (or a placeholder if there isn't one yet)
- The target name and date
- Shot count and best group size

Click **☆ / ★** on a target to mark it as a reference. Click 🗑 **Delete** to delete it (you'll be asked to confirm).

#### 7.1.2 Uploading and Calibrating the Image

**Uploading**

Click the upload area in the centre (or drag an image onto it) to load your target photo. JPEG and PNG are supported. The image is stored with the rest of your data and included in exports.

![Screenshot: Target canvas area showing the upload drag-drop zone before an image is loaded](./images/targets-upload-zone.png)

**Automatic scale**

The app tries to set the scale for you when a photo loads:

- **Calibration marks** (any camera). Print the target with **Marks** on (see [7.2.4](#724-annotations)). The app finds the marks, straightens the photo and sets the scale. This is the most accurate way.
- **Camera distance** (iPhone only). iPhone photos store how far the camera was from the target. The app uses it for a first scale, also on photos cropped on the phone. Click **Set Scale** next to **Camera dist.** to place the reference points from it. Check it against a known size.

Either way, the reference points are placed inside the visible part of the photo. Adjust them if needed.

**Photo details**

The **Configuration** panel shows what the photo file records: when it was taken, the camera, the camera distance, and the location and altitude. They also print on the target report. Click **Remove** next to the location to drop it from this target. To never keep locations, turn off **Save Photo Location** in Settings (see [Section 12](#12-settings--about)).

**Straightening a photo**

A photo taken at an angle makes round groups look oval. Click **Straighten** in the toolbar to fix it.

1. Four corners appear. On a sheet with calibration marks, they sit on the marks with the right size already filled in.
2. Otherwise, drag the corners onto a rectangle of known size, such as the sheet or a printed square, and enter its width and height.
3. Click **Apply**.

The app remembers the size you entered, so the next time you only check the corners. Click **Undo straighten** next to the image to go back to the original photo.

![Screenshot: Straighten bar with the four corners on the calibration marks](./images/targets-straighten.png)

**Calibrating**

Before placing shots, set the scale so the statistics are in real units:

1. Choose **Ref** in the toolbar.
2. Click one end of a known distance on the target (e.g. one edge of a printed grid square).
3. Click the other end.
4. In the **Configuration** sidebar, enter the real-world distance between those two points and choose the unit (in / cm / mm).

To adjust a reference point, drag it. With **Ref** chosen, a click moves the closer of the two points. All statistics update after the calibration changes.

When you type a new distance, or change the unit, the reference line grows or shrinks to match, keeping the same scale. Then drag its ends onto the feature you measured.

> **Tip:** Use a printed grid square, a ring of known size, or another feature you can measure. Write down the size before the session. It will be ready when you upload the photo.

**Configuration panel fields**

The panel has four headings: **Units** (measurement system, angular unit, click value), **Setup** (image, calibration, bullet diameter, shot distance), **Range session** (linked session, its lot, and CBTO/COAL), and **Notes**.

| Field | Description |
|-------|-------------|
| **Calibration reference** | The two reference points and their real-world distance |
| **Bullet diameter** | Diameter of the bullet, in inches or mm. Used to measure ES and group size from the outer edges of the holes instead of their centres. Switching the unit converts the value. Linking a range session or lot fills it in from the load's bullet, or else its caliber. A diameter you typed is never replaced |
| **Shot distance** | The distance the target was shot at. Used to show MOA / MIL values |
| **Measurement system** | Imperial (inches) or Metric (centimetres) for linear statistics |
| **Angular unit** | MOA or MIL for angular statistics |
| **Click value** | Your scope's adjustment per click, in the angular unit. Used to work out how many clicks move your point of impact onto your point of aim |
| **Notes** | Optional free-text notes for this target |
| **Linked session** | Optional link to a range session (see [Section 7.1.7](#717-linking-to-a-range-session)) |
| **CBTO / COAL** | Read-only. Shown once the target is linked to a reload lot: the lot's CBTO, or COAL if there's no CBTO. Not shown for factory ammo. |

![Screenshot: Target Analysis configuration sidebar showing calibration, bullet diameter, shot distance, and measurement system fields](./images/targets-config-sidebar.png)

#### 7.1.3 Marking Impacts and Point of Aim

**Placing shots**

Choose **+ Impact** in the toolbar, then click each bullet hole. Each click places a numbered marker, in the order you place them.

To move a marker, drag it. The statistics update when you let go. Dragging doesn't work while the Pan tool is on, because it moves the image instead.

![Screenshot: magnified view while dragging a shot marker](./images/targets-loupe.png)

While you drag a marker, a reference point or the aim point, a magnified view appears in a top corner of the target. It shows the photo around the point, three shot radii each side, with a crosshair and the shot's ring. Use it to centre the marker on the hole. It moves to the other corner when you drag near it.

To remove a marker, right-click it or tap it with two fingers on a trackpad. You can also click it to select it, then press **Delete** or **Backspace**.

**Placing shots automatically**

**Auto Place** finds the bullet holes for you. It stays disabled until you set the reference points.

1. Calibrate the image and enter the bullet diameter (see [Section 7.1.2](#712-uploading-and-calibrating-the-image)).
2. Zoom and pan until the shots you want are on screen. Auto Place looks only at what's visible.
3. Click **Auto Place**. A ring over the image shows the progress. A large photo can take about 20 seconds.
4. Check the result, then click **Save**.

For best results, the holes should contrast with the target. Put a dark background behind a light target, and a light background behind a dark target.

What to expect:

- Each hole gets a numbered marker. The numbers don't show firing order.
- Calibration marks, QR codes, printed labels, and printed numbers and letters are ignored.
- A second shot that tore into a hole beside it gets its own marker.
- Running it again won't mark the same hole twice.
- A hole cut off by the edge of the screen is skipped, so zoom out if you want it included.
- Shots go into the selected group. If there are no groups yet, Group 1 is created. The button is disabled on the **All** tab when you have groups, and on the **Agg.** tab.
- For a sheet with several targets, zoom to one target and select its group. Then repeat for the next one.

**Ragged holes**

If a hole may hold more shots than Auto Place marked, it draws a dashed amber circle around it. A message above the image tells you how many there are.

Click inside a circle to add a shot. Click **✕** on the message to remove the circles. They aren't saved or printed.

> **Always check the result.** Auto Place can miss shots, mostly in tight groups, and a target with no circles can still be missing some. It can also mark something that isn't a shot.

**Setting the point of aim**

Choose **Set POA**, then click the point you aimed at (usually the centre of the bullseye). Windage, elevation, and POI distance are measured from this point.

If no point of aim is set, the group centre is used instead, so offsets show each shot's distance from the group centre.

To remove the point of aim, click **Clear POA**.

![Screenshot: Target canvas with numbered impact markers, POA marker, and toolbar mode selector buttons](./images/targets-canvas-impacts.png)

**Toolbar modes**

| Mode button | Function |
|-------------|----------|
| **+ Impact** | Click on the canvas to place a new numbered impact |
| **Set POA** | Click to place or move the point of aim marker |
| **Ref** | Click to place the two reference points for calibration |
| **Pan / Zoom** | Drag to pan the canvas; use the zoom buttons or scroll wheel to zoom in and out |

Next to the modes is the **Auto Place** button, described above. The toolbar also has **Zoom In**, **Zoom Out**, and **Fit**, and a **Print** button (see [Section 7.1.8](#718-printing-a-target)). Buttons are grouped: modes on one band, view tools (pan, zoom, crop, rotate) on another, and Export, Print, and Save on the right.

#### 7.1.4 Statistics Panel

The **Statistics** panel in the right sidebar shows metrics for the current view: all shots, one group, or the aggregate. You can collapse it. Values line up in one column across all sections. Hover over a value for a short explanation of what it measures.

A table in the bottom-right corner of the image shows the key numbers too. It lists the distance, extreme spread, enclosing circle, mean radius, 2σ and R95 radius, 2σ ellipse, width, and height. Each value shows in your length unit, MOA, and MIL. A line sample next to each row matches the overlay drawn on the target.

To move the table, drag it. Its corners turn orange when you hover over it. Each target keeps its own spot, so you can place it clear of the group. Click **Save** to keep the new spot. Prints use the same spot. On paper the table is white with dark text, and a little larger, so it stays readable when the photo is shrunk to fit the report. Its corners are rounded on screen and on paper.

Flyers are marked with a red triangle around the shot. On the **All** view of a target with groups, each group marks its own flyers.

**Exclude flyers.** Each target leaves its flyers out of every statistic. It's on by default; turn off **Exclude flyers (>2σ)** under the shot count to count every shot for that target, then click **Save**.
- The setting belongs to the target. Everywhere that target is measured follows it: its views, its report, the range report, the Performance tab and the ammo Data Sheet.
- A saved aggregate has its own switch, on by default, for its combined group.
- Flyers are found once, on the whole group. Shots that look like flyers after that stay in.
- The header shows how many were left out, for example *18 shots · 4 flyers left out*.
- Left-out flyers stay on the target, faded, in their group's colour.
- The group size a target saves to its Range Log lot follows the target's setting. A group size you typed in the Range Log yourself is never changed.

With 5 or more shots, a light blue **2σ ellipse** appears around the group. Like the 2σ circle, it should hold about 86% of future shots. Unlike the circle, it follows the shape of the group. A long, tilted ellipse means the shots string along that line. The table shows its long and short sizes.

![Screenshot: Target canvas with the stats table and a flyer marked by a red triangle](./images/targets-canvas-stats-table.png)

Detailed shot statistics.

![Screenshot: Target Analysis statistics panel showing shot count, extreme spread, mean radius, CEP50, windage and elevation offset rows](./images/targets-stats-panel.png)

#### Group geometry

These describe the size and shape of the group.

| Statistic | What it measures |
|-----------|-----------------|
| **Shots** | Number of impacts counted in this view |
| **Extreme Spread (ES)** | The distance between the two farthest-apart holes, centre to centre (or edge to edge when bullet diameter is set). The most common group-size measure. It's a **diameter**. Smaller is better. |
| **Smallest Enclosing Circle Ø (SEC)** | The diameter of the smallest circle around all the holes. ES depends only on the two worst shots; SEC reflects the whole group. It's always ≥ ES. |
| **Mean Radius (MR)** | The average distance from each shot to the group centre. Because it uses every shot, a single flyer affects it less than ES. It's a **radius** from the group centre. |
| **Figure of Merit (FoM)** | The average of the horizontal and vertical spreads. A quick check of whether the group is roughly round. |
| **Horizontal Spread / Vertical Spread** | The width and height of the group. A group much taller than it is wide points to vertical stringing. |
| **Horizontal SD / Vertical SD** | Standard deviation on each axis. A low vertical SD with a high vertical spread means the outlying shots sit at the extremes, a classic sign of inconsistent muzzle velocity. |
| **Radial SD** | Standard deviation of each shot's distance from the group centre. Low means the shots sit at similar distances from the centre. It isn't the σ used below. For a normal group it's about 0.66 σ. |
| **Max Radial Deviation** | Distance from the group centre to the farthest shot. |
| **Vertical String Ratio** | Vertical spread divided by horizontal spread. Above 1.5 it's highlighted as a stringing warning: the group is much taller than wide, often from inconsistent velocity, trigger timing, or recoil control. |

#### Probabilistic statistics

These use a statistical model to estimate where future shots will land if you keep firing this load. They need at least 5 shots, because smaller samples aren't reliable.

The model is the **Rayleigh distribution**. It fits a 2D impact pattern when horizontal and vertical errors are independent and similar in size, which is reasonable for a well-centred, accurate load. All values here are **radii** from the group centre, not diameters.

> **Radius vs diameter.** ES is a diameter (the full spread between two holes). CEP50, R95, and the sigma radii are radii (distance from the centre). So if R95 = 2.5 in, its circle is 5 in across, which should be larger than ES for a well-modelled group.

The scale parameter **σ** is estimated from your shots with σ = √(Σrᵢ² / 2n), where rᵢ is each shot's distance from the centre and n is the number of shots. Every value below comes from this σ.

| Statistic | What it means |
|-----------|--------------|
| **CEP50** | Circular Error Probable at 50 %: the radius around the group centre that should hold *half* of your future shots. Think of it as the median accuracy radius. Smaller is better. Value = σ × 1.177. |
| **R95** | The radius that should hold 95 % of future shots: everything but rare outliers. Value = σ × 2.448. |
| **2σ radius** | The circle that should hold about 86.5 % of future shots. Shots outside it count as **Flyers (>2σ)**. Value = σ × 2. |
| **3σ radius** | The circle that should hold about 98.9 % of future shots. Shots outside it count as **Flyers (>3σ)** and should be rare with a consistent load. Value = σ × 3. |
| **Flyers (>2σ)** | Shots farther from the centre than the 2σ radius (the model expects about 13.5 %). One or two in a 10-shot group is normal; more than two or three suggests an inconsistent load, or that the model doesn't fit well. |

#### Point of impact offset

Where the group centre landed compared with your point of aim. Without a POA, the group centre is used and all offsets are zero.

| Statistic | What it means |
|-----------|--------------|
| **Windage offset** | How far left or right the group centre is from the point of aim, with direction label. |
| **Elevation offset** | How far up or down the group centre is from the point of aim, with direction label. |
| **POI distance** | The straight-line distance from the point of aim to the group centre, combining windage and elevation. |
| **Clicks needed** | The scope clicks needed to move the point of impact onto the point of aim, based on your click value. Positive = right/up; negative = left/down. Hover over the clicks to see the click size used. |

Linear values use the measurement system set in the Configuration panel. Imperial shows inches. Metric shows mm up to 100 mm, then cm. With a shot distance set, MOA or MIL values appear in brackets next to them.

#### 7.1.5 Working with Groups

Groups let you sort the shots on one target by load, charge, or anything else. Each group has its own colour and statistics.

**Creating a group**

Click **+ Group** in the **Groups** section of the sidebar. The new group gets a default name and its own colour. Click the name to rename it.

Click a group to select it. The canvas highlights its shots and the Statistics panel shows its numbers.

**Assigning shots to a group**

New impacts go into the selected group. To move a shot, switch to **Edit** mode, click it, and pick a group from the selector that appears.

**Group colours**

Each group gets its own colour. Its markers, overlays (ES line, mean radius circle), and list row all use that colour, so you can tell the loads apart at a glance.

In the **All** view, the stats table on the photo shows each group in its own column, headed by its colour. With one group, the table is titled with that group's name. Printed reports show the same table.

![Screenshot: Targets canvas with two colour-coded groups and the Groups section in the sidebar showing each group's name and shot count](./images/targets-groups.png)

#### 7.1.6 Aggregate View

When a target has **two or more groups**, view tabs appear above the Statistics panel:

| Tab | Description |
|-----|-------------|
| **All** | Shows every impact in place; statistics treat them as one group |
| **Group name** (one per group) | Shows only that group's impacts; statistics are computed for that group alone |
| **Aggregate** | Moves each group so their centres line up, then stacks them. Statistics show the typical spread of one group, averaged across all groups |

**Aggregate** is handy when you've fired several loads at the same aiming point: it removes the offset between loads and shows only how tight each one is.

In the Aggregate view, flyers are found on all the groups stacked together and marked with a red triangle.

**Group comparison table**
Above the tabs, a small table lists every group side by side: shots, extreme spread, mean radius, and windage and elevation offset. It's the quickest way to compare several charges on the same target. Click a row to open that group. A group needs at least two shots to appear.

![Screenshot: Targets view selector tabs showing All, group tabs, and Aggregate; Aggregate tab active with re-centred impact overlay on the canvas](./images/targets-aggregate-view.png)

#### 7.1.7 Linking to a Range Session

In the **Configuration** sidebar, the **Linked session** field (under **Range session**) links this target to a range session. Click it to search your sessions by date, firearm, distance, or lot number. Each session also shows the ammo, its charge, and the date on a second line. Search matches that line too.

**Automatic link.** A photo of a sheet printed with **Marks** and a journal lot is linked for you. With **QR** on, the app reads the lot from each target's QR, and picks the range session where that lot was fired. If the lot was fired more than once, it picks the session from the day the photo was taken. On a sheet with several targets, crop the photo to one target first. Without the QR label, or on sheets printed before 2.21.1, the app uses the lot the sheet holds now. Check the link, and change it if needed.

Once linked:
- An arrow button next to the session takes you to it in the Range Log.
- The session's ammo, charge, and date show under the field, as in the list.
- The linked lot's **CBTO** (or **COAL** when no CBTO is recorded) appears below the session, and in the printed target's Lot ammo.
- In the Range Log, the linked session gets a **target icon**. Click it to come back here.
- The link follows its lot. It stays on the right lot when you edit, combine or split the session. If you remove the lot or delete the session, the target is unlinked. It stays in Targets.
- **Printing** the linked range session adds this target's image and key statistics automatically (see [Section 7.1.8](#718-printing-a-target) and [Section 6.2](#62-managing-range-sessions)).

![Screenshot: Notice after loading a marked photo, linked from the code printed on the target](./images/targets-auto-link.png)

Linking target to session manually.

![Screenshot: Configuration sidebar session field with a session selected and the navigate button visible](./images/targets-session-link.png)

#### 7.1.8 Printing a Target

Click **Print** in the target toolbar to open the **Target Report**. It's in the same style as the range report and the ammo data sheet, and the dialog shows it exactly as it prints, on one page. The **Binder** switch adds room for punched holes (see [6.2](#62-managing-range-sessions)).

The report includes:
- The target name, date, distance, shot count and the view label (group name or "All Groups"), with your notes.
- A strip with the extreme spread and mean radius, plus the average velocity and velocity SD when the target is linked to a range session.
- **Lot ammo**, when the target is linked to a lot: the load, the recipe with ✱ next to values changed for this lot, the lot number, when the lot was pressed, its size, the rounds fired, and the range, Journal and load notes.
- **Velocity**, when the lot has a shot string: each shot in order, or the spread of speeds, with the speeds listed below.
- The marked-up target: impact circles, shot numbers, the stats table on the photo, and the group overlays.
- Where the group hit, e.g. *Center hit 0.98 in low, 0.11 in left of aim*, plus flyers and vertical stringing.
- Beside the target, the **Range session** (firearm and session date) and **Velocity details**: the number of shots, the slowest and fastest shot, the median, and the CV (the SD as a share of the average). Below them, the bullet diameter.
- The full statistics in four columns: group geometry, point of impact, dispersion and probabilistic.

At the top of the dialog, **Highlight** picks whether the length or the angle leads (e.g. inches or MOA). **Velocity** switches between **Per shot** and **Distribution**. The app remembers both choices. **Photo opacity**, next to them, fades the photo so the markings stand out.

With several groups, the active view (All, one group, or Aggregate) is what gets printed.

An **aggregate** prints the same report. It lists its source targets, and when the sources are linked to range sessions it shows their session details. It also shows the **Lot ammo** card when every source fired the same lot, and the **Velocity** card with their shot strings joined together.

> The **range report** from the Range Log also shows each lot's linked target; see [Section 6.2](#62-managing-range-sessions).

![Screenshot: Printed target output showing annotated target image with overlay graphics and key statistics table](./images/targets-print-output.png)

#### 7.1.9 Aggregating Groups Across Targets

The **Aggregate View** (Section 7.1.6) combines groups on one target. To combine groups from *different* targets, for example several loads each shot on its own target, create an **Aggregate**: a saved record listed with your targets.

**Creating an aggregate**
Click **+ Aggregate** above the target list, name it, and pick two or more targets that each have at least one group. Aggregates are listed in their own section above your targets.

**Viewing an aggregate**
An aggregate opens read-only. Every included group is placed on a blank canvas, each centred on itself (like the single-target Aggregate view) and coloured by group, with combined statistics and a scale ruler. Photos aren't shown, only the shots. Flyers of the combined group are marked with a red triangle.

You can change two things here:
- **Included Groups**: a checklist of every group in the aggregated targets. Untick a group to leave it out; at least one must stay. Your choice is saved.
- **Imperial / Metric**: the same toggle as elsewhere, also saved.

You can also rename or delete the aggregate (🗑 on its list row). The targets themselves are never changed.

The group comparison table (see [7.1.6](#716-aggregate-view)) appears here too, with each group's shots, extreme spread, and mean radius. Windage and elevation are left out, since the groups are re-centred.

**Stays in sync automatically**
An aggregate doesn't copy data; it reads its targets live. If you add an impact, move a shot, or change a group on any of them, the aggregate shows it the next time you open it. If a target is deleted, the aggregate drops its groups and keeps the rest.

**Printing**
Click **Print** in the aggregate's toolbar. The printout matches a regular target, with a header listing the source targets.

![Screenshot: An aggregate's read-only view showing pooled, color-coded groups from two different targets, the Included Groups checklist, and combined statistics](./images/targets-aggregate-cross-target.png)

---

### 7.2 Target Generator sub-tab

The **Target Generator** lets you design your own printable target sheets. Set the scoring rings, layout, and annotations, then print. Sheets are saved, so you can reprint or duplicate them any time.

Click **New Target Sheet** to open the designer. It has two panels:
- **Left**: the settings for the sheet
- **Right**: a live print preview

![Screenshot: Target Generator sub-tab showing saved sheet cards with ring colour previews, sheet names, and action buttons](./images/target-generator-list.png)

#### 7.2.1 Creating a Target Sheet

Click **New Target Sheet** in the page header to open the designer with a blank sheet. Below the **Name**, the settings are grouped: **Page**, **Shape & Rings**, **Target Size & Grid**, and **Annotations**.

| Field | Description |
|-------|-------------|
| **Name** | A name for the sheet, e.g. *100 yd Load Workup* or *50 yd Pistol*. Shown on the sheet card. |
| **Page Size** | Letter, A4, or Legal. A new sheet starts on the **Paper Size** in Settings; change it here for this sheet. |
| **Orientation** | Portrait or Landscape. |
| **Columns × Rows** | Number of targets across and down the page. The limit is what fits on the page at the target size, up to 10 each. A 2 × 3 layout prints 6 targets per page. |
| **Shape** | Target shape: Circle, Square, Diamond, or a USPSA, USPSA A zone, or IPSC silhouette. A silhouette has one ring per scoring zone (A, C, D). |
| **Annotations** | Five switches: **Load**, **Gun**, **Results**, **QR** and **Marks**. See [7.2.4](#724-annotations). Turn off all of them to print a bare target. |
| **Annotations: Position** | Inside the rings, below the target, or None. None hides every label and QR code. |

Click **Save Sheet** to save or **Cancel** to discard. The **Print** button in the designer header opens the print dialog.

**Templates**

Click **Templates** in the page header to start from a ready-made target. Pick one, and the designer opens with it as a new sheet. Change anything you like, then click **Save Sheet**. Click **Cancel** to go back to the templates, right where you left off, and look at another.

| Group | Targets |
|-------|---------|
| **Rifle** | 50 m / 50 yd smallbore, 100 yd reduced 200 yd, 100 yd reduced 600 yd |
| **Benchrest** | 22 LR score at 50 yd, out to the 3 ring (12 bulls a page), and 100 yd (6 bulls a page), with the ring sizes of the IBS rimfire rules. 22 LR practice cards in the ARA style, Unlimited (25 bulls plus sighters) and Factory (25 bulls), both in blue |
| **Pistol** | 25 yd timed & rapid fire, 25 yd slow fire, 20 yd slow fire, 50 ft slow fire, 50 ft timed & rapid fire |
| **Training** | Sight-in grid, dot drill, diamonds, USPSA and IPSC silhouettes at 1/3 scale, USPSA A zone at 95% (90% if it doesn't fit the page) |

Match targets print at true size, with the scores in the rings. A target bigger than the page shows its centre: the outer rings stop at the target's edge. The Load, Gun, Results and QR switches work as on any sheet, so each target can carry your load, firearm and QR code.

These are practice copies. They aren't valid for sanctioned matches. A full IBS match card is larger than Letter or A4, so those templates print fewer bulls a page, at true size, with no sighter bulls.

The USPSA and IPSC silhouettes print in cardboard colour, with the A, C and D zone lines and letters. The USPSA A zone prints at 95% on A4. It doesn't fit on Letter at 95%, so there it prints at 90%. The template name shows the scale.

![Screenshot: Printed USPSA silhouette and A zone practice targets](./images/target-generator-silhouettes.png)

Target template dialog.

![Screenshot: Target Templates dialog with rifle, pistol and training targets](./images/target-generator-templates.png)

Target designer.

![Screenshot: Target Sheet designer, left configuration panel with sheet settings and ring controls, right panel showing real-time print preview of the target layout](./images/target-generator-designer.png)

#### 7.2.2 Configuring Rings

Each target has concentric scoring rings. Ring 1 is the centre; higher numbers are further out. A target has between **2** and **12** rings.

A silhouette has one ring per scoring zone instead: A, C and D. You can change their colours, but not add or remove zones. **Overall diameter** becomes **Width**, the ring step is hidden, and **Numbers** becomes **Letters**.

![Screenshot: Shape and Rings settings for a USPSA silhouette](./images/target-generator-silhouette-rings.png)

For each ring, configure:

| Option | Description |
|--------|-------------|
| **Color** | Black, white, red, orange, yellow, green, blue, grey, light grey, silver, or cardboard. Mix colours for high-contrast scoring zones. |
| **Ring lines** | Turn on to draw a thin line (0.5 mm) between rings, in a colour you pick from the same palette. It separates rings of the same colour and makes scoring edges easier to read. Black lines turn white inside a black area. |
| **Outer edge** | Turn on to draw a line on the edge of the outermost ring. It works with or without ring lines and has its own colour. |
| **Overall diameter** | The outer diameter of the outermost ring (in inches or mm). |
| **Ring step** | The gap between ring edges, which sets how wide each scoring band is. In mm, it shows two decimals. A template keeps its own ring sizes until you change the ring step, which spaces the rings evenly. |
| **Numbers** | Shown for templates. Prints each ring's score on the target. On a silhouette it's called **Letters** and prints the zone letters. |
| **Bullseye** | Marks the centre ring on any circle, square or diamond target. **X** prints an X. A centre too small for a readable X goes without. **Dot** prints a small aiming dot, like the ARA cards. It is at least 0.05 in wide. On a template, the mark replaces the centre score, with the numbers on or off. Silhouettes don't have it. |

The **in / mm** dropdown switches units; all diameters convert automatically.

The preview on the right updates as you go.

#### 7.2.3 Layout, Page Size, and Grid

**Layout**

Columns and rows set how many targets fit on a page. Use a dense layout (e.g. 3 × 4 = 12 targets) for small pistol targets or load-development series, or 1 × 1 for a single large rifle target.

**Page size**

A new sheet starts on the **Paper Size** in Settings. Each sheet keeps its own page size, so you can pick Letter, A4 or Legal for it in the **Page** section.

**Grid overlay**

Turn on **Show Grid** to print a grid over each target, a handy reference for judging point of impact. Set the **grid cell size** in the same unit as the ring diameters. The **crosshair** (centre lines) has its own toggle. Its colour follows the outer ring: dark lines on light rings, light lines on black and dark grey rings.

Targets and their labels sit centred on the page as one block, with or without **Marks**.

#### 7.2.4 Annotations

When any switch is on, each target on the sheet gets its own annotation block. Set **Position** to **None** to print plain targets: no labels, no QR codes, and no room kept for them. The switches are greyed out until you pick another position. A 2 × 3 sheet has six, labelled *Target 1*, *Target 2*, and so on. Fill them in before printing so the details are already on the sheet.

Each annotation has a **mode toggle**:

| Mode | Fields |
|------|--------|
| **Handload** | **Journal Lot** (searchable dropdown from your journal entries, newest first), **Load** (a short description, shown only when no lot is picked), Firearm, Shots, Distance, Notes |
| **Factory** | **Factory Ammo** (searchable dropdown of your factory loads in My Ammo), **Cartridge** (typed, shown only when no ammo is picked), Lot #, Firearm, Shots, Distance, Notes |

Firearm and Shots share a row, right above Distance and Unit.

**Sheets with several targets**

The date, distance, shots, firearm and notes are the same for every target, so they print once, in a strip under the targets. The designer shows them in a **Whole sheet** block. Each target keeps only its load.

**Load per target** is off on new sheets. The load, its QR code and one set of results print once, in the strip, and the targets print just their rings. Turn it on when each target shoots a different load. Each target then prints its own lot, QR code and results, which suits load development.

![Screenshot: Multi-target sheet with the shared strip under the targets](./images/target-generator-shared-footer.png)

Group size, average velocity, and SD are **not** entered here, since you won't know them before shooting. They print as blank labelled fields (e.g. *GRP:*, *VEL:*, *SD:*) for you to fill in at the range.

To move an annotation box, drag it in the preview. Its corners turn orange when you hover over it. Inside the target, it moves anywhere. Below the target, it slides left and right, and down into any free space on the page. The target moves up a little to stay centred. Each target keeps its own spot, and the print matches. Click **Save Sheet** to keep it.

![Screenshot: Annotation dragged down into the free space below the target](./images/target-generator-label-drop.png)

Every label prints **DATE**, **DIST**, **SHOTS** and **NOTE**, filled in or blank to write in. The switches control the rest:

| Switch | Prints |
|--------|--------|
| **Load** | The load: a lot's components, a factory box's cartridge and lot, or the load name you typed |
| **Gun** | The firearm |
| **Results** | Blank **GRP**, **VEL** and **SD** fields to fill in at the range |
| **QR** | A small label for the field instead. It always shows the load and the gun, so **Load** and **Gun** are greyed out. The heading is the lot number, the factory cartridge, or the load name you typed. A blank **LOAD:** or **GUN:** is for writing in. The QR holds just that: the lot or load name and the firearm. A target with no lot, no load name and no firearm has no QR. A long cartridge or load name gets smaller, down to 3.5 mm, then ends in **…**. On small targets the label gets more compact, so it stays within its target. |
| **Marks** | Calibration marks in the page corners and a small code. They let Target Analysis set the scale, straighten the photo and link the range session on its own (see [7.1.2](#712-uploading-and-calibrating-the-image)). |

Text that's too long, like a long firearm name, is shortened with an ellipsis.

Every sheet carries the app's logo and name, small, in the bottom-left corner. Auto Place ignores them.

![Screenshot: Printed target with the QR label and calibration marks](./images/target-generator-qr-label.png)

Dense target sheet with 4 x 2 targets.

![Screenshot: Dense target sheet with compact QR labels](./images/target-generator-compact-qr.png)

Manual load entry without selecting it from my ammo. Each target can have its own load or apply the same load to all of them.

![Screenshot: Load field for a reload with no lot, and the LOAD: label it prints](./images/target-generator-load-label.png)

**Target QR.** With **QR** on, each target's QR starts with its lot, e.g. *RT1 LOT 108*. Point your phone camera at it to see which lot and firearm the target is for. Reuse one sheet for every lot of a range trip: pick the lot, print, and repeat. Each print keeps its own lot.

**Filling multiple targets quickly**

- **Apply to all**: on the first target. Copies Target 1's annotation to every other target, for sheets where all targets share the load and firearm.
- **Copy prev**: on every other target. Copies the target before it, handy for load-development series that differ in one field.

![Screenshot: Target Sheet designer annotation section showing the Handload/Factory mode toggle, journal lot dropdown, firearm and distance fields, and the Apply to all button](./images/target-generator-annotations.png)

#### 7.2.5 Managing Target Sheets

Saved sheets appear as cards. Each card shows:
- A thumbnail of the printed page, with every target in place
- Sheet name, page size, columns × rows layout, and shape
- **Ring colour swatches** and the last updated date

To change the order, drag a card to a new spot. The app remembers the order. New and duplicated sheets go first.

Each card has three action buttons:

| Button | Action |
|--------|--------|
| ⧉ Duplicate | Copies the sheet with all its settings, handy for a variant with different ring sizes or colours. |
| 🖨 Print | Opens the print dialog without opening the designer. |
| 🗑 Delete | Removes the sheet for good (you'll be asked to confirm). |

Click the card to reopen the sheet in the designer.

![Screenshot: Target Generator sheet list showing saved sheet cards with ring colour swatches, sheet name, layout summary, and duplicate/print/delete action buttons](./images/target-generator-cards.png)

#### 7.2.6 Printing a Target Sheet

Click **Print** on a sheet card, or in the designer, to open the print dialog.

The dialog shows:
- Sheet name, page size, orientation, number of targets, and shape
- A preview of the whole page, scaled down. It's the print page itself, so it shows exactly what prints.

Click **Print Sheet** to send it to your printer. Targets print at true size.

The bottom-left corner prints a small Reloading Tracker credit, with a QR code to the website. Auto Place ignores it. To leave it off, turn off **Credit on Printouts** in Settings (see [Section 12](#12-settings--about)).

---

## 8. Performance

The **Performance** tab answers one question: *which load shoots best?* It puts every load you have fired side by side, reloads and factory ammo alike, with bars you can compare at a glance.

Open it from the tab bar. You can also jump straight to one load:
- In **My Ammo**, open a load's **⋯** menu and pick **Performance**.
- In the **Range Log** statistics, hover a **Rounds by Load** card and click its Performance button.

The tab then shows just that load. Add more loads, or click **Clear filters** to see them all.

![Screenshot: Performance tab showing the filters, summary bar, best-of tiles, and the load list with velocity, SD, group and mean radius bars, one load opened to show its sessions](./images/performance.png)

### What makes a row

Each row is one load at one charge and one COAL (or CBTO). A ladder test shows one row per charge.

A row gathers every Range Log lot fired with that load. A lot needs its load picked in the Range Log; lots without one are left out.

Groups come from two places:
- **Target photos**: when a target is linked to the lot (see [Section 7.1.7](#717-linking-to-a-range-session)), its measured groups are used.
- **Range Log**: a lot without a target uses the group size you typed in the Range Log. It has no mean radius.

A linked target writes its group size back to the lot, so the same group is never counted twice. Targets not linked to a lot are left out. With no filter on, the note under the list tells you how many. A filtered view doesn't mention them: without a lot they have no load, caliber or firearm to match.

### Filters

Filters combine. Each one narrows the list.

| Filter | What it does |
|--------|--------------|
| **Caliber** | Only loads of that caliber |
| **Firearm** | Only lots shot with that firearm |
| **All / Reloads / Factory** | Reloads, factory ammo, or both |
| **Select loads** | Tick the loads to compare just those. The list stays open, so you can tick several in a row, and the search narrows it. Ticked loads are listed first when you open it. Click a ticked load to untick it. Each picked load shows as a chip on the line below; click × to remove it |

**Clear filters** resets them all. A filter only offers choices that still have results. Your filters stay while the app is open, even when you open a target and come back. They are cleared when the app starts.

### Units

- **MOA / in** (or **MIL / cm**): shows groups as an angle or a size. Angles are the default, so targets shot at different distances compare fairly.
- **Imperial / Metric**: shared with the Range Log (see [Section 6.1](#61-logging-a-range-session)). It sets velocity and group units.

The app remembers both choices. **MOA / in** is shared with the reports' **Highlight** switch.

### Summary bar and tiles

The summary bar counts the loads, sessions, dates, rounds fired and groups measured. When every lot comes from one firearm, it names it.

Three tiles show the best load for each measure:
- **Tightest group**: the smallest average group
- **Lowest SD**: the most consistent velocity
- **Fastest**: the highest average velocity

Click a tile to jump to that load in the list. Its row lights up for a moment. In the list, each winning figure is shown in blue.

When some loads have few groups or few chrono shots, a short note reminds you to read the ranking loosely.

### The load list

| Column | Source |
|--------|--------|
| **Load** | Load name, with bullet, charge and COAL or CBTO below. Factory ammo has a **Factory** badge |
| **Shots** | Chrono shots across the row's lots |
| **Avg fps** | Average velocity, with a bar. Shot strings are joined, then calculated again |
| **SD** | Standard deviation of velocity, with a bar |
| **ES** | Extreme spread of velocity |
| **Group** | Average group size, with a bar |
| **Mean R.** | Average mean radius from the target photos, with a bar |

Each group on a target counts on its own. A target without groups counts as one group.

The thin line over the group and mean radius bars runs from the best group to the worst. On the velocity bar it runs from the slowest shot to the fastest; it needs a shot string. Velocity bars start just under the slowest shot in view, not at zero, so loads of similar speed can be told apart. Filter to one caliber for the clearest picture. When two loads' lines overlap, they are not clearly different yet. The min–max is written under the bar. Hover the bar to see the figures.

All bars in a column share one scale. For SD, group and mean radius, a shorter bar is better.

Click a column header to sort by it. Click again to reverse. The list starts sorted by group, smallest first.

### Seeing each session

Click a row, or its chevron, to see what is behind it. There is one line per target, and one per lot that has no target. Each line sits under the same columns:
- Date and target name (or lot number), with the firearm, distance and how far the group centre landed from your point of aim (when you set one). A group typed in the Range Log says **group entered by hand**.
- Shots, average velocity, SD and ES of its Range Log lot
- Group size and mean radius of each of its groups

Each line ends with three buttons:
- **Target** (a target with an arrow) opens the target in Target Analysis. It only shows when the line has a target.
- **Open** (↗) opens the session in the Range Log.
- **Range report** (a page with a chart) shows the session's range report, the same one the Range Log prints (see [6.2](#62-managing-range-sessions)).

### Printing the report

Click **Print Report** at the top of the tab. A preview opens, in the same style as the other reports. Check it, then click **Print Report** again. The **Binder** switch adds room for punched holes (see [6.2](#62-managing-range-sessions)).

The report prints what you see:
- Only the loads that match your filters, listed as chips at the top
- In the order you sorted them
- In your units, with MOA or inches as you chose

It shows the summary, the three best-of figures and the load list with its bars. Rows holding a best figure are highlighted. A short list shrinks a little to fit one page. A long list prints at full size over several pages, with the column titles on each page.

![Screenshot: Performance analysis full view](images/performance-analysis.png)

---

## 9. Cost Analysis (Break-Even)

**Cost Analysis** compares the running cost of reloading, including equipment, with buying factory ammo. It shows when reloading becomes cheaper overall.

![Screenshot: Cost Analysis tab: full view](images/cost-analysis.png)

### 9.1 Load Selection

The left column lists your reload and factory entries.

By default, both use **checkboxes**. Check the entries to include in the averages; if none are checked, **all entries of that type are included**. Your selection and round counts are saved.

Retired ammo is hidden from the list. Turn on the **Retired** switch at the top of the panel to see it. Hidden retired ammo still counts in the analysis.

Each entry fits on one line: checkbox, name, and cost per round. In **Rounds** mode a reload shows its name on the first line. Below it you see the rounds you typed, the Journal rounds (the blue **+N**), and the total, then the cost per round. The total cost of those rounds sits on the right, so you can compare loads down the list. Reloads with no rounds are dimmed and show a dash instead of a total. A small thumbnail appears next to the name: the ammo's own photo, or else the photo of a reload's linked bullet (see [3.3](#33-linking-inventory-to-loads)).

Click a load's name to open its details: caliber, COAL/CBTO, and for reloads the powder, bullet, primer, and brass, each with its photo from My Components when it has one (the type icon otherwise). Ammo with its own photo shows it at the top. This is the same dialog you get by clicking a load name in the Journal.

![Screenshot: Load Selection panel with checkboxes](./images/load-selection.png)

For reloads, you can switch to **Rounds** mode with the switch at the top of the panel. In this mode:

- Reloads take a round count instead of a checkbox.
- The reload cost becomes a **weighted average** based on those round counts.
- Factory ammo still uses checkboxes.

![Screenshot: Load Selection panel with costs](./images/load-selection-costs.png)

**Journal integration in Rounds mode**

Rounds you log in the **Journal** are added here automatically. The number next to each reload's input is its *effective total*: what you entered (your pre-journal baseline) plus your journal rounds.

This is useful if you reloaded before you started the journal. Enter your earlier round count as a baseline. The journal adds to it. Starting fresh? Leave it at zero.

### 9.2 Equipment Costs

The right column holds your one-time equipment costs (press, dies, tumbler, scale, and so on).

- Type a name and price in the **New item** row and press **Enter** or click **+** to add it.
- Click **✕** to remove an item.
- The running **Total Equipment Cost** is shown at the bottom.

This total is an upfront cost that your per-round savings must pay back before reloading comes out ahead.

Turn off the **Include** switch to leave it out.

![Screenshot: Equipment Costs panel with several items entered](./images/equipment-costs.png)

### 9.3 Reading the Chart & Stats

The **stats bar** in the middle column shows the main values behind the break-even calculation:

| Stat | Meaning |
|------|---------|
| **Avg Reload Cost** | Average cost per round across selected reload entries |
| **Avg Factory Cost** | Average cost per round across selected factory entries |
| **Savings per Round** | Factory average minus reload average |
| **Break-Even Point** | Number of rounds until cumulative savings cover total equipment cost |

In **Rounds** mode, more progress values appear:

| Stat | Meaning |
|------|---------|
| **Reload Rounds Logged** | Total effective rounds (manual baseline + journal) across all reload recipes |
| **Rounds Remaining** | How many more reload rounds are needed to reach break-even |
| **Total Savings So Far** | Savings so far from your reload rounds, minus equipment when **Include** is on |

The **chart** below plots two lines:
- **Reload line**: total spend, starting at your equipment cost and rising more slowly than factory because each round is cheaper.
- **Factory line**: total spend at factory prices, starting at zero.

Where the lines cross is the **break-even point**, marked on the chart. After that, every round you reload saves you money.

In **Rounds** mode, the chart also marks your **current position**, based on your total reload rounds, so you can see how close you are.

If reloading costs more per round than factory, the lines never cross and a warning appears.

![Screenshot: Break-even chart showing the intersection point](./images/analysis.png)

---

## 10. Cost Comparison

Use **Cost Comparison** to compare the cost of reload and factory entries.

![Screenshot: Cost Comparison tab with entries selected](./images/comparison-selection.png)

**Select entries**

Click an entry to select or clear it. Reloads appear in green and factory ammo in amber. Select as many entries as you want.

Retired ammo is hidden. Turn on the **Retired** switch in the header to show it and include it in the comparison. Hidden retired ammo is left out of the results.

**Read the comparison**

With entries selected, you will see:

- A **bar chart** of cost per round for every selected entry.
- A **cost table** with totals for 50, 100, and 1,000 rounds for each entry.
- A **Difference** section (with at least one reload and one factory entry selected) showing how much cheaper your reload is per round and per 50, 100, and 1,000 rounds.
- An **Average Reload vs Average Factory, by Caliber** table. For each caliber, it averages the reloads and factory ammo you selected, so reloads are only compared with factory ammo of the same caliber. Calibers you selected that have only reloads or only factory ammo are listed below the table.

Use the **Search** box above the selection list to filter by name, caliber, type, or component.

![Screenshot: Cost Comparison: bar chart and difference table](./images/cost-comparison.png)

![Screenshot: Cost Comparison: difference table](./images/cost-break-down.png)

---

## 11. Guided Tour

Open **About** and click **Start Guided Tour**.

The tour is short. It shows each section in workflow order, plus the key workflows: logging a session from journal lots, the Field Sheet, Auto Place, and linking a target to a range session. It ends with backing up your data.

The tour runs on its own the first time you open the app. After an update, it shows only what's new, if anything.

Close the tour at any time.

---

## 12. Settings & About

The top right of the header has an **About** button and a **Settings** button.

**Settings**
- **Follow System Theme**: matches your device's light or dark mode
- **Caliber Color Edge**: shows the caliber color as a thin line on ammo and component cards. It is on by default
- **Currency Symbol**: changes the currency shown in cards, tables, and analysis
- **Decimal Places**: sets decimals for per-round costs and powder or shot stock. The app keeps the full value and only rounds what you see. Box totals always show two decimals
- **Paper Size**: sets **Letter** or **A4** for printed reports and new target sheets. The binder holes follow the paper size
- **Save Photo Location**: keeps the GPS location stored in target photos. Turn it off to remove the location when you load a photo
- **Credit on Printouts**: prints a small Reloading Tracker credit on box labels and target sheets, so other shooters can find the app. Target sheets also get a QR code to the website. It is on by default

![Screenshot: Settings showing the configuration of the application](./images/app-settings.png)

The app starts in the **dark theme**. With **Follow System Theme** on, it follows your operating system. The theme toggle in the header switches back to manual light/dark mode.

**About**

About shows the version, author, and license. It links to:

- the user guide and the website, [fmalpartida.github.io](https://fmalpartida.github.io)
- the latest desktop version
- GitHub Discussions, for questions and feature requests

Use **Start Guided Tour** to run the tour again (see [Section 11](#11-guided-tour)).

![Screenshot: About window showing the version and the four links](./images/about-dialog.png)

---

## 13. Import & Export

Save your whole library to a file, restore it later, or move it to another computer. This includes ammo, tax defaults, equipment costs, load selections, components, journal entries, range logs, firearms, targets, and photos.

**Exporting**
Click **Export** in the top bar. A `.zip` file with all your data and photos is downloaded.

**Importing**
Click **Import** and choose an exported `.zip` file (or a `.json` file from an older version). A dialog tells you whether a backup will be made first (see Auto-backup below). Confirm to continue. The file's data replaces your current library.

> **Warning: Import replaces your current data.** Export first to keep the existing entries, or turn on Auto-backup in Settings to save a backup before every import.

**Auto-backup**
In **Settings**, **Auto-backup on import** downloads a backup `.zip` of your current data before an import replaces it. It's on by default. If you turn it off, imports can't be undone.

**Backward compatibility**
Exports from earlier versions (`.json` files) still import. They do not include target photos. Everything else is restored.

![Screenshot: Export and Import buttons in the navigation bar](./images/header-tabs.png)

---

## 14. Tips & Notes

- **Your data lives on your device.** Nothing is stored online, so **Export** regularly to keep a backup.
- **Prices drive every cost.** Results are only as good as the prices you enter. Update them when you buy a new batch.
- **Set a realistic brass reuse count.** Most cases last 5 to 10 reloads. A count of 1 treats every case as single-use and inflates your cost per round.
- **Define shared components once.** If several loads use the same powder or primer, add it to My Components and link it. One price update reaches every load.
- **Keep component lot numbers current.** Update a component's **Lot #** when you open a new jug or box. If SD or point of impact suddenly changes, you can trace it to a lot change.
- **Reload stock comes from the Journal.** Rounds count only if they're in a Journal lot and logged with **From Journal** in the Range Log. Log older ammo as a Journal entry so it counts.
- **Factory stock starts from what's on your shelf.** When you start tracking, add the boxes you have now; earlier Range Log sessions don't count. After that, add boxes as you buy them. To fix a mistake, add a negative number of boxes.
- **Brass overrides match by name.** Stock deduction looks for a brass item with exactly the override's name. If the names differ, the brass isn't deducted.
- **Use From Journal for workup lots.** Range results only reach the Charge Workup chart when you log the lot with **From Journal**, not **Reload**.
- **Already reloading before the Journal?** Enter your earlier round count as the baseline in Cost Analysis **Rounds** mode. The Journal adds to it from there.
- **Star your best range sessions.** The starred filter gives you a shortlist of proven loads, and their Journal lots are starred too.
- **Enter the bullet diameter on targets.** ES is then measured edge to edge, the way you'd measure with calipers. Link the range session and it fills in for you.
- **Searches stay put.** What you type in a tab's search box stays there when you switch tabs or open a dialog. It clears when you clear it or restart the app.
- **Decimals use a point.** Every number field takes "." as the decimal point, whatever your computer's region. A "," you type turns into ".". Click the small arrows in the field, or press the up and down arrow keys, to step the value.
- **Archive instead of deleting.** Lots, components, and firearms you no longer use can be archived. They keep their history and can be restored any time.

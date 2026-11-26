<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Jajaho/zotero-citation-graph/images/offline-strategies-dark.gif">
  <img src="https://raw.githubusercontent.com/wiki/Jajaho/zotero-citation-graph/images/offline-strategies-light.gif" width="880" alt="One reference list read five ways: each strategy marks what it reads in an entry and draws the edge it finds">
</picture>

Citation Graph for Zotero finds citations without going online. It reads the PDFs you already have and looks for the traces a citation leaves in them. A publisher may hide a link behind a reference, print a DOI, spell out a title, or give only the journal, volume and page. Each trace has its own **strategy**. Each strategy catches citations the others miss, and each one is more or less sure of what it finds.

| Strategy | Name in the sidebar | Reads | On by default | Finds papers you don't hold | Confidence |
|---|---|---|---|---|---|
| [`pdf-links`](#pdf-links) | PDF links | DOI links embedded in the PDF | yes | yes | 0.95 |
| [`text-doi`](#text-doi) | DOIs in text | DOIs printed in the reference list | yes | yes | 0.9 |
| [`title-match`](#title-match) | Title match | Titles of your papers in the reference list | yes | no | 0.4–0.8 |
| [`locator-match`](#locator-match) | Journal locator | Journal, volume and first page | yes | no | 0.5–0.85 |
| [`ref-strings`](#ref-strings) | Parsed references | Every reference entry, parsed | **no** (opt-in) | yes | up to 0.9 |

All five run on your machine and send nothing anywhere. The only strategy that goes online is OpenAlex, which is off by default. See [[Privacy and Network Use|Privacy-and-Network-Use]].

## Before any of them run

- **The PDF needs a text layer.** Scanned pages without OCR give the strategies nothing to read. An item with no PDF still shows up as a node, but it has no outgoing edges.
- **The text comes from Zotero's own index.** Four of the five strategies (all except `pdf-links`) read the full text Zotero has already extracted for its search. If a PDF isn't indexed yet, they can't see it.
- **Most of them work on the reference section.** It's the text after the last "References" (or "Bibliography") heading. If no heading is found, the plugin guesses the section from numbered entries or the end of the document. Edges found in a guessed section get a lower confidence.

## How confidence works

Every edge records which strategies found it and how sure each one was. In the sidebar's *Referencing Strategies* section:

- **Min confidence** hides edges below the threshold.
- **Colour edges by strategy** colours each edge by the strongest strategy that found it.
- Unticking a strategy hides the edges that **only** that strategy found, without rebuilding the graph.

When several strategies agree on an edge, it's well supported. An edge found only by `title-match` is the first one to check by hand.

---

## pdf-links

**Follows the DOI links a publisher embeds in the PDF.** On by default · confidence 0.95

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Jajaho/zotero-citation-graph/images/strategy-pdf-links-dark.gif">
  <img src="https://raw.githubusercontent.com/wiki/Jajaho/zotero-citation-graph/images/strategy-pdf-links-light.gif" width="880" alt="pdf-links in four steps: read the link annotations, take their addresses, keep the DOIs, look each one up">
</picture>

1. **Links:** read the PDF's link annotations, the clickable areas a publisher puts on the page.
2. **Addresses:** take the address each link points to.
3. **DOIs:** keep the DOI inside each address. Drop the resolver (`https://doi.org/`), decode it and lower-case it.
4. **Look-up:** look each DOI up among the papers you hold. A match draws an edge. A DOI you don't hold becomes an outside reference, if *Outside refs* is on. A link to the paper's own DOI is skipped.

**Strengths:** It's the most precise offline signal. The DOI was put there by the publisher's typesetter, not guessed. On the sample library, PDFs carried about 14 times more DOIs as links than as visible text.

**Limits:** It depends on the publisher. Links are plentiful in APS, Nature, AIP and IOP papers, and sparse to absent elsewhere. A PDF whose only DOI link points to itself is publisher boilerplate and is ignored.

---

## text-doi

**Picks up the DOIs printed in a reference list.** On by default · confidence 0.9

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Jajaho/zotero-citation-graph/images/strategy-text-doi-dark.gif">
  <img src="https://raw.githubusercontent.com/wiki/Jajaho/zotero-citation-graph/images/strategy-text-doi-light.gif" width="880" alt="text-doi in four steps: find the reference section, undo line breaks, pick out DOIs, look each one up">
</picture>

1. **References:** find the reference section in the text Zotero has already extracted.
2. **Line breaks:** undo the line breaks, so a DOI that wrapped onto the next line is whole again.
3. **DOIs:** pick out everything shaped like a DOI (`10.`, four to nine digits, a slash, then the rest up to a space) and lower-case it.
4. **Look-up:** look each DOI up among the papers you hold. Like `pdf-links`, it can also name an outside reference.

**Strengths:** It costs nothing extra, because it reads text Zotero already has. A DOI checks itself, so even a guessed reference section is good enough.

**Limits:** It's weak on its own. Most publishers link DOIs rather than print them. On the sample library, the median PDF had no visible DOI at all, and only 23% had any.

---

## title-match

**Looks for the titles of your own papers in a reference list.** On by default · confidence 0.8 for a section under a heading, 0.75 for numbered entries, 0.4 for a guessed section

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Jajaho/zotero-citation-graph/images/strategy-title-match-dark.gif">
  <img src="https://raw.githubusercontent.com/wiki/Jajaho/zotero-citation-graph/images/strategy-title-match-light.gif" width="880" alt="title-match in four steps: simplify your titles, simplify the reference section, search it for each title, check the years">
</picture>

1. **Titles:** take the title of every paper you hold and simplify it: lower case, no accents, no punctuation. Titles shorter than 30 characters are left out, because short titles collide.
2. **References:** simplify the reference section the same way.
3. **Search:** search the section for each title, longest first. That way a short title that sits inside a longer one isn't counted twice.
4. **Years:** a paper can't cite one published after it. A match the years rule out is dropped, with one year of slack for preprints.

**Strengths:** It finds the most edges of any offline strategy, and it's the only one of the first three that works for items without a DOI. On the sample library it found more edges than both DOI strategies combined.

**Limits:** It's also the least trustworthy. Fewer than half of its edges that no DOI strategy confirmed could be confirmed by OpenAlex. It can only find papers you already hold, so it never adds outside references.

---

## locator-match

**Matches journal, volume and first page when a reference prints no title and no DOI.** On by default · confidence 0.85 under a heading, 0.8 for numbered entries, 0.5 for a guessed section

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Jajaho/zotero-citation-graph/images/strategy-locator-match-dark.gif">
  <img src="https://raw.githubusercontent.com/wiki/Jajaho/zotero-citation-graph/images/strategy-locator-match-light.gif" width="880" alt="locator-match in four steps: index your papers by volume and first page, look up every number pair, check the journal name, check the year">
</picture>

1. **Index:** index every paper you hold by its volume and first page.
2. **Numbers:** go through the reference section number by number, and look every pair up.
3. **Journal:** on a hit, the words before the numbers must abbreviate the journal's name, word for word and in order: `Phys. Rev. Lett.` → *Physical Review Letters*. A series letter must match exactly, so `Phys. Rev. B` never stands for `Phys. Rev. D`.
4. **Year:** the year must appear right next to them. Then it's a citation, with no title and no DOI in sight.

**Why it exists:** Physics, chemistry and mathematics usually cite like this:

> 13 S.-M. Lee and D. G. Cahill, J. Appl. Phys. 81, 2590 (1997).

That's a complete, unambiguous citation, and the other strategies can't see it. On the sample library, all 140 of its predictions that Crossref could check were correct.

**Limits:** It only draws edges between papers you hold. A locator for a paper you don't hold identifies nothing that can be looked up offline.

---

## ref-strings

**Parses every reference, so the works you don't hold show up too.** Opt-in (*Parsed references*) · confidence 0.9 for a DOI, 0.85 for an arXiv ID, 0.8 for a title you hold, at most 0.55 for a new node

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Jajaho/zotero-citation-graph/images/strategy-ref-strings-dark.gif">
  <img src="https://raw.githubusercontent.com/wiki/Jajaho/zotero-citation-graph/images/strategy-ref-strings-light.gif" width="880" alt="ref-strings in four steps: split the section into entries, read each entry's authors, title and year, resolve it, add unmatched works as new nodes">
</picture>

1. **Split:** cut the reference section into its entries at the markers (`[1]`, `1.` and so on).
2. **Read:** recognise the citation style (IEEE, Nature, Elsevier, APA, ACM, Vancouver), and read each entry's authors, title and year. An entry with no title is set aside.
3. **Resolve:** resolve each entry by the strongest thing it carries: a DOI first, then a title you hold.
4. **New node:** a work that matches nothing becomes a node of its own, named by the first eight words of its title.

**Why it's different:** The other strategies answer *"does paper A cite paper B, which I already know about?"* `ref-strings` answers *"what does paper A cite at all?"* It's the only source that can name a cited work that nothing identifies: no DOI, no link, not in your library.

**Why it's off by default:** It adds **nodes**, not just edges, so turning it on changes what the graph is of. Ticking *Parsed references* rebuilds the graph. You also need *Outside refs* on to see the new nodes.

**Limits:** A node keyed on a title is weaker than one keyed on a DOI. Two entries become one node when their first eight title words agree. That tolerates punctuation, case and a dropped subtitle, but not OCR damage early in a title.

---

## Which ones should I use?

The defaults suit most libraries. Some cases to consider:

- **Physics, chemistry, maths:** the defaults cover you. `pdf-links` and `locator-match` do most of the work.
- **Humanities or other DOI-less fields:** `title-match` carries the graph. Consider turning on *Parsed references* to see the works you cite but don't hold.
- **You want maximum recall and don't mind the network:** add *OpenAlex references*. On the sample library, OpenAlex and the offline stack each found about 83 edges the other missed.
- **You want only what the publisher asserts:** set *Min confidence* to 0.9. That keeps `pdf-links`, `text-doi` and DOI-resolved `ref-strings` edges.

Found a reference that should have been caught? [Open an issue](https://github.com/Jajaho/zotero-citation-graph/issues) and include the reference as it's printed in the PDF.

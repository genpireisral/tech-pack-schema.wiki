Most apparel specifications are written for human eyes and then handed to systems that cannot read them. A factory receives a PDF, a merchandiser retypes the measurements into a spreadsheet, and a sampling room prints the page and marks it up by hand. Every one of those handoffs is a place where a number quietly changes.

This is a practical reference for anyone modelling, importing or validating apparel specification data, whether it lives in a database, a JSON payload, or a folder of files under version control.

## Why a document is the wrong container

A PDF stores a picture of the truth rather than the truth itself. Three problems follow from that.

Nothing can be validated. A sleeve length of 61 cm inside a size run that grades by 1.5 cm is either correct or a typo, and only a rule can tell you which. Nothing can be diffed either, so when revision four reaches the factory, nobody can state precisely what moved since revision three without reading both versions line by line. And nothing can be queried. A brand carrying 200 styles cannot answer a question as basic as which styles use a given trim supplier when the answer sits inside 200 separate files.

A [[digital tech pack](https://www.genpire.com/what-is-a-tech-pack)](https://www.genpire.com/what-is-a-tech-pack) solves this by holding the specification in fields instead of in layout.

## The six objects worth modelling

**Style.** Identity and lifecycle: style code, season, category, status, fabric group, intended factory. Keep the code immutable, because every other table joins on it.

**Bill of materials.** One row per component, each carrying supplier, reference, composition, colour, placement and consumption. Composition belongs on the line, not in a footnote.

**Points of measure.** Each measurement needs a code, a plain description of how to take it, a value for every size, and a tolerance. Tolerance is the field most brands leave out, and it is the field that decides whether a sample passes inspection.

**Construction.** Stitch and seam recorded per operation. ISO 4915 groups stitch types into six classes according to how the threads interlock, and ISO 4916 classifies and illustrates seam types in the same structured way. Storing "class 401 chainstitch, single needle" instead of "stitch as shown" removes the guesswork from the sewing floor.

**Labelling and packing.** Care instructions, fibre content, country of origin, folding, polybag and carton rules. Unglamorous, and among the most common reasons a finished shipment gets held at the border.

**Revisions.** Every change carries an author, a timestamp and a reason.

## A minimal shape

```json
{
  "style": "SS27-TEE-014",
  "pom": [
    { "code": "A", "name": "Chest, 1 inch below armhole", "unit": "cm",
      "tolerance": 1.0, "sizes": { "S": 50, "M": 52, "L": 54 } }
  ],
  "construction": [
    { "operation": "side seam", "stitch": "401", "seam": "SSa" }
  ]
}
```

That fragment is small, yet it already beats a printed page, because a grading rule can be run against it automatically.

## Validation rules that catch real errors

Four checks catch most of what goes wrong before any fabric is cut:

- **Grade consistency.** The step between consecutive sizes matches the declared grading rule.
- **Tolerance sanity.** No tolerance is wider than half the grade step, otherwise two sizes overlap and both pass.
- **BOM completeness.** Every component has a composition and a named supplier.
- **Reference integrity.** Every construction callout points at a seam that actually exists in the style.

None of these are clever. They are the checks a senior technical designer performs mentally, written down so they run every time rather than only when someone is paying attention.

## Version specs the way you version code

Treat each revision as a commit. Store the spec as text, keep it in a repository, and let the diff do the explaining. A factory that receives "revision 5, two points of measure changed, one trim supplier swapped" reacts very differently from a factory that receives another 18 page attachment and is told to find the differences.

That single habit removes an entire class of costly errors, because the production team stops guessing at what is new.

## Put it into practice

If you are building this internally, start with points of measure and tolerances, since that is where rejected samples originate. If you would rather not maintain a schema, a garment specification platform such as [[Genpire](https://www.genpire.com/)](https://www.genpire.com/) generates factory ready tech packs with structured measurements, bills of material and construction notes already validated, so your team can ship specifications that machines and sewing floors both understand. Start with one style, send it to a factory, and compare the sample you get back with the last one. The difference shows up in the first round.

---

**Meta Title:** Tech Pack Data Schema for Apparel Manufacturing

**Meta Description:** A developer friendly guide to structuring tech pack data: styles, BOM, points of measure, tolerances, ISO stitch and seam codes, plus validation rules.
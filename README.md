# From a datasheet to a knowledge graph

**Where did PN 16 come from?** I built a tool that takes you from an engineering answer back to the exact cell in the manufacturer's PDF. If the evidence is missing, it won't invent a value.

I designed the ontology, built the Python extraction pipeline and created this demo so you can check my work for yourself.

<!-- Once GitHub Pages is live, replace the links and download instructions below with:
**[Try the interactive demo](GITHUB_PAGES_URL)** · [Check the original datasheet][datasheet]
-->
**[Get the interactive demo](./index.html)** · [View the original datasheet][datasheet]

Click **Download raw file** on the HTML file page, then open it in your browser. No setup or API key needed.

<!-- Screenshot slot: uncomment the image after adding assets/pn16-trace.png.
![The DN 25 graph shows PN 16 alongside its source coordinates in Table 11 on page 9.](assets/pn16-trace.png)
Capture the public demo with Populated ontology and Evidence selected. No PDF screenshot needed.
-->

## Try it in 60 seconds

1. **Find the evidence.** Choose **DN 25 · DIN 32676** and select **PN 16**. Under **Primary source**, click **Open original** to check [Table 11 on page 9][pn16].
2. **See how I modelled it.** Switch between **Ontology design** and **Populated ontology** to see how the value is tied to a specific size and connection.
3. **Test the edge cases.** Select the pressure result for each of these connections:

   | Connection | Result | What it means |
   | --- | --- | --- |
   | **DN 6 · DIN 32676** | No matching PN record | The graph has no PN entry for this combination. That doesn't mean zero. |
   | **DN 125 · TRI CLAMP** | PN unresolved | The [source cell in Table 14 on page 12][dash] exists, but it contains a dash. |

## What I built

**A reader that uses colour as evidence.** On page 5, a cell's colour tells you whether a connection is standard, optional or available on request. I combined PDF geometry, pixel checks and a vision-language model to interpret the legend, then used rules to link each result to its row and column.

**A graph you can audit.** I designed an OWL ontology that ties each capability to its conditions. I linked each extracted fact to its evidence so you can trace the answer back to the document.

**Checks that caught my own mistakes.** My first run missed the manufacturer because its name was in a logo. SHACL flagged the gap. I added OCR just for the cover, checked the name against the publication details and verified that the fix added one fact without changing the other **9,160**.

## What I verified

On this **16-page Honeywell VersaFlow Mag 3000 datasheet**, all **685 expected positive records** matched the reference. Three unresolved cases stayed unresolved. PyOxigraph and GraphDB returned identical answers in **325 test cases**, including the source evidence.

The demo shows six results from that completed run. The **Page map** plots the extracted coordinates without copying PDF pages. This repository contains the viewer, not the extraction pipeline or a live database.

<details>
<summary>Tools and techniques</summary>

- **Document AI:** Docling, PyMuPDF, Tesseract, a vision-language model and rule-based interpretation.
- **Knowledge graphs:** Python, Pydantic, OWL, RML, Morph-KGC, RDF 1.2 and SHACL.
- **Retrieval:** SPARQL 1.2 with PyOxigraph and SPARQL-star with GraphDB.
- **Interface:** HTML, CSS and JavaScript. Expand **Workflow** in the demo to see all nine steps.

</details>

**What I bring to a team:** I can take an engineering problem from a messy document to a working tool that someone else can use, test and challenge.

[datasheet]: https://prod-edam.honeywell.com/content/dam/honeywell-edam/pmt/hps/products/pmc/field-instruments/smartline-flow-transmitters/versaflow-magnetic/versaflow-magnetic/versaflow-mag-3000-specifications.pdf?download=false#page=1
[pn16]: https://prod-edam.honeywell.com/content/dam/honeywell-edam/pmt/hps/products/pmc/field-instruments/smartline-flow-transmitters/versaflow-magnetic/versaflow-magnetic/versaflow-mag-3000-specifications.pdf?download=false#page=9
[dash]: https://prod-edam.honeywell.com/content/dam/honeywell-edam/pmt/hps/products/pmc/field-instruments/smartline-flow-transmitters/versaflow-magnetic/versaflow-magnetic/versaflow-mag-3000-specifications.pdf?download=false#page=12

# From a datasheet to a knowledge graph

**Where did PN 16 come from?** I built a tool that lets you trace an engineering answer back to the exact cell in the manufacturer's PDF. Try it with the Honeywell VersaFlow Mag 3000 datasheet.

**[Explore the interactive demo](https://wyandwyz.github.io/datasheet-demo/)** · [Open the original datasheet][datasheet]

## Watch the local extraction

I select the PDF on my computer, run the extraction and inspect the source behind a candidate value.

https://github.com/user-attachments/assets/2a200708-1f00-4df7-899f-c19954a777ad

The live preview extracts candidate values and links them to the original page. The online demo lets you explore six results from a separate, validated run on the same PDF. No installation or upload required.

## Can you verify PN 16 in under a minute?

1. **Find the value.** In the [interactive demo](https://wyandwyz.github.io/datasheet-demo/), choose **DN 25 · DIN 32676** and select **PN 16** under **Pressure designation**.
2. **Check the source.** Switch from **Evidence** to **Full page**. On [page 9, Table 11][pn16], follow the DN 25 row to the PN column. The value is **16**.
3. **Explore the graph.** Switch from **Ontology design** to **Populated ontology** to see how the model represents this specific connection, size and pressure designation.

Try two more configurations to see why I kept missing and unresolved values separate:

| Choose | What you see | What it means |
| --- | --- | --- |
| DN 6 · DIN 32676 | No matching PN record | The graph has no PN entry for this combination. That does not mean zero. |
| DN 125 · TRI CLAMP | PN unresolved | The cell exists, but [Table 14 on page 12][dash] contains a dash rather than a number. |

## What I built

I designed the **OWL ontology**, wrote the **Python extraction pipeline** and built the **interactive viewer**. The diagram shows the full workflow behind the validated graph.

![How I built the VersaFlow knowledge graph: read the PDF, capture source evidence, model engineering facts, validate the graph, compare query results and trace PN 16 to its source.](./assets/workflow.svg)

- **A cell’s colour tells you whether an option is available.** I used a vision-language model to interpret the legend and Python to check colours and positions in the PDF. That let me distinguish standard, optional and on-request configurations.
- **The manufacturer's name was inside a logo.** SHACL caught the missing name in my first run. I added cover OCR, checked the result against the publication details and verified that the fix added one fact without changing the other 9,160.

## What I verified

For this **16-page datasheet**, all **685 expected positive records** matched the reference. I kept three unresolved cases, as expected. The final graph contained **9,161 assertions**. Across **325 test cases**, PyOxigraph and GraphDB returned the same answers and source evidence.

![How I built the VersaFlow knowledge graph: read the PDF, capture source evidence, model engineering facts, validate the graph, compare query results and trace PN 16 to its source.](./assets/workflow.svg)

- **A cell’s colour tells you whether an option is available.** I used a vision-language model to interpret the legend and Python to check colours and positions in the PDF. That let me distinguish standard, optional and on-request configurations.
- **The manufacturer's name was inside a logo.** SHACL caught the missing name in my first run. I added cover OCR, checked the result against the publication details and verified that the fix added one fact without changing the other 9,160.

## What I verified

For this **16-page datasheet**, all **685 expected positive records** matched the reference. I kept three unresolved cases, as expected. The final graph contained **9,161 assertions**. Across **325 test cases**, PyOxigraph and GraphDB returned the same answers and source evidence.

## Let's talk

This repository hosts the interactive demo. The source code for the extraction and knowledge graph pipeline is private.

Curious about how I linked a graph entry back to a single PDF cell? Get in touch. I'd be happy to walk you through the design and show you the pipeline in action.

**Yizhi Wang** · Industrial knowledge engineering · [GitHub](https://github.com/wyAndwyz)

[datasheet]: https://prod-edam.honeywell.com/content/dam/honeywell-edam/pmt/hps/products/pmc/field-instruments/smartline-flow-transmitters/versaflow-magnetic/versaflow-magnetic/versaflow-mag-3000-specifications.pdf?download=false#page=1
[pn16]: https://prod-edam.honeywell.com/content/dam/honeywell-edam/pmt/hps/products/pmc/field-instruments/smartline-flow-transmitters/versaflow-magnetic/versaflow-magnetic/versaflow-mag-3000-specifications.pdf?download=false#page=9
[dash]: https://prod-edam.honeywell.com/content/dam/honeywell-edam/pmt/hps/products/pmc/field-instruments/smartline-flow-transmitters/versaflow-magnetic/versaflow-magnetic/versaflow-mag-3000-specifications.pdf?download=false#page=12

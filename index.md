---
title: UML Fact Label
feature_text: |
  ## UML Fact Label
  A tool to generate visualizations of the characterizations of UML diagrams as a fact label similar to the [nutrition facts label](https://en.wikipedia.org/wiki/Nutrition_facts_label).
feature_image: "assets/fact_label_background.png"
excerpt: "UML Fact Label is an online web-based application that builds the characterization of a UML diagram and generates its visualization as a fact label."
---

*UML Fact Label* is an online web-based application that builds the characterization of a UML diagram and generates its visualization as a fact label.

{% include button.html text="Try it online 🏷️" link="app/" color="#11b786" %} {% include button.html text="View it on GitHub" icon="github" link="https://github.com/factlabels/factlabel" color="#555555" %}

## Features

- Clear and elegant design to visualize the metrics of your UML diagrams
- Inspired by the nutrition fact label used in the food industry
- Support the 14 types of diagrams of UML 2.5, each one with its own metrics
- Up to 50 different measures reported for a class diagram
- Metadata, structural (syntactical) metrics, and analysis (semantical) results
- Check whether the diagrams follow the rules of UML, and look for possible problems, such as unreachable states or classes that can never have instances
- Read the models of the most usual UML tools
- Statistics of several diagrams in a ZIP file
- Easy to use standalone web-based online application: the diagrams are analyzed in your browser, and are not sent to any server
- Configure and customize the fact label visualization
- Export the fact label to SVG, PNG, or PDF
- Export the characterization to JSON or TXT
- Load a previous computed characterization in JSON
- Also from the command line and Python: `pip install umlfactlabel`

## Diagrams

- **Structural:** class, component, object, deployment, package, composite structure, and profile
- **Behavioral:** use case, activity, and state machine
- **Interaction:** sequence, communication, interaction overview, and timing

<style>
  .formats th, .formats td { padding: .4rem .6rem .4rem 0; border-bottom: 1px solid #ddd; text-align: left; }
</style>

## Formats

| Tool | Files | Diagrams |
|---|---|---|
| UML 2 in XMI: Eclipse UML2, Papyrus, and others | `.uml`, `.xmi` | All |
| MagicDraw and Cameo | `.mdzip`, `.mdxml` | All |
| [PlantUML](https://plantuml.com/) | `.puml`, `.pu`, `.plantuml` | All |
| [Umbrello](https://uml.sourceforge.io/) | `.xmi` | Class, component, object, deployment, package, use case, activity, state machine, sequence, and communication |
| [yUML](https://yuml.me/) | `.yuml` | Class, use case, activity, state machine, sequence, deployment, and package |
| [Mermaid](https://mermaid.js.org/) | `.mmd`, `.mermaid` | Class, profile, state machine, and sequence |
{: .formats}

[How the type of a diagram is known, and what each metric means](https://github.com/factlabels/factlabel/blob/main/packages/umlfactlabel/README.md)

## Examples

The fact labels of a class diagram and of a state machine diagram

<img src="assets/class_diagram_factlabel.png" alt="Fact label of a class diagram" width="200" style="vertical-align: top"/>
<img src="assets/state_machine_factlabel.png" alt="Fact label of a state machine diagram" width="200" style="vertical-align: top"/>

## Publications

*UML Fact Label* brings to UML the idea of [FM Fact Label](https://fmfactlabel.github.io/), our tool for feature models:

- José Miguel Horcas, José A. Galindo, Lidia Fuentes, David Benavides. *FM Fact Label*. Science of Computer Programming (SCP). 2025. DOI: <a href="https://doi.org/10.1016/j.scico.2024.103214">https://doi.org/10.1016/j.scico.2024.103214</a>
<button type="button" onclick="copyBibTeX(bibtexEntry1)">Copy BibTex 🗎</button>

- José Miguel Horcas, José A. Galindo, Mónica Pinto, Lidia Fuentes, David Benavides. *FM Fact Label: A Configurable and Interactive Visualization of Feature Model Characterizations*. 26th International Systems and Software Product Line Conference (SPLC). Demo and Tools Track. 2022. DOI: <a href="https://doi.org/10.1145/3503229.3547025">https://doi.org/10.1145/3503229.3547025</a>
<button type="button" onclick="copyBibTeX(bibtexEntry2)">Copy BibTex 🗎</button>

## Entities involved

<a href="https://www.uma.es/"><img src="assets/uma.svg" alt="Universidad de Málaga" width="200"/></a>

<script>
 // Store the BibTeX entry in a JavaScript variable
  {% raw %}
  const bibtexEntry1 = `
@article{Horcas2025_FMFactLabel,
  author       = {Jos{\'{e}} Miguel Horcas and Jos{\'{e}} A. Galindo and Lidia Fuentes and David Benavides},
  title        = {{FM} fact label},
  journal      = {Sci. Comput. Program.},
  volume       = {240},
  pages        = {103214},
  year         = {2025},
  url          = {https://doi.org/10.1016/j.scico.2024.103214},
  doi          = {10.1016/J.SCICO.2024.103214},
  timestamp    = {Mon, 21 Oct 2024 11:11:55 +0200},
  biburl       = {https://dblp.org/rec/journals/scp/HorcasGFB25.bib},
  bibsource    = {dblp computer science bibliography, https://dblp.org}
}`;
  {% endraw %}

    {% raw %}
  const bibtexEntry2 = `
@inproceedings{Horcas2022_FMFactLabel,
  author       = {Jos{\'{e}} Miguel Horcas and Jos{\'{e}} Angel Galindo and M{\'{o}}nica Pinto and Lidia Fuentes and David Benavides},
  title        = {\emph{FM fact label}: a configurable and interactive visualization of feature model characterizations},
  booktitle    = {26th {ACM} International Systems and Software Product Line Conference ({SPLC})},
  pages        = {42--45},
  publisher    = {{ACM}},
   volume    = {B},
  year         = {2022},
   address   = {Graz, Austria},
  month     = sep,
  url          = {https://doi.org/10.1145/3503229.3547025},
  doi          = {10.1145/3503229.3547025},
  timestamp    = {Tue, 21 Mar 2023 00:00:00 +0100},
  biburl       = {https://dblp.org/rec/conf/splc/HorcasGPF022.bib},
  bibsource    = {dblp computer science bibliography, https://dblp.org}
}`;
  {% endraw %}
  function copyBibTeX(bibtexEntry) {
      // Create a temporary textarea to hold the BibTeX entry
      const tempTextarea = document.createElement("textarea");
      tempTextarea.value = bibtexEntry;
      document.body.appendChild(tempTextarea);

      // Select and copy the text
      tempTextarea.select();
      document.execCommand("copy");

      // Remove the temporary textarea
      document.body.removeChild(tempTextarea);
  }
</script>

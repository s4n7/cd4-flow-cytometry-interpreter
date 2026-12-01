# CD4 Flow Cytometry Interpretation

Clinical decision-support and educational web application for CD4-associated immunophenotypic findings in hematolymphoid neoplasms.

## Overview

This tool guides the user through a structured, transparent algorithm that integrates CD4 expression status, intensity, and distribution with associated T-cell and lineage markers. It produces a prioritized differential diagnosis with evidence labels (strongly supportive, supportive, compatible but nonspecific, against, insufficient) and exact source-page citations.

CD4 positivity alone never establishes a diagnosis. The tool is intended for clinical decision support and education; final diagnosis requires correlation with morphology, clinical findings, molecular studies, and human review.

## Scientific basis

Primary reference: Wang W, Wang SA. *Flow Cytometry in Hematolymphoid Neoplasms: A Comprehensive and Practical Guide to Diagnosis.* Cambridge University Press & Assessment, 2026. DOI 10.1017/9781009397797.

Every diagnostic rule carries a printed-page citation to that source. Rules are conservative and marked with an evidence status (book-supported, supplementary, or incomplete).

## Usage

Open `index.html` in any modern browser. No backend or installation required. The entire application is a single self-contained HTML file.

## Embedding

Embed via iframe on any page:

```html
<iframe
  src="https://YOUR-HOST/index.html"
  title="CD4 Flow Cytometry Interpretation"
  loading="lazy"
  style="width:100%;min-height:900px;border:0;"
></iframe>
```

See the project documentation for full embedding and SEO guidance.

## Privacy

All interpretation runs client-side. No patient data is transmitted to external services.

## Disclaimer

This tool is for clinical decision support and education only. It is not a diagnostic device and does not replace pathologist interpretation. Final diagnosis requires correlation with morphology, clinical findings, molecular studies, and other appropriate investigations.

## License

Source code available in the project repository. Clinical content is derived from the cited reference and is subject to its copyright.
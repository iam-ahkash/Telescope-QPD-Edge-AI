# Telescope-Based Quadrant Detector System with Edge AI

Project proposal for **PH 3039 Capstone Projects 2026/7, Project 1**: an autonomous, low-power data acquisition system that uses a quadrant photodiode at the focus of a small telescope to detect flying insects, measure their wing-beat frequency and direction of travel, and process the data on an Arduino Nano 33 BLE Sense Rev2 or send it to a computer.

**Team:** R. Ahkash, D. Harishun, Shiran Randunu

## Contents

| Path | What it is |
|---|---|
| `Telescope_QPD_Edge_AI_Project_Proposal.pdf` | The proposal (PDF) |
| `Telescope_QPD_Edge_AI_Project_Proposal.docx` | The proposal (editable Word file) |
| `source/proposal.md`, `source/style.css` | Markdown source and the PDF stylesheet |
| `Telescope/references/` | The five open-access papers cited, and a summary of them |

## Rebuilding

```bash
cd source
pandoc proposal.md -o proposal.docx
pandoc proposal.md -s --mathml --css style.css -o proposal.html
```

The papers in `Telescope/references/` are open-access articles published under Creative Commons licences by their authors and publishers; see each PDF for its licence.

The Guidebook for Financial Inclusion produces a webpage and a tagged PDF from a single source. This page describes the workflow for PDF production using 11ty and PrinceXML/DocRaptor.

### Local Rendering

PDFs can be rendered locally using [PrinceXML 16.1](https://www.princexml.com/download/16/).

```bash
npm ci
npm run render:pdf:local
```

The rendered PDFs will be found in `_site/assets/downloads/`.
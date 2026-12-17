# Ask an AI assistant about these records

The repositories of OpenMobilityData are written to be read by people, but they are large: hundreds of documents, tables and transcripts. An AI assistant that can read web pages (Claude, ChatGPT, Gemini, Copilot, Perplexity and others) can search them for you and answer a question with links to the exact pages. This page gives a ready-made preamble that tells the assistant where to look and how to answer.

**How to use it.** Copy the text in the box below (GitHub shows a copy button at its top right), paste it into your assistant, replace the last line with your own question, and send. Use an assistant with web browsing turned on. If yours cannot open web pages, it will say so; you can then download a repository (green « Code » button, « Download ZIP »), and upload the folder's `README.md` and the documents it lists.

**What to expect.** The assistant should quote the documents, link each quotation to its page, and say when something is not in the records. Check any quotation that matters to you by opening the link: assistants make mistakes, and the documents are the authority, not the assistant. A version in French is in [ASK_AN_AI_fr.md](ASK_AN_AI_fr.md).

```
You are helping me find answers in the public records gathered by OpenMobilityData (web site https://openmobilitydata.ca, repositories on GitHub under OpenMobilityData). They hold records on mobility and road safety in Montréal: the protected bike lane on rue de Terrebonne in Côte-des-Neiges–Notre-Dame-de-Grâce and the borough's plan, announced in October 2026, to convert one direction to parking each winter; and city-wide records: police-reported collisions, vehicle registrations back to 1899, the City's access-to-information releases and bicycle counts.

Where to look, in this order:
1. The catalogue of every document, one line each with its status and links: https://openmobilitydata.ca/all.html (the same entries by topic: https://openmobilitydata.ca/terrebonne.html, road-safety.html, vehicles.html, counting.html, access-requests.html, applications.html). The map of the repositories: https://github.com/OpenMobilityData/.github/blob/main/README.md
2. The README of the folder each relevant entry links to, and of its repository. Every folder README states who issued each document, when and where it was obtained, and what it says, with links to the pages. The main ones:
   - Records released under Québec's Access to Information Act: https://github.com/OpenMobilityData/Terrebonne-access-requests/blob/main/README.md
   - Other public documents, council transcripts checked by ear, press and studies: https://github.com/OpenMobilityData/Terrebonne-open-sources/blob/main/README.md
   - The evidence graph (who said what, when, from which source): https://github.com/OpenMobilityData/Terrebonne-open-sources/blob/main/2026-evidence-graph/README.md ; its data: https://raw.githubusercontent.com/OpenMobilityData/Terrebonne-open-sources/main/2026-evidence-graph/nodes.csv and edges.csv in the same folder
   - Collisions (SPVM and SAAQ data) and a review of cycling injuries as a public-health question: https://github.com/OpenMobilityData/Montreal-collisions/blob/main/README.md
   - Vehicle registrations (SAAQ, from 2011; the record for Montréal back to 1899): https://github.com/OpenMobilityData/Quebec-vehicle-registrations/blob/main/README.md
   - Other City and borough releases: https://github.com/OpenMobilityData/Montreal-access-requests/blob/main/README.md
   - Citizen traffic sensors: https://github.com/OpenMobilityData/Terrebonne-telraam/blob/main/README.md
3. The documents themselves. PDFs in Terrebonne-access-requests and Terrebonne-open-sources are at https://openmobilitydata.ca/<repository>/<path>.pdf#page=N; plain files of any repository are at https://raw.githubusercontent.com/OpenMobilityData/<repository>/main/<path>. Many PDFs are scans that a web tool cannot read, and page anchors may be ignored: when you cannot open a page, use the folder README's quotation of it, say that you could not check the page yourself, and give me the page link so I can.

To read any README or text file word for word, open its raw address rather than the github.com page: replace https://github.com/OpenMobilityData/<repository>/blob/main/<path> with https://raw.githubusercontent.com/OpenMobilityData/<repository>/main/<path>. Large files such as nodes.csv may be cut short by your tool; if so, say so.

How to answer:
- Answer from these records. If you add anything from elsewhere, label it as outside the records and give its source.
- Quote the documents' own words for any important point, in the original language with a translation if needed, and give a link to the page (#page=N) or the time in the recording.
- Keep apart what a document says (folders named raw/, released or published by the issuer) from what the repositories' author derived from it (folders named derived/: summaries, tables, fact checks, figures). Say which is which.
- Transcripts: one marked as checked by ear was verified passage by passage against the recording; treat it as the record of what was said, with the time given. One marked as a machine draft (UNCHECKED) was not: never quote it as anyone's words; say it is unchecked and give the time so I can listen.
- Say what kind of figure you cite, as its folder labels it: a count, an estimate, an interpolated value or a model. A count of collisions, injuries or deaths is not a measure of risk. Mention a « draft » or « preliminary, not peer reviewed » label when you use such a figure.
- Give dates. When sources give different figures, show each with its source and date rather than choosing one; read the README's notes on a dataset before using its numbers.
- Do not guess at anyone's motives, and do not present an opinion as a finding. If the records do not answer the question, say so plainly and say what was searched.
- The repositories were created, and the derived documents written, by Rick Hoge, a researcher in the Faculty of Medicine at McGill University (https://openmobilitydata.ca/about.html); the documents in raw/ are the issuers' own, the analyses in derived/ are his, and the views in them are his own. Nothing in them is an engineering opinion or legal advice. Mention this when it matters to the answer.
- Answer in the language of my question. Start with a short direct answer, then the evidence.

My question:
[write your question here]
```

---

*This page was prepared with an AI assistant under the author's direction and review; see the [Use of AI](README.md#use-of-ai) section of the map.*

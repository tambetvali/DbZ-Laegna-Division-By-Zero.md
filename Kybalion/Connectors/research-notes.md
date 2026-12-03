# Research notes

These notes preserve the findings and source trail for this connector so a later
reader can continue from the documented evidence instead of repeating the same
initial search. Reviewed on 2026-12-03.

## Folder and task-file location

The referenced path `Kybalion/AiLysis/Connectors/InitTask.md` does not exist in
this checkout. The task file is
[Kybalion/Connectors/InitTask.md](./InitTask.md), and the connector lives beside
it in `Kybalion/Connectors/`. The `AiLysis` directory contains the source PDF
OCR and its metadata. New work should extend this existing connector rather
than create a second `AiLysis/Connectors/` tree.

## Local sources inspected

- [Kybalion/README.md](../README.md) records the local edition's identification
  and public-domain context.
- [AiLysis/README.md](../AiLysis/README.md) describes the OCR/metadata module.
- [AiLysis/kybalionstudyofh00init_djvu.txt](../AiLysis/kybalionstudyofh00init_djvu.txt)
  supplies searchable OCR; [page-number metadata](../AiLysis/kybalionstudyofh00init_page_numbers.json)
  and the PDF are better for checking page-specific transcription details.
- The book's contents place the named seven-principle list in Chapter II (p. 25),
  the planes discussion in Chapter VIII (p. 113), Vibration in Chapter IX
  (p. 137), Polarity in Chapter X (p. 149), Rhythm in Chapter XI (p. 159),
  Causation in Chapter XII (p. 171), Gender in Chapter XIII (p. 183), and
  Mental Gender in Chapter XIV (p. 193).
- [The local edition README](../README.md) identifies *The Kybalion* as a 1908
  work credited to Three Initiates.

## Public project sources inspected

- [Laegna Notaku](https://laegna.notaku.site/) presents Laegna as a practical
  mathematical system and describes SpiReason as reasoning inspired by Laegna
  that connects spirituality and reason. Its introduction also stresses that
  the basic framework does not settle whether consciousness exists.
- [SpiReason's static homepage](https://spireason.neocities.org/) is a live
  navigation hub for SpiReason writing, visualizations, and linked Laegna
  projects. The homepage alone is not a full-site crawl.
- The public
  [ObsidianLaegna export](https://github.com/tambetvali/ObsidianLaegna31122025)
  contains a direct
  [Kybalion source note](https://github.com/tambetvali/ObsidianLaegna31122025/blob/main/Laegna/Sources/Kybalion%201b475bfc115480f987a4d4f65b0fe15b.md)
  and a
  [chapters IV/VII “The All” note](https://github.com/tambetvali/ObsidianLaegna31122025/blob/main/Laegna/Sources/Kybalion%20-%20Chapter%204%20and%207%20The%20All%201b375bfc115480b8a1dad00e8792781e.md).
  They connect the book with planes, vibration, polarity, rhythm, causation,
  gender, and Laegna models, and they contain the author's own qualifications.
- A GitHub code search scoped to the public `tambetvali` account found further
  references in
  [LaeGOS-Drivers-LaeAutomate](https://github.com/tambetvali/LaeGOS-Drivers-LaeAutomate),
  including archived SpiReason articles, simulations, LaeArve material, and
  FuzzyLogecs. The
  [search link](https://github.com/search?q=Kybalion+user%3Atambetvali&type=code)
  may require sign-in and reflects GitHub's changing index. It was used to find
  representative sources, not to certify an exhaustive bibliography.
- Other indexed material includes a LaeArve decimal-conversion task that
  explicitly compares a Laegna frequential number with two Kybalion principles;
  that source frames the comparison as an analogy, not a physics citation.

### Representative exact-match files from GitHub search

These are concrete entries found by searching public `tambetvali` code for
“Kybalion”; the search link above remains the best way to discover later or
newly indexed matches.

- [The Power of Negative Thinking](https://github.com/tambetvali/LaeGOS-Drivers-LaeAutomate/blob/main/WebSites/SpireasonsMainWebsite/The%20Power%20of%20Negative%20Thinking.txt) — Kybalion and negative/positive cycles.
- [Yin and Yang in Meditation](https://github.com/tambetvali/LaeGOS-Drivers-LaeAutomate/blob/main/WebSites/SpireasonsMainWebsite/Yin%20and%20Yang%20in%20Meditation.txt) — Kybalion compared with yin-yang and meditation.
- [Material Alchemy and Root Chakra](https://github.com/tambetvali/LaeGOS-Drivers-LaeAutomate/blob/main/WebSites/SpireasonsMainWebsite/Material%20Alchemy%20and%20Root%20Chakra.txt) — SpiReason context around material/alchemical themes.
- [Frequency/body/plane page](https://github.com/tambetvali/LaeGOS-Drivers-LaeAutomate/blob/main/WebSites/SpireasonsMainWebsite/freqbodyplane.html) — a visual/interactive context surfaced by the search.
- [Octave Counter simulation](https://github.com/tambetvali/LaeGOS-Drivers-LaeAutomate/blob/main/WebSites/SpireasonsMainWebsite/Playground/OctaveCounter/spirit.html) and [Inference Counter simulation](https://github.com/tambetvali/LaeGOS-Drivers-LaeAutomate/blob/main/WebSites/SpireasonsMainWebsite/Playground/InferenceCounter/numerodynamics.html) — simulation files returned with Kybalion mentions.
- [FuzzyLogecs README](https://github.com/tambetvali/LaeGOS-Drivers-LaeAutomate/blob/main/DataBase/LaegnaRepositories/FuzzyLogecs-main/FuzzyLogecs-main/README.md) — explicitly describes “Kybalion-style” flow as a resonance/analogy.
- [LaeArve decimal-conversion task](https://github.com/tambetvali/LaeGOS-Drivers-LaeAutomate/blob/main/WebSites/LaeArve-main/LaeArve-main/History/Laegna/FirstVersions/Preliminary/Tasking/02decimalconversion.md) — compares frequential Laegna numbers with two Kybalion principles, while distinguishing the comparison from scientific reference.
- [LaeArve book catalog](https://github.com/tambetvali/LaeGOS-Drivers-LaeAutomate/blob/main/WebSites/LaeArve-main/LaeArve-main/Books/DevBooks/index.md) and [ConsciousWalk/Wu Wei material](https://github.com/tambetvali/LaeGOS-Drivers-LaeAutomate/blob/main/WebSites/LaeArve-main/LaeArve-main/Books/ConsciousWalk/Unrel/wuwei.md) — bibliographic and thematic mentions.

## Stable interpretation decisions

1. The primary work is the 1908 book; “LaeKybalion” and “SpiReason Edition” are
   this project's connector labels, not alternate historical authorship.
2. The text's principles are evidence for what the book says, not proof that
   those principles are physical laws or ancient in their exact published form.
3. Keep the requested ordered mapping material ↔ Z, mental ↔ X, spiritual ↔ Y,
   but label it as the author's schema rather than standard notation.
4. Treat the links from realms to repeated limits toward zero, spiritual integration to
   mental maps, number/frequency to particle-wave behavior, and rhythm to
   civilization as proposals or analogies unless independently demonstrated.
5. “First mention” should identify the specific thing being dated (wording,
   idea, formulation, manuscript, or publication). The earliest surviving
   witness is not automatically the invention or inspiration.
6. Preserve historic wording in the source edition; put modern interpretation
   beside it rather than silently rewriting it.

## Remaining work / limits

The complete set of branches and applets has not been manually reviewed, the
live SpiReason site was not crawled page-by-page, and no private Notion account
was connected. Search indexing and live pages may change. The connector is
therefore a sourced baseline and continuation guide, not a claim of exhaustive
coverage. Extend `topics.md` and `topics.json` together, and extend
`Classic/first-mentions.md` and its JSON together when adding evidence.

## Reader-path and claim-quality review

A later quality pass added a [Reader's Guide](../Kybalion%20-%20Reader%20Guide.md)
because the original set had useful essays but no audience-specific entry path
or concise glossary. It also added the [claims-and-tests register](./claims-and-tests.md)
and JSON companion so that scale, hologram, frequency, limit, and engineering
proposals have explicit evidence boundaries and possible next tests. The
topic map now includes the holographic-scoping proposal as an author
interpretation, not as a statement made by the 1908 book.

The local edition's licensing note was also narrowed: publication date is a
useful U.S. public-domain indicator for the underlying text, but jurisdiction,
authorship attribution, and rights in a particular scan or editorial material
must be considered separately. A repository-wide Creative Commons license
could not be confirmed from a root-level `LICENSE` file in this checkout, so
the README now avoids asserting one and instead directs readers to explicit
notices and scope clarification. This is informational, not legal advice.

These additions improve navigation and claim discipline; they do not fill the
documented coverage gaps above. Historical priority remains selectively
researched, external links and live sources can change, and proposed
Laegna/SpiReason physical models remain unvalidated absent independent
definitions, measurements, and replication.

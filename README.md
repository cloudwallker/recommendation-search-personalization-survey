# Recommendation and Search Survey

### Collaborative modeling, ranking and personalized retrieval

**Explore collaborative recommendation, sequence modeling, generative recommendation and personalized retrieval through worked equations and thematic paper notes linked to original sources.**

English | [中文](<README_ZH.md>)

[Review](<%E7%BB%BC%E8%BF%B0.md>) · [Representative research](<%E7%BB%BC%E8%BF%B0.md#representative-research>) · [Reading guide](<%E7%BB%BC%E8%BF%B0.md#reading-guide>) · [Paper catalog](<%E8%AE%BA%E6%96%87%E8%A7%A3%E8%AF%BB/README.md>)

![Literature learning map](<assets/cover.svg>)

*Concept diagram of the review workflow.*

## Start reading

The study documents and thematic paper discussions are written in **Chinese**. This English entry point describes their scope and navigation.

1. Follow the [reading guide](<%E7%BB%BC%E8%BF%B0.md#reading-guide>) for prerequisites and small worked examples.
2. Read the [field review](<%E7%BB%BC%E8%BF%B0.md>) for the research map, methods, equations and limitations.
3. Compare [representative and recent research](<%E7%BB%BC%E8%BF%B0.md#representative-research>), then consult the [catalog](<%E8%AE%BA%E6%96%87%E8%A7%A3%E8%AF%BB/README.md>) and individual thematic paper discussions.

No software installation is required. Markdown equations are intended for a math-capable renderer such as GitHub.

## Contents and evidence

| Material | Purpose |
| --- | --- |
| [Field review](<%E7%BB%BC%E8%BF%B0.md>) | Research questions, methods, formulas and evidence boundaries |
| [Representative research](<%E7%BB%BC%E8%BF%B0.md#representative-research>) | Foundational and recent directions, with source links |
| [Reading guide](<%E7%BB%BC%E8%BF%B0.md#reading-guide>) | General learning stages and verification exercises |
| [Paper catalog](<%E8%AE%BA%E6%96%87%E8%A7%A3%E8%AF%BB/README.md>) | 71 primary-domain papers, 25 cross-domain papers, 0 additional reading references |
| [Bibliography](<bibliography.json>) | Public titles, index years, classifications, evidence levels and source links |

The cards cover 8 full-text-section checks, 64 abstract-level checks, and 24 title-only entries. Full-text entries specify the sections checked; abstract entries summarize reported scope, and title-only entries identify reading leads. Detailed method and result claims require the cited sections and versions.

The verification cutoff is **2026-10-02**. This curated reading review selects papers for research-method learning and continues to evolve. Index years, preprint versions and formal publication dates may differ; paper-level notes state these distinctions. Coverage overlaps with related field repositories, so counts across repositories cannot be added as unique papers.

## Sources and corrections

The reviews are educational summaries with links to original papers and official publication pages. Paper titles and research credit remain with their authors. Original papers can be consulted through the source links. Numerical or theoretical claims should be checked against the cited version and its assumptions. Corrections should identify the paper, version and supporting source.


## Read by research theme

Papers are grouped into chapters; each entry uses its full original title. The discussions are written in Chinese.

- [推荐模型与表示学习](<%E8%AE%BA%E6%96%87%E8%A7%A3%E8%AF%BB/01-%E6%8E%A8%E8%8D%90%E6%A8%A1%E5%9E%8B%E4%B8%8E%E8%A1%A8%E7%A4%BA%E5%AD%A6%E4%B9%A0.md>)（26）
- [搜索检索与排序](<%E8%AE%BA%E6%96%87%E8%A7%A3%E8%AF%BB/02-%E6%90%9C%E7%B4%A2%E6%A3%80%E7%B4%A2%E4%B8%8E%E6%8E%92%E5%BA%8F.md>)（17）
- [个性化与对话交互](<%E8%AE%BA%E6%96%87%E8%A7%A3%E8%AF%BB/03-%E4%B8%AA%E6%80%A7%E5%8C%96%E4%B8%8E%E5%AF%B9%E8%AF%9D%E4%BA%A4%E4%BA%92.md>)（8）
- [生成式模型与智能体](<%E8%AE%BA%E6%96%87%E8%A7%A3%E8%AF%BB/04-%E7%94%9F%E6%88%90%E5%BC%8F%E6%A8%A1%E5%9E%8B%E4%B8%8E%E6%99%BA%E8%83%BD%E4%BD%93.md>)（33）
- [数据隐私与可信推荐](<%E8%AE%BA%E6%96%87%E8%A7%A3%E8%AF%BB/05-%E6%95%B0%E6%8D%AE%E9%9A%90%E7%A7%81%E4%B8%8E%E5%8F%AF%E4%BF%A1%E6%8E%A8%E8%8D%90.md>)（7）
- [推荐搜索的交叉方法](<%E8%AE%BA%E6%96%87%E8%A7%A3%E8%AF%BB/06-%E6%8E%A8%E8%8D%90%E6%90%9C%E7%B4%A2%E7%9A%84%E4%BA%A4%E5%8F%89%E6%96%B9%E6%B3%95.md>)（5）

## Export references

Create a UTF-8 RIS file from selected paper IDs in reading order. Omit the IDs to export the entire catalog. Each record includes its title, source link and research domains. The catalog year and evidence level are saved as a note.

```sh
python export_ris.py P010 P092 --output reading.ris
```

To narrow a reading list, repeat `--index-year` for any of several catalog years. `--domain` matches an exact primary or related label in `bibliography.json`. Evidence increases from `title` through `abstract` to `fulltext`. The filters apply together after ID selection and preserve its order. An empty result leaves the destination untouched.

```sh
python export_ris.py --index-year 2025 --min-evidence abstract --domain "推荐、搜索与个性化" --output filtered.ris
```

## BibTeX export

Choose a `.bib` destination to reuse the same IDs, filters and ordering. UTF-8 entries preserve title case, domain keywords and source URLs. Canonical DOI links and numeric arXiv abstract links also supply identifiers. Keys are local to this catalog. Check authors and publication dates at the source before citing. The index year appears only in a note.

```sh
python export_ris.py --output reading.bib --min-evidence fulltext
```

## Find papers by title

```sh
python export_ris.py --title "Recommendation" --output shortlist.bib
```

Repeat `--title` to require every substring. Matching ignores case and trims the search terms. Combine it with IDs, year, domain or evidence filters for either format. Blank terms and empty selections leave the destination untouched.

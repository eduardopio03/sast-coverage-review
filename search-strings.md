# Search strings

Database searches of the state-of-the-art review. No filter on publication year or document type was applied to the final versions below. Dates are DD-MM-YYYY.

| Query | Purpose |
|---|---|
| Q1 | Studies that map rules of SAST tools to CWE |
| Q2 | Evaluations of SAST tools on real vulnerabilities |
| Q3 | Approaches that generate SAST rules, queries or checkers with LLMs |

## Records per search

"New" counts the records not returned by an earlier search.

| Search | Date | Database | Query | Hits | New |
|---|---|---|---|---|---|
| 1 | 07-11-2026 | Scopus | Q1, first version | 35 | 35 |
| 2 | 07-11-2026 | Scopus | Q1 | 38 | 3 |
| 3 | 07-11-2026 | Scopus | Q2 | 196 | 192 |
| 4 | 17-11-2026 | ACM Digital Library | Q1 | 14 | 5 |
| 5 | 17-11-2026 | ACM Digital Library | Q2 | 106 | 50 |
| 6 | 18-11-2026 | IEEE Xplore | Q1 | 59 | 40 |
| 7 | 18-11-2026 | IEEE Xplore | Q2 | 324 | 241 |
| 8 | 21-11-2026 | Scopus | Q3, first version | 73 | 67 |
| 9 | 22-11-2026 | Scopus | Q3 | 76 | 2 |
| 10 | 22-11-2026 | ACM Digital Library | Q3 | 78 | 50 |
| 11 | 22-11-2026 | IEEE Xplore | Q3 | 143 | 108 |
| | | | **Total** | **1,142** | **793** |

Both first versions missed a paper known to be relevant and were extended; every result of the first version of Q3 is also returned by the final one.

## Scopus

Fields: title, abstract and keywords.

### Q1 (07-11-2026)

```text
TITLE-ABS-KEY ( ( "static analy*" OR "static code analy*" OR "static application security testing" OR SAST OR CodeQL OR Semgrep OR "quality assurance tool*" OR "bug finding" OR "static bug detector*" ) AND ( CWE OR "common weakness enumeration" ) AND ( coverage OR rule* OR mapping OR taxonomy ) )
```

### Q2 (07-11-2026)

```text
TITLE-ABS-KEY ( ( "static analy*" OR "static code analy*" OR "static application security testing" OR SAST OR CodeQL OR Semgrep OR "quality assurance tool*" OR "bug finding" OR "static bug detector*" ) AND vulnerab* AND ( "real-world" OR CVE* OR "security patch*" OR "vulnerability-fixing commit*" OR "fix commit*" ) AND ( empirical OR comparison OR comparative OR "detection rate" OR recall OR "false negative*" ) )
```

### Q3 (22-11-2026)

```text
TITLE-ABS-KEY ( ( "large language model*" OR llm* OR "language model*" OR gpt* OR "generative AI" OR "foundation model*" ) AND ( "static analy*" OR "static code analy*" OR "static application security testing" OR sast OR codeql OR semgrep OR "static checker*" OR "bug detector*" OR "taint analy*" ) AND ( ( generat* OR synthes* OR infer* OR writ* ) W/5 ( rule* OR quer* OR checker* OR specification* OR detector* OR codeql OR semgrep OR "detection code" ) ) )
```

## ACM Digital Library

Fields: title, abstract and keywords; ACM Full-Text Collection.

### Q1 (17-11-2026)

```text
(Title:("static analysis" OR "static analyses" OR "static analyzer" OR "static analyzers" OR "static analyser" OR "static analysers" OR "static code analysis" OR "static code analyzer" OR "static code analyzers" OR "static application security testing" OR SAST OR CodeQL OR Semgrep OR "quality assurance tool" OR "quality assurance tools" OR "bug finding" OR "static bug detector" OR "static bug detectors") OR Abstract:("static analysis" OR "static analyses" OR "static analyzer" OR "static analyzers" OR "static analyser" OR "static analysers" OR "static code analysis" OR "static code analyzer" OR "static code analyzers" OR "static application security testing" OR SAST OR CodeQL OR Semgrep OR "quality assurance tool" OR "quality assurance tools" OR "bug finding" OR "static bug detector" OR "static bug detectors") OR Keyword:("static analysis" OR "static analyses" OR "static analyzer" OR "static analyzers" OR "static analyser" OR "static analysers" OR "static code analysis" OR "static code analyzer" OR "static code analyzers" OR "static application security testing" OR SAST OR CodeQL OR Semgrep OR "quality assurance tool" OR "quality assurance tools" OR "bug finding" OR "static bug detector" OR "static bug detectors")) AND (Title:(CWE OR "common weakness enumeration") OR Abstract:(CWE OR "common weakness enumeration") OR Keyword:(CWE OR "common weakness enumeration")) AND (Title:(coverage OR rule* OR mapping OR taxonomy) OR Abstract:(coverage OR rule* OR mapping OR taxonomy) OR Keyword:(coverage OR rule* OR mapping OR taxonomy))
```

### Q2 (17-11-2026)

```text
(Title:("static analysis" OR "static analyses" OR "static analyzer" OR "static analyzers" OR "static analyser" OR "static analysers" OR "static code analysis" OR "static code analyzer" OR "static code analyzers" OR "static application security testing" OR SAST OR CodeQL OR Semgrep OR "quality assurance tool" OR "quality assurance tools" OR "bug finding" OR "static bug detector" OR "static bug detectors") OR Abstract:("static analysis" OR "static analyses" OR "static analyzer" OR "static analyzers" OR "static analyser" OR "static analysers" OR "static code analysis" OR "static code analyzer" OR "static code analyzers" OR "static application security testing" OR SAST OR CodeQL OR Semgrep OR "quality assurance tool" OR "quality assurance tools" OR "bug finding" OR "static bug detector" OR "static bug detectors") OR Keyword:("static analysis" OR "static analyses" OR "static analyzer" OR "static analyzers" OR "static analyser" OR "static analysers" OR "static code analysis" OR "static code analyzer" OR "static code analyzers" OR "static application security testing" OR SAST OR CodeQL OR Semgrep OR "quality assurance tool" OR "quality assurance tools" OR "bug finding" OR "static bug detector" OR "static bug detectors")) AND (Title:(vulnerab*) OR Abstract:(vulnerab*) OR Keyword:(vulnerab*)) AND (Title:("real-world" OR CVE* OR "security patch" OR "security patches" OR "vulnerability-fixing commit" OR "vulnerability-fixing commits" OR "fix commit" OR "fix commits") OR Abstract:("real-world" OR CVE* OR "security patch" OR "security patches" OR "vulnerability-fixing commit" OR "vulnerability-fixing commits" OR "fix commit" OR "fix commits") OR Keyword:("real-world" OR CVE* OR "security patch" OR "security patches" OR "vulnerability-fixing commit" OR "vulnerability-fixing commits" OR "fix commit" OR "fix commits")) AND (Title:(empirical OR comparison OR comparative OR "detection rate" OR recall OR "false negative" OR "false negatives") OR Abstract:(empirical OR comparison OR comparative OR "detection rate" OR recall OR "false negative" OR "false negatives") OR Keyword:(empirical OR comparison OR comparative OR "detection rate" OR recall OR "false negative" OR "false negatives"))
```

### Q3 (22-11-2026)

```text
(Title:("large language model" OR "large language models" OR "language model" OR "language models" OR LLM* OR GPT* OR "generative AI" OR "foundation model" OR "foundation models") OR Abstract:("large language model" OR "large language models" OR "language model" OR "language models" OR LLM* OR GPT* OR "generative AI" OR "foundation model" OR "foundation models") OR Keyword:("large language model" OR "large language models" OR "language model" OR "language models" OR LLM* OR GPT* OR "generative AI" OR "foundation model" OR "foundation models")) AND (Title:("static analysis" OR "static analyses" OR "static analyzer" OR "static analyzers" OR "static analyser" OR "static analysers" OR "static code analysis" OR "static code analyzer" OR "static code analyzers" OR "static application security testing" OR SAST OR CodeQL OR Semgrep OR "static checker" OR "static checkers" OR "bug detector" OR "bug detectors" OR "taint analysis" OR "taint analyses") OR Abstract:("static analysis" OR "static analyses" OR "static analyzer" OR "static analyzers" OR "static analyser" OR "static analysers" OR "static code analysis" OR "static code analyzer" OR "static code analyzers" OR "static application security testing" OR SAST OR CodeQL OR Semgrep OR "static checker" OR "static checkers" OR "bug detector" OR "bug detectors" OR "taint analysis" OR "taint analyses") OR Keyword:("static analysis" OR "static analyses" OR "static analyzer" OR "static analyzers" OR "static analyser" OR "static analysers" OR "static code analysis" OR "static code analyzer" OR "static code analyzers" OR "static application security testing" OR SAST OR CodeQL OR Semgrep OR "static checker" OR "static checkers" OR "bug detector" OR "bug detectors" OR "taint analysis" OR "taint analyses")) AND (Title:(generat* OR synthes* OR infer* OR writ*) OR Abstract:(generat* OR synthes* OR infer* OR writ*) OR Keyword:(generat* OR synthes* OR infer* OR writ*)) AND (Title:(rule* OR quer* OR checker* OR specification* OR detector* OR CodeQL OR Semgrep OR "detection code") OR Abstract:(rule* OR quer* OR checker* OR specification* OR detector* OR CodeQL OR Semgrep OR "detection code") OR Keyword:(rule* OR quer* OR checker* OR specification* OR detector* OR CodeQL OR Semgrep OR "detection code"))
```

## IEEE Xplore

Fields: all metadata (Command Search).

### Q1 (18-11-2026)

```text
("All Metadata":"static analy*" OR "All Metadata":"static code analy*" OR "All Metadata":"static application security testing" OR "All Metadata":SAST OR "All Metadata":CodeQL OR "All Metadata":Semgrep OR "All Metadata":"quality assurance tool*" OR "All Metadata":"bug finding" OR "All Metadata":"static bug detector*") AND ("All Metadata":CWE OR "All Metadata":"common weakness enumeration") AND ("All Metadata":coverage OR "All Metadata":rule* OR "All Metadata":mapping OR "All Metadata":taxonomy)
```

### Q2 (18-11-2026)

```text
("All Metadata":"static analy*" OR "All Metadata":"static code analy*" OR "All Metadata":"static application security testing" OR "All Metadata":SAST OR "All Metadata":CodeQL OR "All Metadata":Semgrep OR "All Metadata":"quality assurance tool*" OR "All Metadata":"bug finding" OR "All Metadata":"static bug detector*") AND ("All Metadata":vulnerab*) AND ("All Metadata":"real-world" OR "All Metadata":CVE* OR "All Metadata":"security patch*" OR "All Metadata":"vulnerability-fixing commit*" OR "All Metadata":"fix commit*") AND ("All Metadata":empirical OR "All Metadata":comparison OR "All Metadata":comparative OR "All Metadata":"detection rate" OR "All Metadata":recall OR "All Metadata":"false negative*")
```

### Q3 (22-11-2026)

```text
("large language model" OR "large language models" OR LLM OR LLMs OR GPT OR "language model" OR "language models" OR "generative AI" OR "foundation model" OR "foundation models") AND ("static analy*" OR "static code analy*" OR "static application security testing" OR SAST OR CodeQL OR Semgrep OR "static checker" OR "static checkers" OR "bug detector" OR "bug detectors" OR "taint analy*") AND ((generat* OR synthes* OR infer* OR writ*) NEAR/5 (rule OR rules OR query OR queries OR checker OR checkers OR specification OR specifications OR detector OR detectors OR CodeQL OR Semgrep OR "detection code"))
```

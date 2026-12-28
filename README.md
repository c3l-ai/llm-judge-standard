# Validating LLM Judges in the Social Sciences

**A proposed standard. Working draft, version 0.1.** Read it at [c3l-ai.github.io/llm-judge-standard](https://c3l-ai.github.io/llm-judge-standard/).

Srecko Joksimovic, Oscar Deho, Paggie Liu, Linxuan Zhao, Haiyue Wang and Xuwei Zhang

Centre for Change and Complexity in Learning (C3L) and School of Education, Adelaide University

## The framework at a glance

LLM judges now label social media posts, code interview data and score student work. There is no agreed way of establishing when their judgements can be trusted. This framework treats a judge as a measurement instrument that has to be **valid**, **reliable** and **stable**.

It opens with a scope declaration, moves through six stages and closes with a validation record. Each stage ends with a check that must pass before the next begins. A failed check returns the work to an earlier stage.

![The six-stage framework, from scope declaration to validation record](figures/framework.png)

| Step | Serves | Check that must pass | Completed |
|:--|:--|:----|:--|
| [Scope declaration](https://c3l-ai.github.io/llm-judge-standard/stages/scope.html) | All three | A reader can tell what falls inside and outside the evaluation | Once |
| [1. Construct specification](https://c3l-ai.github.io/llm-judge-standard/stages/stage-1.html) | Validity | Independent coders agree on the boundary cases | For each construct |
| [2. Gold standard](https://c3l-ai.github.io/llm-judge-standard/stages/stage-2.html) | Validity | Human agreement is reported and held-out items are set aside | For each construct |
| [3. Measurement protocol](https://c3l-ai.github.io/llm-judge-standard/stages/stage-3.html) | All three | The protocol and validation plan are fixed and dated | Once |
| [4. Validation](https://c3l-ai.github.io/llm-judge-standard/stages/stage-4.html) | Validity | The judge meets the level of agreement set in the plan | For each construct |
| [5. Reliability](https://c3l-ai.github.io/llm-judge-standard/stages/stage-5.html) | Reliability | Judgements recur across calls, judges or wordings | For each construct |
| [6. Stability](https://c3l-ai.github.io/llm-judge-standard/stages/stage-6.html) | Stability | Components are versioned and triggers for re-assessment are declared | Once |
| [Validation record](https://c3l-ai.github.io/llm-judge-standard/stages/record.html) | All three | The record is published | For each construct |

This is a proposal and it is open for comment. It becomes a standard only if a wider community agrees on it.

## Comment

- Select text on any page of the site and choose *Annotate* (Hypothesis, free account).
- Or [open an issue](../../issues/new/choose) and give the requirement number, such as 2.3.

See [CONTRIBUTING.md](CONTRIBUTING.md) for what helps most.

## What is here

| Path | Content |
|---|---|
| `index.qmd` | The framework at a glance and how to take part |
| `stages/` | Numbered requirements and a check for each stage |
| `templates/` | Blank templates, two worked examples and a guide to existing evaluations |
| `paper/` | The full text of the paper |
| `open-questions.qmd` | Where we most need other views |
| `process.qmd` | How the draft becomes a standard |

The prompts for existing SignalsLab evaluations are in [c3l-ai/signalslab-evals-setup](https://github.com/c3l-ai/signalslab-evals-setup).

## Build locally

Install [Quarto](https://quarto.org/docs/get-started/), then run `quarto preview`. A push to `main` renders and publishes the site through GitHub Actions.

## How to cite

> Joksimovic, S., Deho, O. B., Liu, P., Zhao, L., Wang, H., & Zhang, X. (2026). *Validating LLM judges in the social sciences: A proposed standard* (Version 0.1) [Working draft]. Centre for Change and Complexity in Learning, Adelaide University. https://c3l-ai.github.io/llm-judge-standard

```bibtex
@techreport{joksimovic2026validating,
  title       = {Validating {LLM} Judges in the Social Sciences: A Proposed Standard},
  author      = {Joksimovic, Srecko and Deho, Oscar B. and Liu, Paggie and Zhao, Linxuan and Wang, Haiyue and Zhang, Xuwei},
  year        = {2026},
  institution = {Centre for Change and Complexity in Learning, Adelaide University},
  type        = {Working draft},
  number      = {Version 0.1},
  url         = {https://c3l-ai.github.io/llm-judge-standard}
}
```

Other formats: [BibTeX](cite/validating-llm-judges.bib), [RIS](cite/validating-llm-judges.ris), [EndNote](cite/validating-llm-judges.enw), [CSL JSON](cite/validating-llm-judges.json). Please cite the version number, as the requirements will change.

When the version changes, update the files in `cite/`, `CITATION.cff`, this section and the APA entry in `index.qmd`.

## Licence

[CC BY 4.0](LICENSE)

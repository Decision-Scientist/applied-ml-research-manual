# Designing and Defending Applied ML Research

Last revised: 17 December 2026. Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## What this is

This manual writes down a few research skills that are normally learned without being written down: how to design a study, check a result, and defend a claim. In this lab you learn them in seminars and through mentoring, by presenting, being questioned, and revising. Ideally you would acquire them there, without any manual. This manual belongs to that same kind of learning and does not replace it.

It works through the "why" questions an examiner asks about a machine learning (ML) paper or thesis. Weekly seminar reports are early versions of the same argument, so use it from your first report.

## Why write these skills down

A comment in seminar usually carries several concerns at once. To act on it, you first have to work out which concerns it contains, and that is hard when nobody has named them for you.

| A comment you may hear | Concerns it may contain |
| --- | --- |
| "Is this really better?" | **Comparison:** was the baseline tuned as carefully as your method? **Attribution:** is the gain larger than the spread over random seeds? |
| "Why did you add this module?" | **Design:** what happens without it? **Mechanism:** is your explanation tested, or still a hypothesis? |
| "So what?" | **Problem:** who needs this? **Boundary:** how far does the claim reach? |

The manual separates these concerns into eight named questions. For each one it says what a good answer contains and what to run. Once you can tell which question a comment is asking, feedback from seminars and mentoring becomes much easier to use.

## What the lab already provides

Murata Lab prepares a great deal for its students. This manual is a small addition to these materials and assumes you use them.

| Lab material | What it gives you | Where this manual connects |
| --- | --- | --- |
| [Guide for new members](https://www.net.c.titech.ac.jp/join-us-j.html) (Japanese) | Expectations, core reading, and the thesis milestones | The manual prepares the argument you present at each milestone |
| [Books](https://sites.google.com/site/muratalaboratory/home/books) | Network science, data mining, and a classic on scientific writing in Japanese | The network-science books are the background for the [Why a graph?](manual/03-why-a-graph.md) chapter; the writing book supports communication |
| [Tools](https://sites.google.com/site/muratalaboratory/home/tools) | Software for network analysis, visualization and ML | Tools run experiments; this manual is about deciding which to run and what they show |

## The chapters

The manual is a set of Markdown files in `manual/`. Read the first four once, about forty-five minutes in total. Open the others when the situation in the last column arises. Working words such as baseline, seed and control are explained in the [Glossary](manual/10-glossary.md).

| Chapter | What it gives you | Open it when |
| --- | --- | --- |
| [Why design first](manual/01-why-design-first.md) | Why design, verification and communication decide what your experiments are worth | Once, at the start |
| [The why questions](manual/02-the-why-questions.md) | The eight questions, the objective, and the ledger that ties each claim to its evidence | Once, at the start. Then before every seminar report |
| [Why a graph?](manual/03-why-a-graph.md) | The question applied work adds, and three controls that answer it | Once, and whenever your method uses a graph |
| [Working with AI](manual/04-working-with-ai.md) | How to use AI heavily and still be able to answer "why" yourself | Once, and whenever AI did part of your work |
| [Floor](manual/05-floor.md) | What a thesis must contain when time is short | A deadline is near and something has to be cut |
| [Lookup manual](manual/06-lookup-manual.md) | One entry per question: how it is asked, weak and strong answers, what to run | You are stuck on one question, or you got a comment you could not answer |
| [Reading a paper](manual/07-reading-a-paper.md) | Two published papers graded row by row, one left as an exercise, and three checks for how far to trust a paper | You want to see a ledger in use, you are reading a paper closely, or you will present one |
| [Commenter probes](manual/08-commenter-probes.md) | Questions anyone can ask without knowing your subfield | You are commenting on someone else's report |
| [AI examiner](manual/09-ai-examiner.md) | A prompt that makes an AI question you before a human does, on your own work or on a paper you are reading | The evening before a seminar report, a paper introduction or a defense |
| [Glossary](manual/10-glossary.md) | The manual's working words, one line each | A word is unfamiliar |
| [Bibliography](manual/11-bibliography.md) | Free guides to ML research method and writing, in English and Japanese | You want to read further |

## Files you can copy

| File | Use |
| --- | --- |
| [templates/ledger.md](templates/ledger.md), [templates/ledger.csv](templates/ledger.csv) | The claim and evidence ledger, empty, with the objective above it |
| [templates/ai-use-log.md](templates/ai-use-log.md) | The weekly AI-use log |
| [prompts/ai-examiner.txt](prompts/ai-examiner.txt) | The examiner prompt as plain text, to give to any AI assistant |

## Using this repository

- **To read:** click a chapter above. GitHub shows each file as a formatted page.
- **To keep a copy:** use the green Code button and choose Download ZIP.
- **To use with an AI assistant:** attach the chapter you need, or the whole `manual/` folder, and ask your question. For a rehearsal, give it `prompts/ai-examiner.txt`.
- **To suggest a correction:** open an issue on this repository, naming the chapter and the sentence.

AI tools are welcome at every step of this manual. The [Working with AI](manual/04-working-with-ai.md) chapter explains how to use them and still own every claim.

## Authorship and licence

**Author and maintainer:** Norimasa KOBAYASHI ([Decision-Scientist](https://github.com/Decision-Scientist) on GitHub), who chose the questions, directed every revision and answers for the content.

**How it was written:** the text was drafted and revised with Claude, an AI model made by Anthropic, over a long working conversation. Links and bibliographic details were checked with the same tool. Most sources were read through automatic summaries, and each chapter says at what level its sources were checked. Claude is not listed as an author, for the reason this manual gives its readers: an author is someone who can answer for the work.

**Licence:** the text, the templates and the examiner prompt are offered under the Creative Commons Attribution 4.0 International licence (CC BY 4.0). You may copy and adapt them, including for your own lab, if you credit the author and this repository (see [CITATION.cff](CITATION.cff)). The full terms are in the [LICENSE](LICENSE) file and at <https://creativecommons.org/licenses/by/4.0/>.

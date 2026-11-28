# Board Game Rules Referee

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jameswangwcw/IAT360-NLP-Project/blob/main/board_game_rules_referee.ipynb)

IAT 360 · Team 5 · Option 2

Ask a question about base CATAN or classic Monopoly and get a short ruling that cites the rulebook page or section. Players select the game before asking so the search stays within the right rulebook.

## Getting started

1. Open the notebook in Colab and choose **Runtime → Run all** to try the starter. The sample uses invented rules and runs with Python’s standard library on a CPU.
2. Use **File → Save a copy in Drive** for your own edits, or **File → Save a copy in GitHub** to save to a branch.
3. Work through the notebook’s TODOs to replace the sample with rulebook data and connect the retrieval and generation models.

## Data and evaluation

- The initial corpus is 24 PDF pages across the two games. Record the rulebook edition, PDF page and printed page when they differ, section, category, and source URL when cleaning and chunking the text. [Base CATAN rulebook (16 pages)](https://www.catan.com/sites/default/files/2021-06/catan_base_rules_2020_200707.pdf) · [Classic Monopoly rulebook (8 pages)](https://www.hasbro.com/common/instruct/00009.pdf)
- Embed chunks with `all-MiniLM-L6-v2` and use a FAISS index scoped to the selected game. Compare 3-, 5-, and 8-sentence chunks by how often the correct page or section appears in the top results.
- Use Llama 3.2 3B Instruct to generate answers from retrieved passages. Include a citation for supported rulings, ask the player to switch games when their question names another game, and decline off-topic questions or questions the rulebook cannot answer. [Model card](https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct)
- Plan for 120 verified questions (30 per team member) spanning common rules, edge cases, unanswerable questions, and adversarial prompts. Compare the same model with and without retrieval for answer correctness, citation correctness, and unsupported rulings.
- Check publisher terms before sharing extracted rulebook text. Keep credentials in Colab Secrets and document any collection or retention of player questions.

## Course references

- [Week 2 text generation](https://github.com/IAT-ExploringAI-2026/NLP-Week2-Text-Generation) for the RAG and Llama notebooks.
- [Week 1 text classification](https://github.com/IAT-ExploringAI-2026/NLP-Week1-Text-Classification) for embeddings and evaluation.

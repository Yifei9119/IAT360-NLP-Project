# Board Game Rules Referee

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jameswangwcw/IAT360-NLP-Project/blob/main/board_game_rules_referee.ipynb)

IAT 360 · Team 5 · Option 2

Ask a question about base CATAN or classic Monopoly and get a short ruling that cites the rulebook page or section. Players select the game before asking so the search stays within the right rulebook.

## Getting started

1. Put `Catan_Base_Rulebook.txt` and `Monopoly_Rulebook.txt` in **My Drive → IAT 360 Project Files → NLP project**. If the shared project folder only appears under **Shared with me**, add a shortcut to **My Drive**.
2. Open the notebook in Colab and run the Drive setup cell. Authorize the mount and edit the folder path in that cell if your shortcut is elsewhere.
3. Run the data and retrieval cells. For Llama answers, use a GPU runtime and add an `HF_TOKEN` with model access to Colab Secrets. Set `LOAD_GENERATION_MODEL = False` for a retrieval-only preview.

## Data and evaluation

- The initial corpus is 24 PDF pages across the two games. Extract plain text, remove repeated headers and footers, and preserve the page and section headings. Label each chunk with the game, edition, PDF page, printed page when it differs, section, rule category, and source URL. [Base CATAN rulebook (16 pages)](https://www.catan.com/sites/default/files/2021-06/catan_base_rules_2020_200707.pdf) · [Classic Monopoly GB rulebook (8 pages)](https://902231.app.netsuite.com/core/media/media.nl?id=488686&c=902231&h=9fc37d8b226fe536bbfe&_xt=.pdf)
- Embed chunks with `all-MiniLM-L6-v2` and store them in a searchable pandas DataFrame, following the Week 2 RAG lab. Filter rows by the selected game before ranking them. Compare 3-, 5-, and 8-sentence chunks by how often the correct page or section appears in the top results.
- Use Llama 3.2 3B Instruct to generate a short ruling with the retrieved passage’s page and section. Ask for clarification if the game is unclear or ask the player to switch if they name a different game. Decline off-topic questions and questions without enough rulebook evidence. [Model card](https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct)
- Write and verify 120 questions (30 per team member) spanning common rules, edge cases, unanswerable questions, and adversarial prompts. Compare the same model with and without retrieval. Grade each answer as correct, partially correct, or incorrect, check whether cited pages or sections match the answer key, and flag any ruling the rulebook fails to support.
- Check how wording and language affect answers. Check publisher terms before sharing extracted rulebook text. Keep credentials in Colab Secrets and document how player questions are received, cleaned, and stored in each deployment.

## Course references

- [Week 2 RAG notebook](https://github.com/IAT-ExploringAI-2026/NLP-Week2-Text-Generation/blob/main/Retrieval_Augmented_Generation_%28RAG%29.ipynb) for the pandas retrieval method.
- [Week 2 text generation](https://github.com/IAT-ExploringAI-2026/NLP-Week2-Text-Generation) for the Llama lab.
- [Week 1 text classification](https://github.com/IAT-ExploringAI-2026/NLP-Week1-Text-Classification) for embeddings and evaluation.

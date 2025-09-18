📘 Evaluation
🔹 Evaluation Datasets

ASSET: Contains multiple simplifications for each input, useful for robust evaluation.

WikiLarge Test Split: Standard benchmark.

🔹 Metrics

SARI (System output Against References and against the Input sentence):

Primary metric for simplification.

Evaluates how well words are kept, deleted, or added.

BLEU (Bilingual Evaluation Understudy):

Measures n-gram overlap between system output and references.

Useful for fluency but not simplification adequacy.

FKGL (Flesch-Kincaid Grade Level):

Measures readability. Lower scores = simpler text.

🔹 Example Evaluation

Input:

"The culinary specialist prepared a sophisticated meal for the distinguished guests."

Reference Simplification:

"The chef made a fancy meal for the guests."

Model Output:

"The chef prepared a special meal for the guests."

SARI = 37.8

BLEU = 71.2

FKGL = 7.5 → 4.1

🔹 Human Evaluation

Alongside automated metrics, human judges can rate:

Fluency (naturalness of output).

Adequacy (preserving original meaning).

Simplicity (ease of understanding).
🏗️ Model Architecture

This project adopts a Seq2Seq (Sequence-to-Sequence) architecture for Text Simplification, where a BERT encoder processes the complex input sentence, and a GPT-2 decoder generates the simplified output.

🔹 Components
1. Encoder – BERT

Model: BERT (Bidirectional Encoder Representations from Transformers)

Role: Converts the input complex sentence into contextualized embeddings.

Strengths:

Captures bidirectional context (left and right dependencies).

Strong understanding of syntax and semantics.

2. Decoder – GPT-2

Model: GPT-2 (Generative Pretrained Transformer-2)

Role: Generates simplified text based on encoder output.

Strengths:

Autoregressive language modeling.

Produces fluent and human-like sentences.

3. Seq2Seq Training

Uses cross-entropy loss between generated tokens and ground-truth simplified tokens.

Teacher forcing is applied during training for stability.

🔹 Workflow

Input (Complex Sentence):
→ Tokenized using BERT tokenizer.

Encoding:
→ BERT produces dense embeddings.

Decoding:
→ GPT-2 takes encoder embeddings + generates simplified text token by token.

Output (Simplified Sentence):
→ Tokens decoded back to human-readable text.
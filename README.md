# LSTMs and Email Generation
A tutorial that I had put together for explaining LSTMs and their advantages compared to RNNs and presented recently
The objective of the tutorial was to come out with an understanding of:

1. What are RNNs and what are the applications of RNNs?
2. Why choose LSTMs over RNNS?
3. Where to apply LSTMs?

The presentation is followed by a code walkthrough of using LSTMs for a Email Generation use case where a sequence to sequence LSTM model is used. The model is trained on text from conversations (email) and generate. 

Note: This is a skeletal repository of my work and does not contain data that was originally used for the model due to privacy reasons.
---

## Why This Matters & What I'd Do Differently Today

- **Why this matters**: Walking through why vanilla RNNs suffer from vanishing gradients—and how LSTM cell states and gating preserve longer-range context—builds intuition that still transfers directly to modern sequence modeling and recurrent/state-space architectures.
- **What I'd do differently today**:
  - For practical email generation, replace a character-level seq2seq LSTM with a pre-trained Transformer (or a lightweight LoRA fine-tuned small LLM) using subword tokenization (BPE/SentencePiece), which handles long-range dependencies and rare words far better.
  - Add quantitative evaluation (perplexity, BLEU/ROUGE, and decoding-strategy comparisons like beam search vs. nucleus sampling) alongside qualitative samples, and include a synthetic/public dataset (e.g., Enron emails) so the notebook runs end-to-end out of the box.

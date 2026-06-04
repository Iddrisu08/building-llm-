# Build a Large Language Model (From Scratch) — Project Plan

Implementing Sebastian Raschka's *Build a Large Language Model (From Scratch)*
Reference repo: https://github.com/rasbt/LLMs-from-scratch

## Guiding rules

- **Deliverable first.** The spine is **Chapters 2 → 7**, using only the `01_main-chapter-code` folder in each. Ignore every bonus folder for now.
- **Protect the end of Chapter 5.** That's the first point where you have a complete, working LLM that generates real text. If time runs short, that is your minimum viable deliverable; Ch6–7 are stretch.
- **Re-type, don't copy-paste.** Read his code → understand it → close it → write your own version in this repo.
- **Park every rabbit hole** in `LATER.md` instead of chasing it.

**Definition of done:** I built a GPT from scratch that loads pretrained weights, generates coherent text (end of Ch5), and can be fine-tuned to follow instructions (end of Ch7).

---

## Setup

- [ ] Create my own repo (separate from his — he is read-only reference)
- [ ] Create a virtual environment (venv / conda / pixi)
- [ ] Install + pin dependencies from his `requirements.txt`
- [ ] Create `LEARNINGS.md` (for the "why" behind each concept)
- [ ] Create `LATER.md` (parking lot for all bonus material)
- [ ] (If PyTorch feels shaky) Work through Appendix A: Intro to PyTorch

---

## Week 1 — Foundations + Attention

### Ch2 — Working with Text Data
- [ ] Simple regex tokenizer (text → tokens → IDs)
- [ ] Build a vocabulary + handle special/unknown tokens
- [ ] Byte-pair encoding with `tiktoken`
- [ ] Sliding-window data sampling + `Dataset` / `DataLoader`
- [ ] Token embeddings
- [ ] Positional embeddings
- [ ] Re-implement the key pieces from memory
- [ ] (Optional) Chapter exercises

### Ch3 — Coding Attention Mechanisms *(budget extra time — this is the heart)*
- [ ] Simplified self-attention (no trainable weights)
- [ ] Self-attention with trainable weights (scaled dot-product)
- [ ] Causal / masked attention + dropout
- [ ] Multi-head attention (stacked, then the efficient split-heads version)
- [ ] Can I narrate every tensor-shape transformation? (batch → heads → recombine)
- [ ] Re-implement multi-head attention from memory
- [ ] (Optional) Chapter exercises

---

## Week 2 — Build It, Then Bring It to Life

### Ch4 — Implementing a GPT Model From Scratch
- [ ] Layer normalization
- [ ] GELU activation
- [ ] Feed-forward network
- [ ] Shortcut / residual connections
- [ ] Transformer block (assemble the above)
- [ ] Full `GPTModel` class
- [ ] Count parameters
- [ ] Generate text from the untrained model (greedy decoding)
- [ ] Re-implement the transformer block from memory

### Ch5 — Pretraining on Unlabeled Data  ⭐ **MILESTONE TO PROTECT**
- [ ] Cross-entropy loss + perplexity
- [ ] Train/validation split + data loaders
- [ ] Training loop
- [ ] Generate + evaluate sample text during training
- [ ] Temperature scaling + top-k sampling
- [ ] Save / load model weights
- [ ] **Load OpenAI GPT-2 pretrained weights → generate coherent text** ⭐
- [ ] Re-implement the training loop from memory

---

## Week 3 — Fine-Tuning + Polish

### Ch6 — Fine-Tuning for Classification
- [ ] Prepare the spam dataset
- [ ] Data loaders with padding
- [ ] Load pretrained model + replace the output head
- [ ] Decide which layers to unfreeze, then fine-tune
- [ ] Compute classification accuracy
- [ ] Run the finished spam classifier

### Ch7 — Fine-Tuning to Follow Instructions
- [ ] Format the instruction dataset (prompt-style formatting)
- [ ] Custom collate function (padding + target masking)
- [ ] Load pretrained model + fine-tune
- [ ] Generate / extract model responses
- [ ] Evaluate responses (e.g., scored via Ollama)

### Wrap-up
- [ ] Clean up the repo
- [ ] Write a README (what it is, how to run it, what I learned)
- [ ] Final pass over `LEARNINGS.md`

---

## Deep-Learning Discipline (re-read each session)

- Track tensor shapes obsessively — print and annotate them.
- After each chapter: close everything and rebuild the key class from memory.
- Use his summary `.py` files (`gpt.py`, `gpt_train.py`) as "did I get it right?" targets.
- Every time something clicks, write one line in `LEARNINGS.md`.
- Commit after each working concept — git history = progress log.

## LATER.md candidates (do NOT touch until the deliverable ships)

Attention variants (GQA, MLA, sliding-window, MoE, DeltaNet) · loading Qwen3 / Gemma3 / Llama weights · Gutenberg-scale pretraining · hyperparameter tuning · LoRA (Appendix E) · training-loop extras (Appendix D) · DPO preference tuning · building a UI.
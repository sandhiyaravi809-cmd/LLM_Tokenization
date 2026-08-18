# LLM Tokenization

## Project Overview

This project compares BERT and GPT-2 tokenization on the same text.

## Tokenizers Used

- BERT uses WordPiece tokenization.
- GPT-2 uses Byte Pair Encoding (BPE).

## Results

- BERT produced 154 tokens.
- GPT-2 produced 160 tokens.
- GPT-2 produced 6 more tokens than BERT for this text.

## Visualization

A bar chart was created to compare the token counts of BERT and GPT-2.

## Project Structure

- `dataset/` - Dataset and generated tokenization files
- `notebook/` - Jupyter notebook containing the analysis
- `tokenizer.py` - Tokenization code

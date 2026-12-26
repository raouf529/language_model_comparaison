# Language Models: from Trigrams to Transformers

A learning project comparing language models that predict the next word.

## Data
[WikiText-2](https://huggingface.co/datasets/Salesforce/wikitext), using its train / validation / test splits, cut into sentences and lowercased.

## Models
Trigram with add-k smoothing, feed-forward network, RNN, LSTM and a transformer written from PyTorch building blocks. The neural models start from word2vec embeddings trained on the training set. A pretrained GPT-2 is used to compare generated text.

## Results

Lower perplexity is better.

| Model | Validation perplexity | Test perplexity | Test accuracy |
|---|---|---|---|
| Trigram (add-k, k = 0.001) | 2050 | 1894 | not measured |
| Feed-forward | 253.3 | 236.7 | 21.3% |
| RNN | 159.2 | 148.5 | 24.6% |
| Transformer from scratch | 141.3 | 134.0 | 24.8% |
| LSTM | 139.4 | 131.1 | 25.7% |

## Takeaways
- Neural models do far better than the trigram model.
- The LSTM scores best here, with the small transformer close behind.
- GPT-2 writes the most fluent text (not scored).

## Run it
Open `language_model.ipynb` on Google Colab or Kaggle with a GPU and run all cells.

**Stack:** Python, PyTorch, gensim, NLTK, Hugging Face Datasets and Transformers

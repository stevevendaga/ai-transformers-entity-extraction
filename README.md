# AI entity extraction with Transformers

A token classification pipeline finds people and organizations in a sentence and reports confidence scores.

[Read the notebook](main.ipynb)

## Try it

Try a sentence with a multi-word organization and inspect how tokens split the name.

## Setup

Open [main.ipynb](https://colab.research.google.com/github/stevevendaga/ai-transformers-entity-extraction/blob/main/main.ipynb) in Colab with a GPU. Add `HF_TOKEN` to Colab Secrets and grant this notebook access. Install the packages below in a new first cell, then run the notebook in order.

```python
%pip install -q "python-dotenv" "torch" "transformers>=4.53,<5" "huggingface-hub" "sentencepiece" "sacremoses" "protobuf"
```

## Approximating French Verlan with a Seq2seq Fairseq Model

**Verlan** is a longstanding type of slang in the French language. Some of these words have been normalized to the point that they appear in standard French dictionaries.

The project here is to learn to change French words to their Verlan equivalent from citation forms and pronunciation (International Phonetic Alphabet) information.

In CoLab, I built upon the existing [seq2seq](https://google.github.io/seq2seq/) model using a T4 GPU and the Transformer model implemented in the [Fairseq](https://github.com/facebookresearch/fairseq) package.

This was a project for Linguistic 4632 - Machine Learning in Spring 2024
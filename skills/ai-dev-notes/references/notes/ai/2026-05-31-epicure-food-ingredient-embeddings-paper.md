---
title: Epicure, a multilingual food ingredient embedding paper
summary: Explainer of the Epicure arXiv paper, which trains three otherwise identical ingredient-embedding models on recipe co-occurrence, aroma chemistry, or both to see how the geometry changes.
tags: [embeddings, word2vec, metapath2vec, food, research-paper, flavor-chemistry]
source_url: https://www.instagram.com/reel/DY5Cx34xbYR/
author: "@brooke.bytes"
posted: 2026-05-31
use_when: learning how embeddings and controlled experiments work; building a recipe, ingredient-pairing or flavour-substitution feature; explaining word2vec-style vector arithmetic with a concrete example
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
Epicure is a new paper that turns each food ingredient into a 300-dimensional vector, like word2vec, so "king minus man plus woman equals queen" becomes arithmetic on ingredients. The clever part is the experiment: three models share everything except which random walks they train on, so differences in the vector space can be blamed on one cause.

## Key points
- Largest multilingual food embedding published, per the creator: about 4.14 million recipes, 7 languages, 1,790 canonical ingredients.
- Two graphs: (1) recipe co-occurrence, with an edge when two ingredients share a recipe, weighted by normalised pointwise mutual information; (2) a chemistry graph linking ingredients to FlavorDB aroma compounds, with each compound tagged with one or more of 15 flavour categories (compound replicated once per tag) so a walk can tell citrus chemistry from earthy chemistry.
- Three sibling Metapath2vec models, same architecture and hyperparameters: "cook" (recipe graph only), "chem" (chemistry only), "core" (both). Only the random walks fed to the skip-gram objective differ.
- Basil example: the recipe model returns parsley, olive oil, parmesan (the pasta plate); the chemistry model returns oregano, tarragon, rosemary (herbs sharing aroma compounds).
- SLERP (spherical linear interpolation) navigation: rotate an ingredient vector toward a target by angle theta; at 60 degrees cosine similarity to the seed is 0.5, i.e. halfway.
  - Rice rotated toward South Asian: curry leaf, urad dal, chana dal, fenugreek seed.
  - Chocolate rotated toward sweet baking: the chem model gives red bean paste, matcha powder, purple sweet potato (shared aroma molecules, little shared recipe use).
- Headline finding as stated: the chemistry model wins on almost every probe, even ones its graph never saw directly; routing context through aroma molecules acts as a structural prior on the geometry.

## Details
**Tools & links mentioned**
- Paper: "Epicure" (arXiv, May 2026); word2vec; Metapath2vec; FlavorDB.

**How to apply**
- A good template for ablation-style experiments: hold architecture and hyperparameters fixed, change one input (the walk distribution), and compare.
- For ingredient-substitution or pairing ideas, "recipe-based" and "chemistry-based" neighbours answer different questions; pick the one that matches the goal.

## Filled in from research
- The paper is arXiv:2605.22391, "Epicure: Navigating the Emergent Geometry of Food Ingredient Embeddings", submitted 21 May 2026 by Jakub Radzikowski and Josef Chen (the reel says "Jacob and Joseph"). Listing: [Hugging Face papers](https://huggingface.co/papers/2605.22391), [Emergent Mind](https://www.emergentmind.com/papers/2605.22391).
- Details from summaries (not checked against the PDF): 4.14 million recipes pooled from 11 sources; co-occurrence graph with 203,508 positive-NPMI edges; FlavorDB graph with 80,019 typed ingredient-compound edges across 15 categories. The authors note under-representation of non-East Asian cuisines and limited FlavorDB coverage. One summary says code and weights are not yet released. Sources: [DAIR.AI paper page](https://academy.dair.ai/papers/epicure), [deeplearn.org](https://deeplearn.org/arxiv/758030/epicure:-navigating-the-emergent-geometry-of-food-ingredient-embeddings).

## Review 2026-11-27
- The gap "code and weights not released" is partly out of date. The arXiv listing has ancillary files `epicure_chem.csv`, `epicure_cooc.csv`, `epicure_core.csv` and `vocab.csv`. These look like the three models' embeddings plus the vocabulary. No training code is listed. Source: [arXiv:2605.22391](https://arxiv.org/abs/2605.22391)
- The abstract says seven languages but lists nine (English, Chinese, Russian, Vietnamese, Spanish, Turkish, Indonesian, German, Indian-English). So "7 languages" is the paper's own headline figure, not an error in the reel. Same source.

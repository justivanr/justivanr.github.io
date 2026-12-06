---
title: "🗣️ Unsupervised Emotion Pattern Discovery in Long-Form Speech via Acoustic Clustering and Language Model Interpretation ♥️"
author: "Francesco Manco and Ivan Rinaldi and Roberto Anglani and Eufemia Lella and Giovanna Castellano and Gennaro Vessio"
journal: "Multimedia Tools and Applications (MTAP)"
short_journal: "MTAP"
paper_url: https://doi.org/10.1007/s11042-026-21994-0
# arxiv_pdf:
repo: https://github.com/justivanr/unsupervised_emotion_discovery
index_img: "../img/unsupervised_emotion_discovery_architecture.png"
category: Multimedia, Audio Analysis, MLLMs, Multimodal Deep Learning
sticky: 20
date: 2026-11
---

Speech emotion recognition is a key task in affective computing and multimedia analysis.However, most existing systems rely on supervised learning with predefined emotion cat-egories and labeled data, making them unsuitable for long-form, real-world conversationswhere emotional states evolve over time and manual annotation is costly or impractical.In this work, we propose an unsupervised framework for emotion analysis in extendedspoken interactions. The method integrates speaker diarization, acoustic feature extractionvia a fine-tuned Wav2Vec2 model, and clustering techniques to automatically uncoverlatent emotional patterns without the need for labeled datasets. A distinctive contributionof our approach is the use of Large Language Models to interpret the resulting clusters,generating context-aware, human-readable descriptions that go beyond discrete emotiontags. We evaluate the system on multi-speaker conversations across diverse topics, com-paring three analysis strategies: audio-only, text-only, and a hybrid approach that com-bines acoustic and linguistic cues. Results show that the hybrid method yields the mostcoherent and interpretable emotional analyses, preserving contextual consistency and sup-porting fine-grained affective interpretations. The proposed framework offers a scalable,domain-adaptable solution for emotion-rich speech analysis, opening new opportunities incustomer service, media monitoring, and empathic human-computer interaction.

![](../img/unsupervised_emotion_discovery_architecture.png)

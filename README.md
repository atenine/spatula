# Probing acoustic information through transformer-based audio encoders

Trains probes to predict manner of articulation and phone from the internal vector representations of audio encoders.

Uses [TIMITPhones'](https://github.com/IParraMartin/TIMITPhones/tree/main) map for convenience.

<img src=figures/layerwiseMoaAccuracy.png alt="a chart of layer-wise manner of articulation accuracies, by encoder. The wav2vec trend is decreasing. Whisper and voxtral trends are increasing." width=80%>
<img src=figures/layerwisePhoneAccuracy.png alt="a chart of layer-wise phone label accuracies, by encoder. Like the previous chart, the wav2vec trend is decreasing. Whisper and voxtral trends are increasing." width=80%>

## Methods:
Clips from TIMIT are split into phone segments before being passed through audio encoders. These embeddings are then time-averaged before being used to train linear classifiers with 200 neurons and ReLU activation to predict manner of articulation and phone-label.

## Usage:
The repo right now contains both trained models and .csv files containing predictions.

If you only want to generate charts and statistics for the most recent model testing run, running `draw_charts.ipynb` will be sufficient. This notebook also calculates recall, precision, and F1 statistics.

If you want to re-test the currently trained models, you'll need to first extract the TIMIT corpus into `data\darpa-timit-acousticphonetic-continuous-speech`. Next, generate test embeddings by running `generate_embeddings.ipynb`, then flip the `trainToggle` flag in the probe_training notebooks to false before running.

And if you want to run the entire experiment, you'll need to run `generate_embeddings.ipynb` before running both `probe_training.ipynb` and `phone_probe_training.ipynb` as they are.

---

*spatula is for: Slicing Pretrained Audio Transformers to Understand Layerwise Articulatory (features)*

## References:
Cormac English, P., Kelleher, J.D. and Carson-Berndsen, J. ‘Domain-informed probing of wav2vec 2.0 embeddings for phonetic features’, *Proceedings of the 19th SIGMORPHON Workshop on Computational Research in Phonetics, Phonology, and Morphology*, pp. 83–91. doi:10.18653/v1/2022.sigmorphon-1.9. (2022).

Shah, Jui, et al. "What all do audio transformer models hear? probing acoustic representations for language delivery and its structure." *arXiv preprint arXiv:2101.00387* (2021).

Dixit, Satvik, et al. "Explaining deep learning embeddings for speech emotion recognition by predicting interpretable acoustic features." *arXiv preprint arXiv:2409.09511* (2024).

Zhang, Alice, Edison Thomaz, and Lie Lu. "Transformation of audio embeddings into interpretable, concept-based representations." *2025 International Joint Conference on Neural Networks (IJCNN)*. IEEE. (2025).

Fiorio, Luan Vinícius, et al. "Unsupervised Variational Acoustic Clustering." *arXiv preprint arXiv:2503.18579* (2025).

Baevski, Alexei, et al. "wav2vec 2.0: A framework for self-supervised learning of speech representations." *Advances in neural information processing systems 33* (2020): 12449-12460.

Mohapatra, P., Pandey, A., Islam, B., & Zhu, Q. "Speech disfluency detection with contextual representation and data distillation." *In Proceedings of the 1st ACM international workshop on intelligent acoustic systems and applications (pp. 19-24)*. (2022).

Radford, Alec, et al. "Robust speech recognition via large-scale weak supervision." *International conference on machine learning*. PMLR, (2023).

Parra, Iñigo. "TIMITPhones: TIMIT Phoneme Dataset." https://github.com/IParraMartin/TIMITPhones/tree/main. (2025).

Liu, Alexander H., et al. "Voxtral." *arXiv preprint arXiv:2507.13264* (2025).

Garofolo, John S., et al. TIMIT Acoustic-Phonetic Continuous Speech Corpus LDC93S1. Web Download. Philadelphia: Linguistic Data Consortium, (1993).

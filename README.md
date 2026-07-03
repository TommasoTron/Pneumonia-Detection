# Pneumonia Detection

This directory contains notebook experiments for pneumonia detection from chest X-ray images on the Kermany dataset, together with the final report.

The work explores ensemble configurations built from CNN and Transformer architectures. The notebooks cover individual model experiments, ensemble voting strategies, and the final submission pipeline.

Main model families used include EfficientNet-B3, DenseNet-121, ResNet-18, GoogLeNet, ConvNeXt V2, and ViT. The best reported ensemble was EfficientNet-B3 + DenseNet-121 + ViT.

Best reported performance on the held-out test set:
- Accuracy: 95.52%
- Precision: 94.15%
- Recall: 98.97%
- F1-score: 96.50%
- AUC: 98.66%

Compared with related work, this result is competitive and, under a stricter held-out evaluation protocol, exceeds the figures reported by Sharma et al. (90.68%), Stephen et al. (93.73%), and Kermany et al. (92.8%), whose results were obtained on validation data or test data that influenced model selection. This makes the reported ensemble a more robust reference point for comparison.

Dataset source: D. Kermany, K. Zhang, and M. Goldbaum, *Large Dataset of Labeled Optical Coherence Tomography (OCT) and Chest X-Ray Images*, Mendeley Data, V3, 2018. https://doi.org/10.17632/rscbjbr9sj.3

See `Report.pdf` for an in depth analysis.

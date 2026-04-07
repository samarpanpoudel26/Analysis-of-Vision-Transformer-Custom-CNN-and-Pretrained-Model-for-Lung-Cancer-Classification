# Analysis-of-Vision-Transformer-Custom-CNN-and-Pretrained-Model-for-Lung-Cancer-Classification
Abstract:

Lung cancer remains one of the leading causes of cancer-related deaths worldwide,
making early and accurate detection critical. While deep learning models have shown
strong performance in CT-based classification tasks, understanding how these models
make decisions is still a major challenge in clinical settings. In this work, we compare
three different approaches: a custom convolutional neural network (CNN), a pretrained
ResNet50 model, and a Vision Transformer (ViT) built from scratch.All three models,
Vision Transformer, Custom CNN and Resnet50 achieved high classification
performance on the test data, with accuracy of 93%,97% and 98% respectively along
with consistently strong F1 score,precision, recall, and ROC-AUC scores of 0.99 each.
While these results indicate that the models perform similarly in terms of prediction, they
do not explain how each model arrives at its decisions.
To address this, we use Local Interpretable Model-Agnostic Explanations (LIME) to
visualize and analyze model behavior, particularly on misclassified images. In addition to
visual inspection, we perform a quantitative comparison by measuring correlation and
cosine similarity between explanation maps across models. Interestingly, although the
prediction outputs of the models are highly correlated, the similarity between their
explanations is significantly lower. This suggests that each architecture focuses on
different regions of the CT scans when making decisions.
Overall, this study highlights that similar performance metrics do not necessarily imply
similar reasoning. By combining performance evaluation with explainability analysis,
this work provides deeper insight into how different deep learning models behave, which
is important for building more transparent and trustworthy medical AI systems.

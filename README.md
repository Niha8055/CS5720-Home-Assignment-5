# CS5720 - Neural Networks and Deep Learning

## Home Assignment 5

**Student Name:** Niharika Mannepalli  
**Student ID:** 700775394  
**University:** University of Central Missouri  
**Department:** Computer Science and Cybersecurity  
**Semester:** Fall 2026  

## Assignment Overview

This assignment covers the following deep learning concepts:

- Generative Pre-Trained Transformer (GPT)
- Bidirectional Encoder Representations from Transformers (BERT)
- Vision Transformer (ViT)
- Transfer Learning
- Self-Supervised Learning and Autoencoders
- Generative Adversarial Networks (GANs)
- Few-Shot and Zero-Shot Learning
- Bias and Discrimination in AI
- Fairness, Accountability, and Transparency

## Assignment Answers
### 1. GPT (Generative Pre-Trained Transformer)

**(a) Primary purpose and text generation**

- GPT is designed to generate meaningful and human-like text.
- It uses a decoder-only Transformer architecture.
- It predicts the next token based on previously available tokens.
- This process continues until the required text is generated.

**(b) Pretraining and fine-tuning**

- Pretraining: GPT learns language patterns, grammar, and contextual relationships from large text datasets by predicting the next token.
- Fine-tuning: The pretrained model is further trained on task-specific datasets to improve its performance for particular applications.

### 2. BERT (Bidirectional Encoder Representations from Transformers)

**(a) Primary purpose and difference from GPT**

- BERT is designed to understand the meaning and context of text.
- It uses a Transformer encoder architecture.
- BERT considers both preceding and following words.
- GPT primarily generates text, whereas BERT primarily learns contextual representations for language understanding tasks.

**(b) Two pretraining tasks**

- Masked Language Modeling (MLM): Randomly selected tokens are masked, and BERT predicts the original tokens using surrounding context.
- Next Sentence Prediction (NSP): In the original BERT model, this task predicts whether one sentence follows another in the original text.

### 3. Vision Transformer (ViT)

**(a) Vision Transformer and image classification**

- ViT applies the Transformer architecture to image-processing tasks.
- An input image is divided into fixed-size patches.
- These patches are converted into embeddings with positional information.
- Self-attention learns relationships between image patches.
- A classification head predicts the image category.

**(b) Adapting a pretrained ViT**

- Load a ViT model pretrained on a large image dataset.
- Replace the original classification head with a new head matching the target classes.
- Freeze or fine-tune the pretrained layers.
- Train the model using the new labeled dataset.
- Evaluate its classification performance.

### 4. Transfer Learning Fundamentals

**(a) Definition and usefulness**

- Transfer learning is the process of applying knowledge learned from one task to another related task.
- It reduces the need for large labeled datasets.
- It reduces training time and computational requirements.
- It can improve performance when limited training data is available.

**(b) Two key challenges**

- Domain mismatch: Differences between source and target datasets may reduce model performance.
- Negative transfer: Previously learned features may negatively affect performance when the source and target tasks are insufficiently related.

### 5. Self-Supervised Learning and Autoencoders

**(a) Self-supervised learning**

- Self-supervised learning creates training targets from the available data itself.
- It does not require manually assigned labels for pretraining.
- Supervised learning requires externally provided labels.
- Predicting masked words in a sentence is an example of self-supervised learning.

**(b) Encoder and decoder**

- Encoder: Converts the input into a latent representation that captures important features.
- Decoder: Uses the latent representation to reconstruct the original input.
- The autoencoder learns by minimizing reconstruction error between the original and reconstructed inputs.

### 6. Generative Adversarial Networks (GANs)

**(a) Two main components**

- Generator: Produces synthetic data, such as images, from random noise or latent inputs.
- Discriminator: Determines whether the input data is real or generated.

**(b) Adversarial training**

- The generator attempts to produce realistic images that deceive the discriminator.
- The discriminator learns to distinguish real images from generated images.
- Feedback from the discriminator helps the generator improve.
- Through repeated adversarial training, the generator can learn to produce increasingly realistic images.

### 7. Few-Shot and Zero-Shot Learning

**(a) Difference between few-shot and zero-shot learning**

- Few-shot learning performs a new task using a small number of labeled examples.
- Zero-shot learning performs a new task without labeled training examples for the target classes.
- Few-shot learning uses limited examples, while zero-shot learning relies on previously acquired knowledge or semantic information.

**(b) CLIP and zero-shot image classification**

- CLIP stands for Contrastive Language-Image Pretraining.
- It uses an image encoder and a text encoder.
- Both encoders map images and text into a shared embedding space.
- Text descriptions are created for the possible image categories.
- CLIP compares the image embedding with the text embeddings.
- The category with the highest similarity score is selected as the predicted class.

### 8. Bias and Discrimination in AI

**(a) Example of AI discrimination**

Facial recognition systems can demonstrate demographic bias when their training datasets contain unequal representation of different demographic groups. A system may achieve higher accuracy for well-represented groups and higher error rates for underrepresented groups. This can lead to unfair outcomes in applications such as identity verification.

**(b) Effects of biased training data**

- Machine learning models learn patterns from their training datasets.
- Underrepresentation of certain groups can result in unequal prediction accuracy.
- Historical discrimination in training data may be reproduced by the model.
- These biases can result in unfair decisions in employment, healthcare, lending, and other applications.

### 9. Fairness, Accountability, and Transparency (FAT)

**(a) Definitions**

- Fairness: Ensuring that AI systems avoid unjust discrimination and provide equitable outcomes.
- Accountability: Establishing responsibility for AI decisions, performance, and potential harms.
- Transparency: Making AI systems, their decision-making processes, and limitations understandable to relevant stakeholders.

**(b) Two approaches to improving fairness**

- Data balancing: Improve representation of underrepresented groups through appropriate sampling and data collection to reduce training-data bias.
- Fairness-aware training: Use fairness constraints or modified learning objectives to reduce unjust differences in model predictions.

## Conclusion

This assignment provides an understanding of modern deep learning architectures, transfer learning techniques, generative models, and responsible artificial intelligence. These concepts demonstrate the importance of developing AI systems that are effective, reliable, fair, and transparent.

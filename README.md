# Deep Learning HW1

This project implements several fundamental deep learning models and training experiments, including:

1. Feedforward Neural Network (FNN) implemented **from scratch** with manual backpropagation (no autograd)
2. Experiments on initialization, dropout, and shuffled SGD
3. Convolutional Neural Network (CNN) with normalization comparisons
4. ResNet experiments demonstrating the importance of residual connections

Datasets used:
- Fashion-MNIST (Part 1)
- Oxford 102 Flowers (Part 2)

## Results

### Part 1 - Feedforward Neural Network (Fashion-MNIST)

#### (1a) Baseline FNN

Training accuracy: **79.87%**  
Test accuracy: **74.08%**

![Baseline FNN](outputs/figures/fnn_baseline.png)

The model converges steadily and achieves a reasonable baseline performance.  
The test loss remains slightly higher than the training loss, indicating mild overfitting.

---

#### (1b) Zero Initialization

Test accuracy: **~10%**

![Zero Init](outputs/figures/fnn_zero_init.png)

When all weights are initialized to zero, the model completely fails to learn.  
All neurons receive identical gradients during backpropagation, leading to symmetric updates and preventing the network from breaking symmetry.

This experiment demonstrates why **random initialization is essential in neural networks**.

---

#### (2a) Dropout

![Dropout](outputs/figures/fnn_dropout.png)

Although dropout is commonly used for regularization, in this experiment it did not improve performance.  
The model size and dataset complexity are relatively small, and the baseline model already shows limited overfitting.  
As a result, dropout slightly destabilizes training and reduces final accuracy.

---

#### (3) Shuffle SGD

![Shuffle SGD](outputs/figures/fnn_shuffle_sgd.png)

Shuffling the dataset each epoch improves optimization stability and helps the model converge to a better solution.  
The model reaches around **80% training accuracy** and **~78% test accuracy**, slightly outperforming the baseline configuration.

---

### Part 2 - CNN / ResNet (Oxford 102 Flowers)

#### CNN with Batch Normalization

![CNN BatchNorm](outputs/figures/cnn_batchnorm.png)

The CNN model with Batch Normalization converges quickly and achieves high training accuracy.  
However, validation performance remains relatively low, indicating **significant overfitting** due to limited dataset size.

---

#### CNN with Layer Normalization

![CNN LayerNorm](outputs/figures/cnn_layernorm.png)

Replacing BatchNorm with LayerNorm leads to slower convergence and lower final performance.  
LayerNorm does not exploit batch statistics and is generally less effective for convolutional architectures.

---

#### ResNet (without residual connections)

![ResNet No Residual](outputs/figures/resnet_no_residual.png)

Removing residual connections significantly degrades training performance.  
Residual shortcuts help mitigate the **vanishing gradient problem** and allow deeper networks to train effectively.

This experiment highlights the importance of **identity mapping in ResNet architectures**.



## Skills Demonstrated

- Neural networks from scratch
- Backpropagation implementation
- SGD optimization
- Regularization techniques (Dropout)
- CNN architecture design
- Batch Normalization vs Layer Normalization
- Residual networks (ResNet)
- Deep learning experiment analysis
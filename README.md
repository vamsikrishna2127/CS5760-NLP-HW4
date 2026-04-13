Vamsi Krishna Pamulapati
700792520

Q1 – Character-Level LSTM Language Model

This script trains a character-level LSTM language model using a small toy text corpus.

Workflow
Convert text into character indices
Pass indices through an embedding layer
Process embeddings with an LSTM
Apply a linear layer
Use softmax to obtain character probabilities
Training Details
Uses teacher forcing during training
Optimized with Adam
Loss function: Cross-Entropy Loss
Outputs
train_losses and val_losses can be visualized to analyze learning progress
Text Generation

The sample() function generates text using temperature sampling:

Lower temperature (τ): Produces safer and more repetitive text
Higher temperature (τ): Produces more diverse but potentially noisier text
Tunable Parameters

Inside train_model():

Sequence Length:
Longer sequences capture better long-range dependencies
Increase training time
Hidden Size:
Larger hidden layers improve model capacity
May increase overfitting risk
Q2 – Mini Transformer Encoder

This script implements a simplified Transformer encoder for a batch of 10 toy sentences.

Workflow
Build vocabulary from sentences
Tokenize and pad sentences to equal length
Convert tokens into embeddings
Add sinusoidal positional encodings
Pass embeddings through a Transformer encoder block
Transformer Encoder Components
Multi-Head Self-Attention
Add & Layer Normalization
Feed-Forward Network
Add & Layer Normalization
Outputs

The script prints:

Input token IDs
Shape of final contextual embeddings
Attention matrix for sentence 0, head 0
Purpose

This demonstrates how each token attends to other tokens within the same sentence.

Q3 – Scaled Dot-Product Attention

This script implements scaled dot-product attention:

𝐴
𝑡
𝑡
𝑒
𝑛
𝑡
𝑖
𝑜
𝑛
(
𝑄
,
𝐾
,
𝑉
)
=
𝑠
𝑜
𝑓
𝑡
𝑚
𝑎
𝑥
(
𝑄
𝐾
𝑇
𝑑
𝑘
)
𝑉
Attention(Q,K,V)=softmax(
d
k
	​

	​

QK
T
	​

)V
Workflow
Generate random query (Q), key (K), and value (V) tensors
Compute raw attention scores 
𝑄
𝐾
𝑇
QK
T
Scale scores by 
𝑑
𝑘
d
k
	​

	​

Apply softmax to obtain attention weights
Compute final weighted output vectors
Outputs

The script prints:

Raw attention scores
Scaled attention scores
Softmax attention weights
Final attention outputs
Why Scaling Matters

Dividing by 
𝑑
𝑘
d
k
	​

	​

 stabilizes the softmax function by preventing excessively large score magnitudes.

Week 9 – BERT vs GPT-2 Attention Visualization

This program compares the attention mechanisms of BERT and GPT-2 using Python. It loads pretrained models from Hugging Face, accepts a sentence as input, extracts attention weights from the last transformer layer, and visualizes them using heatmaps.

The program uses PyTorch, Transformers, Matplotlib, and Seaborn libraries.

BERT uses bidirectional attention, whereas GPT-2 uses causal attention, focusing only on previous tokens and itself. The heatmaps help visualize how both models distribute their attention across different tokens.

Conclusion:This experiment helps understand and compare the attention patterns of BERT and GPT-2 through actual attention weight visualizations.
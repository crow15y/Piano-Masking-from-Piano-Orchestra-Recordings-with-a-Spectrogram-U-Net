# Report update notes

## Kept as the primary reported model
- Epoch-34 checkpoint selected during the initial final-training run.
- Primary external PCD tables and figures remain based on epoch 34.

## Added as post-hoc diagnostic evidence
- Extended training from epoch 34 to epoch 84 with early stopping disabled.
- Best synthetic validation checkpoint at epoch 80: `0.090706`.
- Full epoch-1-to-84 training and validation curve.
- Vertical dashed line at the original epoch-34 checkpoint and dotted line at the epoch-35 diagnostic continuation.
- New external PCD evaluation of epoch 80.
- Comparison table and figure showing that external generalization became worse.

## Main interpretation
The complete curve does not show a simple classical overfitting pattern inside the synthetic validation setup. Both training loss and synthetic validation loss decrease overall. However, the extended diagnostic model becomes worse on external PCD recordings. The report explains this as evidence of a synthetic-to-real domain gap rather than treating longer training as an automatic improvement.

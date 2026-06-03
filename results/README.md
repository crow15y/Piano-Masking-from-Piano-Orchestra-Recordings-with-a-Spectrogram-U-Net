# Results folder

The result files are separated into the primary reported benchmark and the post-hoc extended-training diagnostic.

## Primary model
The primary reported model is the epoch-34 checkpoint. It was selected during the initial final-training run before the external PCD benchmark was inspected.

## Extended diagnostic model
The epoch-80 checkpoint is included as post-hoc diagnostic evidence. It achieved lower synthetic validation loss but worse external PCD performance.

## Extended curve files
The `extended_training_diagnostic/` folder contains:

```text
complete_history_from_epoch_1_to_84.csv
continued_50_epoch_history.csv
extended_training_report.json
```

The report figure is stored under:

```text
figures/extended_training_curve.pdf
```

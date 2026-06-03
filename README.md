# Results folder

The result files are separated into the primary reported benchmark and the post-hoc extended-training diagnostic.



## Primary model

The primary reported model is the epoch-34 checkpoint. It was selected during the initial final-training run before the external PCD benchmark was inspected.



## Extended diagnostic model

The epoch-80 checkpoint is included as post-hoc diagnostic evidence. It achieved lower synthetic validation loss but worse external PCD performance.



## Extended curve files

The `extended\\\_training\\\_diagnostic/` folder contains:

```text
complete\\\_history\\\_from\\\_epoch\\\_1\\\_to\\\_84.csv
continued\\\_50\\\_epoch\\\_history.csv
extended\\\_training\\\_report.json
```

The report figure is stored under:

```text
figures/extended\\\_training\\\_curve.pdf
```


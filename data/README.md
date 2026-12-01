# Optional dataset

The verification notebook works **without any dataset** (it generates random synthetic messages).

To test the optional AI classifier on real text, add `emergency_messages.csv` here with two columns:

```
text,label
"need a doctor, man is bleeding",Medical
"smoke coming from the second floor",Fire
```

Labels can be any set of categories (for example Medical, Fire, Flood, General Help). The notebook detects the file automatically.

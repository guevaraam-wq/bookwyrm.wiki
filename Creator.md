### Creator — Applied Well

The `Importer` class in `bookwyrm/importers/importer.py` applies the Creator pattern when it creates `ImportItem` objects. `Importer.create_item()` already has the `ImportJob`, index, raw data, and normalized data needed to initialize an import item, making it a logical place to be responsible for its creation.

```python
normalized = self.normalize_row(data, job.mappings)
normalized["shelf"] = (
    shelf_override if shelf_override else self.get_shelf(normalized)
)

ImportItem(
    job=job,
    index=index,
    data=data,
    normalized_data=normalized
).save()
```

Keeping this responsibility in the importer makes sense because it is already processing each row of the imported file and has all of the information required to construct the `ImportItem`.
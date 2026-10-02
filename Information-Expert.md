### Information Expert — Applied Well

The `Shelf` class in `bookwyrm/models/shelf.py` applies Information Expert well. The shelf contains the information needed to determine whether it can be deleted, so the `deletable` property keeps that decision with the object that has the required data.

```python
@property
def deletable(self):
    """can the shelf be safely deleted?"""
    return self.editable and not self.shelfbook_set.exists()
```

This responsibility belongs in `Shelf` because the object already knows whether it is editable and whether it contains any `ShelfBook` relationships.
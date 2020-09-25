Once you have [installed DotMotif](Installing), you can import it into a Python kernel with the following:

```python
from dotmotif import dotmotif
```

This will enable you to start building queries right away:

```python
motif = dotmotif().from_motif("""
# My Awesome Motif

Nose_Cell -> Brain_Cell
Brain_Cell -> Arm_Cell
""")
```

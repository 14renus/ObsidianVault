### bayesian inference physics
```dataview
table file.tags as "Tags"
from "Notes"
WHERE contains(file.tags, "physics") and contains(file.tags, "bayesian")
SORT file.name ASC
```
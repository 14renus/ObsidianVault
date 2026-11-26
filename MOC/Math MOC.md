### Probability

```dataview
table file.tags as "Tags"
from "Notes"
WHERE contains(file.tags, "probability")
SORT file.name ASC
```

### Metrics
```dataview
table file.tags as "Tags"
from "Notes"
WHERE contains(file.tags, "metrics") AND  !contains(file.tags, "ensemble") 
SORT file.name ASC
```

### Ensemble metrics
```dataview
table file.tags as "Tags"
from "Notes"
WHERE contains(file.tags, "metrics") AND contains(file.tags, "ensemble")
SORT file.name ASC
```
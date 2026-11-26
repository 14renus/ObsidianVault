## Transformers learning
```dataview
table file.tags as "Tags"
from "Notes"
WHERE contains(file.tags, "transformers")
SORT file.name ASC
```
## Generative modeling
### intro
```dataview
table file.tags as "Tags"
from "Notes"
WHERE contains(file.tags, "generative") AND contains(file.tags, "intro")
SORT file.name ASC
```

### applications
```dataview
table file.tags as "Tags"
from "Notes"
WHERE contains(file.tags, "generative") AND !contains(file.tags, "intro")
SORT file.name ASC
```

## Fairness 
```dataview
table file.tags as "Tags"
from "Notes"
WHERE contains(file.tags, "fairness")
SORT file.name ASC
```
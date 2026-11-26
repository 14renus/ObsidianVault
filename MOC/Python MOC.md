## package

```dataview
table file.tags as "Tags"
from "Notes"
WHERE contains(file.tags, "python") AND contains(file.tags, "package") 
SORT file.name ASC
```

## imports

```dataview
table file.tags as "Tags"
from "Notes"
WHERE contains(file.tags, "python") AND contains(file.tags, "imports") 
SORT file.name ASC
```
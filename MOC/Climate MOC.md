### Remote sensing
```dataview
table file.tags as "Tags"
from "Notes"
WHERE contains(file.tags, "remotesensing")
SORT file.name ASC
```

### Atmosphere
```dataview
table file.tags as "Tags"
from "Notes"
WHERE contains(file.tags, "atmosphere")
SORT file.name ASC
```

### Ocean
```dataview
table file.tags as "Tags"
from "Notes"
WHERE contains(file.tags, "ocean")
SORT file.name ASC
```

### Climate emulation
```dataview
table file.tags as "Tags"
from "Notes"
WHERE contains(file.tags, "climateemulation")
SORT file.name ASC
```
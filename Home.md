Welcome to the shotty-api wiki!

import shotty

s = shotty(TOKEN)

p = s.projects.get(code="")
p = s.projects.create(code="", title="")

```pyton
p = {}
```

settings = p.getSettings()
settings.get('root')

p.save()
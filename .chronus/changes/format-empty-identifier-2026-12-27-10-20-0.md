---
changeKind: fix
packages:
  - "@typespec/compiler"
---

[formatter] Keep the backticks of an empty identifier, for example an enum member named ``` `` ```, instead of removing the name.

# Type "enumeral_type"

* "tree_code_class" [[TreeCodeClass]]
* "tree_code" [[TreeCode]]
* "tree_node_kind" [[TreeNodeKind]]
* "tree_node_structure_enum" [[TreeNodeStructureEnum]]
* "tree_dump_index" [[TreeDumpIndex]]

# jq
```
[.result[].id]| unique | .[] | "* [[TreeCode::" + . + "]]"
```

# query 

```
g.V().Tag("enum").Out("name").Out("name").Has("strg","<ENUMNAME>")
.Back("enum").Out("csts").Tag("csts") 
.Back("csts")
.FollowRecursive("chan")
.Out("purp","purp").Out("strg","string")
.All()
```
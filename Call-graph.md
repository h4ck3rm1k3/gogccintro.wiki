# query 
```
nts = g.Morphism().In([ "args","body","bpos","cnst","cond","csts","dcls","decl","else","expr","flds","fn","fncs","idx","init","inst","labl","low","max","min","mngl","name","op_0","op_1","op_2","prms","purp","retn","rslt","spcs","srcp","strg","then","val","valu","vars","vfld"])
start =  g.Morphism().Has("nodetype","function_decl").Out("name").Out("strg").Tag("source")
finish = g.Morphism().In("body").Has("nodetype").Out("name").Out("strg").Tag("target")
g.V()
.Follow(start)
.FollowRecursive(nts)
.Follow(finish)
    .All();
```

# Convert to dot
```
[.result[] | { from : .source, to : .target}] |  unique | .[] |  .from + "->"+ .to + ";"
```
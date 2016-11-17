TODO: start documenting

pull from my blog post

# global SessionData
* save string table here
``` can't access bv.session_data from within "class ArchitectureName(Architecture):" AFAIK```
* currently doesn't persist AFAIK

accessibility
```
# setting
BinaryView.set_default_session_data("variable_name", "value")

# accessing
bv.session_data.variable_name
```
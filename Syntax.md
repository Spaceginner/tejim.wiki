# Syntax

tejim, while doesnt care about indentation blocks, still relies on newlines (something in-between of JSON and YAML)

there are 3 different registry types (so far):
- dictionary
- in-line value
- multi-line string

the root of any tejim's configuration file is a dictionary

so generally, every registry starts with a key, after which a special token (`:`, `=` or `!=`) and you end all of it with closing token, if it is a multi-line registry (`:` (dicitonary) or `!=` (multi-line string)), which your `key` with `\` as prefix, ie for key `setting`, closing token is `\setting`.

in order to create a dictionary, think of a name for it, then do this:

```tejim
key:
  ...
\key
```

for a value in a dictionary:

```tejim
key= value
```

and for a multi-line string:

```tejim
key!=

text, lots of it

\key
```
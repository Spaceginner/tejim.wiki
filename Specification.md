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

## key names

generally any character should word

...you may ask, are spaces allowed inside of the key name? honestly, i have no idea, but they should be with current implementation?

# Supported data types

just like YAML, it will try to guess what data type was meant.

and such, currently supported data types are:
- boolean
- integer
- floating-point
- string

it will try to convert the value to each of this in the same order, as they are introduced.

# Style

while it isnt a requirement, just follow these:
- dont put space before any of the special tokens, however always put after them
- if it is a multi-line string, put a newline before and after its value, however if it is a dictionary, don't
- if it is a dictionary, do an indentation of 4 spaces
- start with an indentatino of 0 spaces (ie lack of it)
- make key names descriptives (i hope this one was obvious)
- follow same indentation within a block
- put a newline after a dictionary

and such, following those, do **not** do this:

```tejim
   random_dict:
 username =235235235
password   =      jkfodsjiiko
           \random_dict
aaaaaa !=
hello commandeer!!!!!!!!!

how are you???????????////


\aaaaaa
```

but do **this**

```tejim
login:
    username= 235235235
    password= jkfodsjiiko
\login

welcome_msg!=

hello commandeer!!!!!!!!!

how are you???????????////

\welcome_msg
```
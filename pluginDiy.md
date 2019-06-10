# 自製 markdown 插件

## 方法一：使用 Lua Script

* [Pandoc Lua Filters](https://pandoc.org/lua-filters.html)

--lua-filter=SCRIPT

```
Transform the document in a similar fashion as JSON filters (see --filter), but use pandoc’s build-in lua filtering system. The given lua script is expected to return a list of lua filters which will be applied in order. Each lua filter must contain element-transforming functions indexed by the name of the AST element on which the filter function should be applied.

The pandoc lua module provides helper functions for element creation. It is always loaded into the script’s lua environment.

The following is an example lua script for macro-expansion:

function expand_hello_world(inline)
  if inline.c == '{{helloworld}}' then
    return pandoc.Emph{ pandoc.Str "Hello, World" }
  else
    return inline
  end
end

return {{Str = expand_hello_world}}
In order of preference, pandoc will look for lua filters in

a specified full or relative path (executable or non-executable)

$DATADIR/filters (executable or non-executable) where $DATADIR is the user data directory (see --data-dir, above).
```

## 方法 2 -- 使用 filter + 執行檔 (以 json 為輸出入)

-F PROGRAM, --filter=PROGRAM

```
Specify an executable to be used as a filter transforming the pandoc AST after the input is parsed and before the output is written. The executable should read JSON from stdin and write JSON to stdout. The JSON must be formatted like pandoc’s own JSON input and output. The name of the output format will be passed to the filter as the first argument. Hence,

pandoc --filter ./caps.py -t latex
is equivalent to

pandoc -t json | ./caps.py latex | pandoc -f json -t latex
The latter form may be useful for debugging filters.

Filters may be written in any language. Text.Pandoc.JSON exports toJSONFilter to facilitate writing filters in Haskell. Those who would prefer to write filters in python can use the module pandocfilters, installable from PyPI. There are also pandoc filter libraries in PHP, perl, and JavaScript/node.js.

In order of preference, pandoc will look for filters in

a specified full or relative path (executable or non-executable)

$DATADIR/filters (executable or non-executable) where $DATADIR is the user data directory (see --data-dir, above).

$PATH (executable only)

Filters and lua-filters are applied in the order specified on the command line.
```

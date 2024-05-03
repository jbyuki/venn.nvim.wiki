In venn.nvim, it is also possible to draw pure ASCII diagram that look like this:

```
                                  
 +---------+          +---------+ 
 | PROCESS | <----->  | PROCESS | 
 |    A    |          |    B    | 
 +---------+          +---------+ 
                                  
```

venn.nvim offers the possibility to change the default charset using `set_line` and `set_arrow`. Put this in your configuration file to get started:

```lua
require"venn".set_line({ "s", "s" , " ", " " }, '|')
require"venn".set_line({ " ", "s" , " ", "s" }, '+')
require"venn".set_line({ "s", " " , " ", "s" }, '+')
require"venn".set_line({ " ", "s" , "s", " " }, '+')
require"venn".set_line({ "s", " " , "s", " " }, '+')
require"venn".set_line({ " ", "s" , "s", "s" }, '+')
require"venn".set_line({ "s", " " , "s", "s" }, '+')
require"venn".set_line({ "s", "s" , " ", "s" }, '+')
require"venn".set_line({ "s", "s" , "s", " " }, '+')
require"venn".set_line({ " ", " " , "s", "s" }, '-')
require"venn".set_arrow("up", '^')
require"venn".set_arrow("down", 'v')
require"venn".set_arrow("left", '<')
require"venn".set_arrow("right", '>')
```
                                  
* `require"venn".set_line(dir, char)`
  * `dir` is an array of elements that can be `s` (single), `d` (double), `b` (bold) and ` ` (none). The order is up, down ,left, right respectively indicating the four cardinal direction and the line style. See [here](https://github.com/jbyuki/venn.nvim/blob/b09c2f36ddf70b498281845109bedcf08a7e0de0/src/unicode/parse.lua.t#L22-L127) for the default charset.
  * `char` is the character to set.

* `require"venn".set_arrow(dir, char)` sets the arrow character for the four directions (`up`, `down`, `left`, `right`).
# Search and replace 
---
参考链接：[fandom网站](https://vim.fandom.com/wiki/Search_and_replace)
```
:s/foo/bar/g	Change each 'foo' to 'bar' in the current line.
:%s/foo/bar/g	Change each 'foo' to 'bar' in all the lines.
:5,12s/foo/bar/g	Change each 'foo' to 'bar' for all lines from line 5 to line 12 (inclusive).
:'a,'bs/foo/bar/g	Change each 'foo' to 'bar' for all lines from mark a to mark b inclusive (see Note below).
:'<,'>s/foo/bar/g	When compiled with +visual, change each 'foo' to 'bar' for all lines within a visual selection. Vim automatically appends the visual selection range ('<,'>) for any ex command when you select an area and enter :. Also, see Note below.
:.,$s/foo/bar/g	Change each 'foo' to 'bar' for all lines from the current line (.) to the last line ($) inclusive.
:.,+2s/foo/bar/g	Change each 'foo' to 'bar' for the current line (.) and the two next lines (+2).
:g/^baz/s/foo/bar/g	Change each 'foo' to 'bar' in each line starting with 'baz'.
```

# Copy and paste
---

1. `v, V, Ctrl-v` to select characters, whole lines or rectangular blocks
2. Move the cursor to the end of what you want to cut
3. `d` or `y`
4. Move to where you want to paste
5. `P` or `p`.

In normal mode, copy(yank) with `y{motion}`, where `{motion}` is a Vim motion. For example, `'yw'` copies to
the beginning of the next word. Other helpful yanking commands include:
```
- yy / Y, current line( include the newline char)
- y$, to the end( not include the newline char)
- yiw, current word( excluding surrounding whitespace)
- yaw, current word( including leading or trailing whitespace)
- ytx - current cursor position up to and before the char (till x)
- yfx - crrent cursor up to and include the char (find x)
Cutting can be done using d{motion}, e.g. dd
```

# Delete
---
Delete a range of lines
```
:.,$d - From the current line to the end of the file.
:.,1d - From the current line to the beginning of the file.
10,$d - From the 10th line to the end of the file
%d - Delete all lines
```
注：
```
. (dot) - The current line.
$ - The last line.
% - All lines.
```

Deleting Lines Containing a Pattern
`:g/<pattern>/d`
The global command (g) tells the delete command (d) to delete all lines containing the <pattern>.

To match the lines not matching the pattern, add an exclamation mark (!) before the pattern:
`:g!/<pattern>/d`

`:g/foo/d `- Delete all lines containing the string “foo”. It also removes line where “foo” is embedded in larger words, such as “football”.

`:g!/foo/d `- Delete all lines not containing the string “foo”.

`:g/^#/d `- Remove all comments from a Bash script. The pattern `^#` means each line beginning with #.

`:g/^$/d `- Remove all blank lines. The pattern `^$` matches all empty lines.

`:g/^\s*$/d `- Remove all blank lines. Unlike the previous command, this also removes the blank lines that have zero or more whitespace characters (`\s*`)

# Vim Cursor move
---
```
e, w, 3w, W
b, 3b,
$, 0, ^
) - Jump forward one sentence
( - Jump backward one sentence
} - Jump forward one paragraph
{ - Jump backward one paragraph
j - Jump forward one line
10j
k - Jump backward one line
10k
H, M, L - Jump to the Top / Middle / Bottom of the screen
mx - Set mark x at the current cursor position.
'x - Jump to the beginning of the line of mark x
`x - Jump to the cursor position of mark x.
" - Return to the line where the cursor was before the latest jump.(Two single quotes)
'. - Jump to the last-changed line.
% - Jump to the corresponding item, e.g. from on open brace to its matching closing brace.
```
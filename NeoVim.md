# nvim

## Config

[nvim config](https://github.com/andrewmustea/dotfiles/tree/master/nvim)

## Cursor Movement

```text
    ^
    k
< h   l >
    j
    v

H       - move to top of screen
M       - move to middle of screen
L       - move to bottom of screen
w       - jump forwards to the start of a word
W       - jump forwards to the start of a punctuated word
e       - jump forwards to the end of a word
E       - jump forwards to the end of punctuated word
b       - jump backwards to the start of a word
B       - jump backwards to the start of a punctuated word
%       - move to a matching '()','{}', or '[]' character
0       - jump to start of line
^       - jump to first non-blank character of the line
$       - jump to the end of the line
g_      - jump to the last non-blank character of the line
gg      - go to the first line of the document
G       - go to the last line of the document
[num]gg - go to line [num]
[num]G  - go to line [num]
gd      - move to local declaration
Gd      - move to global declaration
f[char] - jump to next occurrence of [char]
F[char] - jump to next previous occurrence of [char]
T[char] - jump to before next occurrence of [char]
;       - repeat previous f, t, F, or T movement
,       - repeat previous f, t, F, or T movement
}       - jump to next paragraph or function/block
{       - jump to previous paragraph or function/block
zz      - center cursor on screen
```

- Place numbers before the motion to repeat it that many times

## Screen Movement

```text
<C-e> - move screen down one line (without moving cursor)
<C-y> - move screen up one line (without moving cursor)
<C-b> - move back one full screen
<C-f> - move forward one full screen
<C-d> - move forward 1/2 a screen
<C-u> - move back 1/2 a screen
```

## Normal Mode

### Editing

```text
r     - replace a single character
J     - join line below to the current one with one space in between
gJ    - join line below to the current one without space in between
gwip  - reflow paragraph
g~    - switch case for character under cursor or for current visual selection
gu    - change to lowercase up to motion
gU    - change to uppercase up to motion
cc    - change (replace) entire line
C     - change (replace) to the end of the line
c$    - change (replace) to the end of the line
ciw   - change (replace) entire word
cw    - change (replace) to the end of the word
s     - delete character and substitute text
S     - delete line and substitute text (same as cc)
xp    - transpose two letters (delete and paste)
u     - undo
U     - restore (undo) last changed line
<C-r> - redo
```

### Indentation

```text
>>   - indent (move right) line one shiftwidth
<<   - de-indent (move left) line one shiftwidth
>%   - indent a block with () or {} (cursor on brace)
>ib  - indent inner block with ()
>at  - indent a block with <> tags
3==  - re-indent 3 lines
=%   - re-indent a block with () or {} (cursor on brace)
=iB  - re-indent inner block with {}
gg=G - re-indent entire buffer
]p   - paste and adjust indent to current line
```

## Visual Mode

### Entering Visual Mode

```text
v     - enter visual mode
V     - enter linewise visual mode
<C-v> - enter visual block mode
```

### Visual Mode Selection

```text
a + {motion} - select {count} object(s) including whitespace/tags
i + {motion} - select {count} object(s) excluding whitespace/tags
```

#### Objects

```text
(), b - block with `()` tags
{}, B - block with `{}` tags
<>, t - block with `<>` tags
[]    - block with `[]` tags
'     - `'` quoted string
"     - `"` quoted string
`     = ``` quoted string
s     - sentence
p     - paragraph
```

Examples:

```text
aw - select a word and whitespace
iw - select only an "inner" word
a) - select `()` block including tags
i[ - select `[]` block excluding tags
a' - select a `'` quoted string including quotes
i" - select the text in a `"` quoted string
as - select a sentence
ap - select an "inner" paragraph
```

### Visual Mode Movement

```text
o  - move to other end of marked area
O  - move to other corner of block
```

### Visual Mode Editing

```text
>  - shift text right
<  - shift text left
y  - yank (copy) selection
d  - delete selection
~  - switch case
u  - change selection to lowercase
U  - change selection to uppercase
```

## Insert Mode

### Entering Insert Mode

```text
i - insert before the cursor
I - insert at the first non-space character of the line
a - insert (append) after the cursor
A - insert (append) at the end of the line
o - append (open) and insert into a new line below the current line
O - append (open) and insert into a new line above the current line
```

Examples:

```text
ea - append at the end of the current/next word
bi - insert at the beginning of the previous word
```

### Insert Mode Shortcuts

```text
<C-a>  - move cursor to the beginning of the line
<C-e>  - move cursor to the end of the line
<C-h>  - delete the character before the cursor
<C-w>  - delete word before the cursor
<C-j>  - begin new line
<C-t>  - indent (move right) line one shiftwidth
<C-d>  - de-indent (move left) line one shiftwidth
<C-n>  - insert (auto-complete) next match before the cursor
<C-p>  - insert (auto-complete) previous match before the cursor
<C-r>x - insert the contents of register `x`
```

## Command Mode

### Commands

```text
:[command]
```

```text
:! - Run shell command
```

## Cut, Copy, Paste

### Copying (yanking)

```text
["x] + {count} + y + {motion} - yank characters/lines in {motion} into register {x}
```

```text
yy - yank line
Y  - yank line
```

Examples:

```text
yy   - yank a line
2yy  - yank 2 lines
yw   - yank the characters from the cursor position to the start of the next word
y$   - yank to end of line
"xyy - yank line into register `x`
```

#### Visual Mode Yanking

```text
["x] + zy - yank text block into register {x} without any trailing whitespace
```

#### Command Mode Yanking

```text
:[range]y[ank] [x]  - yank lines in {range} into register {x}
:y[ank] [x] {count} - yank {count} lines starting at the cursor into register {x}
```

### Cutting (deleting)

```text
["x] + {count} + d + {motion} - cut characters/lines in {motion} into register {x}
```

```text
dd   - cut a line
2dd  - cut 2 lines
dw   - cut the characters of the word from the cursor position to the start of the next word
D    - cut to the end of the line
d$   - cut to the end of the line
"xdd - cut line into register `x`
```

### Paste (put)

```text
p      - put clipboard contents after cursor
P      - put clipboard contents before cursor
["x]p  - put the contents of register {x} after cursor
["x]P  - put the contents of register {x} before cursor
["x]gp - same as `p` but leave the cursor at the end of the new text
["x]gP - same as `P` but leave the cursor at the end of the new text
```

## Searching

### Search in File

```text
/     - forwards search
%     - backwards search
n     - move to next
N     - move to previous
<C-o> - go back
<C-i> - go forward
```

### Find and Replace

```text
:s/old/new/[flags] - substitute the first occurence of `old` with `new` in the current line
```

#### Flags

```text
c - confirm before each replacement
g - don't stop after first replacement
```

Examples:

```text
:#,#s/old/new/g - substitute each occurrence of `old` with `new` between line numbers `#,#`
:%s/old/new     - substitute only the first occurrence of 'old` in each line of the entire file
:%s/old/new/gc  - for each occurrence of `old` in the entire file, prompt the user to confirm substituting or not
```

## Registers

Registers are stored in the ShaDa file and are loaded again on the next instance of vim.

### Using Registers

```text
:reg[isters] - show contents of registers
:di[splay]   - show contents of registers
```

```text
"xy - yank into register x
"xp - paste contents of register x
"+y - yank into the system clipboard register
"+p - paste from the system clipboard register
```

### Special Registers

```text
0   - last yank
2-9 - nth last yank
"   - unnamed register, last delete or yank
%   - current file name
#   - alternate file name
*   - clipboard contents (X11 primary)
+   - clipboard contents (X11 clipboard)
/   - last search pattern
:   - last command-line
.   - last inserted text
-   - last small (less than a line) delete
=   - expression register
_   - black hole register
```

## Windows

### Opening and Closing Windows

```text
:sp[lit] <filename> - split the current window horizontally with a new file
:vsp[lit] <filename> - split the current window vertically
```

## Vimdiff

### Enable/Disable Vimdiff

```text
difft[his] - turn on diff mode for the current file
diffo[ff]  - turn off diff mode for the current file
```

```text
diffs[plit] <filename>  - open a file in new window and diff against the current file
diffp[atch] <patchfile> - patch a copy of the current buffer with the patchfile and diff it against the original buffer
```

### Movement

```text
]c - advance to the next block with differences
[c - reverse search for the previous block with differences
```

### Move Changes

```text
do or diffget - (diff obtain) bring changes from the other file to the current file
dp or diffput - send changes from the current file to the other file
```

### Folds

```text
zo - unfold/unhide text
zc - refold/rehide text
zr - unfold both files completely
zm - fold both files completely
```

## [`nvim-surround`](https://github.com/kylechui/nvim-surround)

### Surround Targets

Eight punctuation marks, (, ), {, }, [, ], <, and >, represent themselves and their counterparts.

If the opening mark is used, contained whitespace is also trimmed.

```text
opening marks (,{,[,< - surround
closing marks ),},],> - surround but whitespace is also trimmed
```

#### Target Aliases

The targets b, B, r, and a are aliases for ), }, ], and > (the first two mirror Vim; the second two are completely arbitrary and subject to change).

```text
b -> )
B -> }
r -> ]
a -> >
```

### Add Surrounding Characters

```text
ys + {motion} + {char}
```

### Delete Surrounding Characters

```text
ds + {char}
```

### Change Surrounding Characters

```text
cs + {target} + {replacement}
```

### Visual Selection

```text
S + <mark> - surround selection with given mark
```

### External Pairs

If the cursor is not located inside a surrounding pair, it can jump to the
"nearest" pair in this priority order:

1. pairs that surround the cursor
2. pairs that occur after the cursor
3. pairs that occur before the cursor

**1. How to do recording in the vim editor?**

q ->q is register letter that starts recording a macro into that register.
 
Press q
then give your own name in my case pressing m
then do some action like whatever you want to do recording.
finally Press q.

and wherever that recording action is required you can use it.
  
**2. How to use Vim editor as a terminal?**

- first, open the file in which file you want to edit something.
- then type esc then type **:term** then the editor goes to terminal mode after typing whatever you want to do in the terminal.
- You want to exit from the editor type `ctrl+d` so it'll exit.

**3. How can we copy using line number in the vim/gvim editor?**

- Go to the first command line and type`:30, 50 y` for the line from where you to copy and type that line number and type y for copying.
- where you to paste use `p` to paste.

**4. How can we change the big letter to words to small letter in the vim/gvim editor**
- Example `PACKET to packet`
- first, go to virtual mode and select words then press `U`.
- for small letter to big letter converts press `u`
  

**Global**

**:h[elp]** keyword - open help for keyword  
**:sav[eas]** file - save file as  
**:clo[se]** - close current pane  
**:ter[minal]** - open a terminal window  
**K** - open the man page for word under the cursor  


**Cursor movement**

**h** - move cursor left  
**j** - move cursor down  
**k** - move cursor up  
**l** - move cursor right  
gj - move cursor down (multi-line text)
gk - move cursor up (multi-line text)
H - move to top of screen
M - move to middle of screen
L - move to bottom of screen
w - jump forwards to the start of a word
W - jump forwards to the start of a word (words can contain punctuation)
e - jump forwards to the end of a word
E - jump forwards to the end of a word (words can contain punctuation)
b - jump backwards to the start of a word
B - jump backwards to the start of a word (words can contain punctuation)
ge - jump backwards to the end of a word
gE - jump backwards to the end of a word (words can contain punctuation)
% - move cursor to matching character (default supported pairs: '()', '{}', '[]' - use :h matchpairs in vim for more info)
0 - jump to the start of the line
^ - jump to the first non-blank character of the line
$ - jump to the end of the line
g_ - jump to the last non-blank character of the line
gg - go to the first line of the document
G - go to the last line of the document
5gg or 5G - go to line 5
gd - move to local declaration
gD - move to global declaration
fx - jump to next occurrence of character x
tx - jump to before next occurrence of character x
Fx - jump to the previous occurrence of character x
Tx - jump to after previous occurrence of character x
; - repeat previous f, t, F or T movement
, - repeat previous f, t, F or T movement, backwards
} - jump to next paragraph (or function/block, when editing code)
{ - jump to previous paragraph (or function/block, when editing code)
zz - center cursor on screen
zt - position cursor on top of the screen
zb - position cursor on bottom of the screen
Ctrl + e - move screen down one line (without moving cursor)
Ctrl + y - move screen up one line (without moving cursor)
Ctrl + b - move screen up one page (cursor to last line)
Ctrl + f - move screen down one page (cursor to first line)
Ctrl + d - move cursor and screen down 1/2 page
Ctrl + u - move cursor and screen up 1/2 page


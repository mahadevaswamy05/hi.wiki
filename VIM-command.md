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
  
**5.How do we have to do a recording in the vim?**

first thing open the file and press esc then press q+h (h means user-defined letter of macro) then whatever you want to do it then finally press the q to come out from the recording macro.

Now use the case of that macro, just type wherever you want to use that macro there you type just @h ( h which is the macro holder) 

**6.how to see the multiple copy content in vim**
* using the register we can see the recent copy contents and old copied things. 
 * So first open the register using the `:reg` in the command line
 * then see which one you want to paste in the current file So use that number doubt quotes then p example "2p

**7. How to go from one window to another window after splitting the windows basically switch between windows two are more windows.**
* we can use the `CTRL-W` For all the directions If you want to go right side split file just press the `CTRL-W RIGHT` same thing for the left side   `CTRL-W LEFT` and downside `CTRL-W DOWN` and finally `CTRL-W UP`.

**8. What command do I use to count the files within a directory?**   
`ls | wc -l`    
For Counting the SV file just you can use the -> `ls *.sv | wc -l`  
`ls -l | wc -l`  

**9. How to find the files inside the Linux terminal**  
First, you should go inside your directory then you want to search for a particular file use the below format to search the files.  
`find . -name fileName`    
example -> `find . -name Axi4LiteTestPkg.sv`  

**10. How to create the new file after opening any other files in Vim editor**   
After you, any files then type the command line `w: fileName` in other words `sp w: fileName`   
`w: fileName` save the file under a new name and continue editing the original.    

**11. How to check the Questa sim tool or vcs tool version in the Linux terminals by using the command**  
Just type `vsim -version`, and it will give the Which version of the Questa sim is installed on the terminals  
For similarly VCS just type `which vcs` it will give the Synopsys tool version.   

**12. What is a terminal command for listing the only directory**  
 There are many ways of listing directories only, some of them noted in the below  
* `ls -d */  ` using the ls with -l to print the directories.  
* `ls -l | grep "^d"` using the ls with -l and grep method will list the directories.   



 
  
     
    


---
**Global**

**:h[elp]** keyword - open help for keyword  
**:sav[eas]** file - save file as  
**:clo[se]** - close current pane  
**:ter[minal]** - open a terminal window  
**K** - open the man page for word under the cursor  


# VIM KEYBOARD SHORTCUTS

### MOVEMENT
```
h        -   Move left
j        -   Move down
k        -   Move up
l        -   Move right
$        -   Move to end of line
0        -   Move to beginning of line (including whitespace)
^        -   Move to first character on line
gg       -   Move to first line of file
G        -   Move to last line of file

w        -   Move forward to next word, with cursor on first character (use W to jump by whitespace only)
b        -   Move backward to next word, with cursor on first character (use B to jump by whitespace only)
e        -   Move forward to next word, with cursor on last character (use E to jump by whitespace only)
ge       -   Move backwards to next word, with cursor on last character (use gE to jump by whitespace only)
(        -   Move to beginning of previous sentence. Use ) to go to next sentence
{        -   Move to beginning of previous paragraph. Use } to go to next paragraph
+        -   Move forward to the first character on the next line
-        -   Move backwards to the first character on the previous line

CTRL+u   -   Move up by half a page
CTRL+d   -   Move down by half a page
CTRL+b   -   Move up by a page
CTRL+f   -   Move down by a page

H        -   Move cursor to header (top) line of current visible window
M        -   Move cursor to middle line of current visible window
L        -   Move cursor to last line of current visible window

fc       -   Move cursor to next occurrence of character c on the current line. Use Fc to move backwards
tc       -   Move cursor till next character c on the current line. Use Tc to move backwards
%        -   Move cursor to next brace, bracket or comment paired to the current cursor location

*        -   Search forward for word under cursor
#        -   Search backwards for word under cursor
/word    -   Search forward for word. Accepts regular expressions to search
?word    -   Search backwards for word. Accepts regular expressions to search
n        -   Repeat the last / or ? command
N        -   Repeat the last / or ? command in the opposite direction
```

### NORMAL MODE -> INSERT MODE
```
i        -   Enter insert mode to the left of the cursor
a        -   Enter insert mode to the right of the cursor
I        -   Enter insert mode at first character of current line
A        -   Enter insert mode at last character of current line

o        -   Insert line below current line and enter insert mode
O        -   Insert line above current line and enter insert mode

cm       -   Delete (change) the character or word (w) in motion m, then enter insert mode
cc       -   Delete current line and enter insert mode (unlike dd which leaves you in normal mode)
C        -   Delete (change) from cursor to end of line, and enter insert mode
```

### DELETION
```
x        -   Delete character forward (under cursor). use x do delete backwards (before cursor)
r        -   Replace single character under cursor, and remain in normal mode
s        -   Delete character under cursor, then switch to insert mode

dm       -   Delete in direction of movement m. For m, you can also use w, b, or any other variation
dd       -   Delete entire current line
D        -   Delete until end of line
```

### YANK & PUT
```
y        -   Yank (copy) highlighted text
yy       -   Yank current linepPut (paste) yanked text below current line
yw       -   Yank a word from the cursor
ynw      -   Yank n words from the cursor
y$       -   Yank till the end of the line
P        -   Put yanked text above current line
J        -   Join current line with the next line. Use gJ to exclude join-position space
xp       -   Transpose two letters (delete and paste, technically)
```

### VISUAL MODE
```
v        -   Enter visual mode and highlight characters
V        -   Enter visual mode and highlight lines
CTRL+v   -   Enter visual block mode and highlight exactly where the cursor moves
o        -   Switch cursor from first & last character of highlighted block while in visual mode
~        -   Swap case under selection
<<       -   Shift lines to left
>>       -   Shift lines to right

vat      -   Highlight all text up to and including the parent element
vit      -   Highlight all text up to the parent element, excluding the element
vac      -   Highlight all text including the pair marked with c (like va<, va' or va")
vic      -   Highlight all text inside the pair marked with c
```

### MARKING
```
ma        -   Set a marker a at cursor position to come back to later. a can be any character you choose
mb        -   Set a marker b at current position
`a        -   Move cursor to exact position of the marker you set with ma
'a        -   Move cursor to the first character of the line marked with ma

d'a       -   Delete from current line to line of mark a
d`a       -   Delete from current cursor position to position of mark a
c'a       -   Change text from current line to line of mark a
y`a       -   Yank text to unnamed buffer from cursor to position of mark a

:marks 	  -   List all the current marks
:marks ab -   List marks a, b

'a,'bs/test/foo/g - Search and replace test with foo between markers a and b

```

### VIM FOLDING
```
zf#j      -   creates a fold from the cursor down # lines.
zf/string -   creates a fold from the cursor to string .
v{move}zf -   creates a visual select fold
zf'a      -   creates a fold from cursor to mark a

zo        -   opens a fold at the cursor.
zO        -   opens all folds at the cursor.
za        -   Toggles a fold at the cursor.
zc        -   closes a fold at the cursor.
zM        -   closes all open folds.
zd        -   deletes the fold at the cursor.
zE        -   deletes all folds.

zj        -   moves the cursor to the next fold.
zk        -   moves the cursor to the previous fold.
zm        -   increases the foldlevel by one.
zr        -   decreases the foldlevel by one.
zR        -   decreases the foldlevel to zero -- all folds will be open.
[z        -   move to start of open fold.
]z        -   move to end of open fold.

:set foldmethod=manual         -  default method v{select block}zf to fold
:set foldmethod=marker         -  use marker fold method {{{
:set foldemethod=marker/*,*/   -  user custom marker fold method
:set foldmethod=indent         -  automatically fold programms per its indentation
```

### MISCELLANEOUS
```
u        -   Undo
U        -   Undo all changes on current line
CTRL+R   -   Redo
.        -   Redo

g~       -   switch case under cursor
g~$      -   Toggle case of all characters to end of line.
g~~      -   Toggle case of the current line (same as V~).
gUU      -   switch the current line to upper case
guu      -   switch the current line to lower case

CTRL+A   -   Increment the number at cursor
CTRL+X   -   Decrement the number at cursor

.        -   Repeat last change or delete
;        -   Repeat last f, t, F, or T command
,        -   Repeat last f, t, F, or T command in opposite direction

vim +10 <file_name>            - opens the file at line 10
vim +/bash cronjob-lab.yml     - opens the file cronjob-lab.yml on the first occurence of bash

vim scp://balasundaramm@mgmt-bst:22/~/automation/test-file.txt - Edit a remote file via scp
```

### HISTORY/COMMAND BUFFER
```
q:              -   list history in command buffer
q/              -   search history in command buffer
CTRL+c CTRL+c   -   close the command buffer

:set list       -   show hidden characters

gg=G            -   Format HTML. Make sure FileType is set to html with :setf html
CTRL+n          -   Press after typing part of a word. It scrolls down the list of all previously used words
CTRL+p          -   Press after typing part of a word. It scrolls up the list of all previously used words
```

### BUFFERS
```
:ls (or :buffers)   -   list / show available buffers
:e filename         -   Edit a file in a new buffer
:bnext (or :bn)     -   go to next buffer
:bprev (of :bp)     -   go to previous buffer
:bdelete (or :bd)   -   unload a buffer (close a file)
:bwipeout (or :bw)  -   unload a buffer and deletes it
:b [N]              -   The number of the buffer you are interested to open
:ball               -   opens up all available buffers in horizontal split window
:vertical ball      -   opens up all available buffero in vertical split window
:q                  -   close the buffer window
:help buffers       -   help for buffers
:r <file_path>      -   reads a file from the path to the buffer
:r !<command>       -   reads the output of the command into buffer
:.! cat <file_path> -   reads the output of the command (eg: cat) into buffer or !! in ex-mode
```

### TAB VIEWS
```
:tabe filename      -   opens the file in newtab
:tabe new           -   open an empty tab
:tabs               -   list opened tabs
:tabc               -   close the active tab
:tabn and tabp      -   Go to next tab or previous tab
:tabfirst           -   Go to the first available tab
:tablast            -   Go to the last available tab
:help tabpage       -   help for tabs

vim -p *.txt        -   open all txt files in tabs
```

### TAB NAVIGATION
```
gt                  -   go to next tab
gT                  -   go to previous tab
{i}gt               -   go to tab in position i
```

### TAB SHORTCUTS
```
CTRL+W T            -   Break out current window into a new tabview
CTRL+W o            -   Close every window in the current tabview but the current one
CTRL+W n            -   create a new window in the current tabview
CTRL+W c            -   Close current window in the current tabview
```

### WINDOW MANAGEMENT
```
#split screen horizontal
:split filename
vim -o file1 file2

#split screen vertical
:vs filename
or
:vsplit filename
vim -O file1 file2

#close current window
:hide

#Horizontal resize in active window
:resize 20

#vertical resize
:vertical resize 20

#diff
:windo diffthis -  diff between 2 vsplit windows
:diffs, diffsplit {filename} - diffs the current window with the file given
:diffoff  - turns off diff selection



Good Tutorial:
http://danielmiessler.com/study/vim/

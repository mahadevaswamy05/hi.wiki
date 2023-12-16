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


## Compile
moe is use curses. You need to link curses.  
You can compile by executing compile.sh　　

## Overview
moe adopts mode like vim and keybinding like vim.  
You can easily adapt if you have used vim or vi.

## Exiting

check command bar  

:w - write file  
:q - quit  
:wq - write file and quit  
:q! - force quit  

## Normal mode

h - ←  
j - ↓  
k - ↑  
l - →  
gg - move first line  
G - move last line  
0 - (zero) first of the line  
$ - end of the line

i - start insert mode  
o - insert new line and start insert mode  
a - append after the cursor and start insert mode  
r - replace character at cursor  
A - same $a  
I - same 0a  


dd - delete a line  
x - delete current character  

yy - yank a line  
p - past the clipboard  

## Insert mode  

Esc - start normal mode

## Other

:! shell command - shell command execution  
:e filename - open file

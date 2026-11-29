### Simple
Redirect + overwrite:
`command > out.txt` 

Redirect + append:
`command >> out.txt`

Redirect stderr:
`command 2> err.txt `

Redirect stdout + stderr:
`command &> all.txt`

### Less simple
## Complex Redirects
Redirect stderr and pipe stdout:  
`ls -la 2> errors.txt | less`  

Redirect stdout and stderr separately:  
`command > out.txt 2> err.txt`  

Redirect stdout and stderr together:  
`command > out.txt 2>&1`  

Use with pipes for advanced behavior:  
`command1 2> err.txt | command2 > out.txt`  
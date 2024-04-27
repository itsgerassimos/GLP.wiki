# Hello World
`(print Hello World);`

# If Blocks
`(ifelse (more 5 3) (print 5) (print 3));`

# While Loops
`(create a (1)); (while (less (a) 10) (actions (set a (add (a) 1)) (print (a) ) )));`

# For Loops
`(for (i) (0) (less (i) 10) (actions (set i (add (i) 1)) (print (i)) ))`

# Function that prints in reverse
## It takes in args a b c, does 3 consecutive actions and returns nothing ()
`(makeFunction reversePrint (actions (print (c)) (print (b)) (print (a))) () a b c);`

`(reversePrint Hello GPL World);`
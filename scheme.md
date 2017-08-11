# how to

### comment code
    ; single line comments start with a semi-colon
    ; 
    ; like this
    
    #|
    If you want to comment out many lines,
    maybe you want to try pound-pipe at the start
    and pipe-pound at the end. Like this.
    |#


# troubleshooting

***

### scheme prints the function name instead of running the function
#### symptom
If you're trying to draw a triangle and you write

    triangle 200 "solid" "turquoise"

then instead of drawing your triangle, scheme simply prints

    #<function:triangle>

#### solution
Wrap your function call (name and arguments) in parentheses, like this:

    (triangle 200 "solid" "turquoise")

***
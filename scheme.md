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
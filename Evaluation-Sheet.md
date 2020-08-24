# Evaluation sheet

## Preliminary checks

- There is something in the git repository
- The "author" file is present and valid, external libraries are justified
- The Makefile, if required, is present and has the required rules

If one of these requirements is not respected, evaluation stops here.

`Yes` `No`

## Mandatory part

### Error handling

Run the program without parameters, with too many parameters, with invalid sequences. In short, ff program quits unexpectedly at any time of evaluation, the session must be stopped immediately and an appropriate flag must be selected.

`Yes` `No`

### Simple mix

Run the program with a mix of up to 4-5 moves. Is the answer correct? Does the solution appear in less than 3 seconds? If one of the answers is negative, evaluation stops here.

`Yes` `No`

### A little more complex mix

Try the program with mixes of 5-20 moves. Is the result correct? Does the solution appear in less than 3 seconds? If one of the answers is negative, evaluation stops here.

`Yes` `No`

### Random position

Run the program with random mixes of size 20+ moves. Is the result correct? Does the solution appear in less than 3 seconds? If one of the answers is negative, evaluation stops here.

`Yes` `No`

### Performance

For mixes larger than 20 movements, is the solution less than 150 moves long? Is the result correct? Does the solution appear in less than 3 seconds? If answers are `no` then grade this question with `0`.

`Rate it from 0 (failed) through 5 (excellent)`

### Distance 20

`U R2 F B R B2 R U2 L B2 R U' D' R2 F R' L B2 U2 F2` 
This position is called `superflip`, one of the positions that always require more than 20 movements to be solved. Is it solved with a number of moves comparable to the results of previous questions? Try to run other mixes of this type ([mixes](http://www.cube20.org/distance20s/))

`Yes` `No`

## Bonus
### Program bonus

The bonus scale is at free judgement of evaluator. One really cool bonus could be worth two simple ones.

Here are examples of really cool bonuses, if they are correctly implemented:
 - A real 3D interface, which shows the solution step by step.
 - The program solves on average in under 30 movements and in a couple of seconds.
 - A couple of different algorithms.
 - The program accepts different sizes of cube or odd shapes (Megminx, Square-1, etc.).

Less cool, but still worth graded bonuses:
 - A generator of mixes
 - Human readable steps of solution

`Rate it from 0 (failed) through 5 (excellent)`

### Extra bonus

Find a Rubik's cube and show your agility. The more impressive, the better. Under 30-40 seconds, thats VERY impressive. 

`Rate it from 0 (failed) through 5 (excellent)`

## Flags
`Ok` `Empty Work` `Incomplete Work` `No Author File` `Invalid Compilation` `Norme` `Cheat` `Crash`

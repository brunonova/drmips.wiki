This page contains some example assembly programs that can be run by the simulator.

## Fibonacci

This program determines the nth number in the Fibonacci sequence.
The variable `num` should contain the index of the desired number.
The value of that index will be saved in the `res` variable.

```
.data
num: .word 5 # desired index of the Fibonacci sequence
res: .word 0 # the result

.text
# initialize
lw $a0, num # desired index
li $t0, 1   # current index (counter)
li $t1, 1   # n-1
li $t2, 1   # n

loop: # find the desired index
ble  $a0, $t0, end # found?
addi $t0, $t0, 1   # increment counter
move $t3, $t2      # save $t3 temporarily
add  $t2, $t2, $t1 # next n
move $t1, $t3      # next n-1
b    loop

end:
sw $t2, res # store result
```

## Factorial

This program calculates the factorial of a given number.
You need to use a CPU that supports multiplications (like
*unicycle-extended.cpu* and *pipeline-extended.cpu*).
The variable `num` should contain number to calculate the factorial of.
The result will be saved in the `res` variable.

```
.data
num: .word 5 # number to calculate the factorial of
res: .word 0 # the result

.text
# initialize
lw   $t0, num        # counter (backwards)
move $t1, $t0        # accumulator
li   $t2, 1          # number one
beq  $t0, $zero, one # special case (0!)

loop: # determine the result
ble  $t0, $t2, end # over?
subi $t0, $t0, 1   # decrement counter
mul  $t1, $t1, $t0 # multiply accumulator and counter
b    loop

one:
li $t1, 1 # special case: 0! = 1

end:
sw $t1, res # store result
```
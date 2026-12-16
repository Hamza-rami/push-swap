# Stack Sorting and Operation Checker

Two-stack sorting and operation checking in C.

## Architecture and features

The parser validates integer input and rejects duplicates. The sorter combines strategies for short stacks with longest-increasing-subsequence planning and combined rotations. The checker replays operations against the starting stack.

## Build and use

Use a C compiler and Make.

```bash
make
./push_swap 3 2 1
make bonus
./push_swap 3 2 1 | ./checker 3 2 1
```

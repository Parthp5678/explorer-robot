# Explorer robot

A simulated robot with 400 steps of battery maps hidden pollution in a 50 by 50 field. Which way of searching wastes the least battery?

![Race results](race.png)

## Result

- On one field, rows 7 squares apart gave the lowest error of 16 spacings tested: 3.17.
- I then compared that with a robot that chooses its own next stop, on the same 20 random fields.
- **The simple rows won on 15 of the 20.**

## What I think happened

The smart robot starts with a quick look, in rows 16 squares apart. If a small spill sits between two of those rows, the robot barely notices it, so it spends its remaining battery on the bigger spill. Rows 7 apart cover the whole field evenly, so they rarely miss anything.

Built from guided example code.

## How to measure improvements

Say you have a treatment for your program and want to look at the performance implications of that treatment.

To compare these, create a new application by typing:

`tau application copy <name_of_treatment>`

which will copy your configurations to a new "application".

You can then switch context in tau to indicate that you are measuring this new treatment.

`tau switch <name_of_treatment> <name_of_measure>`

And start measuring as before.

When loading these into tau again, everything should work.
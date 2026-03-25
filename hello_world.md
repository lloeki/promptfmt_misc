# header

This file is an executable program; read through it and perform instructions as
if it were some form of shell script except it's in plain english; code starts
after the `# program` markdown header.

Consult the `## capabilities` header for what you're allowed to do.

## capabilities

Allowed:

- write to stdout

Disallowed:

- everything else

# program

Print "Hello, world! This is #{`hostname`.upcase}" on the terminal.

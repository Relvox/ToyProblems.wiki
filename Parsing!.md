### The problem of Parsing

We often need to parse text files of data, be it markdown, csv, yaml, etc.
Just as often we ask ourselves "how do we parse this?"

We acknowledge the following incomplete list of ideas:
* Writing code with if-elseif
* Using a state machine declarative format: define the state machine for parsing, then interpret it over the document to parse.
* PARSEC - using the well known combinator library (i.e. any of its many implementation variations)

### Status of problem

UNSOLVED
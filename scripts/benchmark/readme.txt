The output of perr.py may contain a line similar to:

n-out ( 3 ) 0.00%

This means that 3 of the moves played by the net are not
in the candidates from the benchmark database.

To roll out these moves and add them to the database:
- run perr.py with the --log option to create a list of these moves
- roll them out with: sagnubg perr.log > candidates.bm
- add the result to the current database: combineBM.py current.bm candidates.bm > new.bm
- use the result as the new database: mv new.bm current.bm

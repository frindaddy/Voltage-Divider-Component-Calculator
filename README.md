# Voltage Divider Component Calculator

Calculator for determining the best resistor combination to get a given voltage divider ratio using standard component values.

E192 decade table is used for 0.1%, 0.25%, and 0.5% tolerance resistors.
E96 decade table is used for 1% tolerance resistors.
E24 decade table is used for 2% and 5% tolerance resistors.
E12 decade table is used for 10% tolerance resistors.

## Usage

Call `calculateVD.py` via the command line.

`calculateVD.py [-h] [-r {0.1,0.25,0.5,1,2,5,10}] [-n NUM_RESULTS] ratio`

### Positional arguments

`ratio` Target divider ratio (e.g., 1/100, 0.125, etc.)

### Options

`-h, --help` show this help message and exit

`-r, --resistor-tolerance` {0.1,0.25,0.5,1,2,5,10} Resistor tolerance in percent (default: 1%)

`-n, --num-results` Number of top results to display (default: 5)\

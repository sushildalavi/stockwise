# stockwise

A console program that reads one month of daily stock prices, lets you record buy and sell transactions against a
budget, reports what those transactions were worth, and draws the price series with BGI graphics. It is a single
C-style source file, `stockMarket.cpp`.

It does not predict prices or recommend trades. The "predicted profit" it prints is a hindsight calculation over prices
it already knows.

## How it works

1. Asks for a month and year and derives the number of days, including leap years.
2. Reads that many comma-separated integer prices from a text file, one per day, and prints them with their dates.
3. Asks for a budget, an initial number of shares and the day they were bought.
4. Loops over a menu: purchase, sell or exit. Purchases are checked against the remaining budget and sales against the
   shares held.
5. Prints the net cash result of the transactions and the value of the remaining shares at the last day's price.
6. Finds the turning points of the price series (local minima and maxima, skipping runs of equal prices). It then adds
   up the gain from buying as many whole shares as the budget allows at each trough and selling at the following peak,
   reinvesting the gains. This is the "predicted profit".
7. Draws axes, the price line and a circle on each day that has a recorded transaction.

## Building and running

The program targets Windows: it needs `conio.h`, `itoa` and a `graphics.h` implementation such as WinBGIm. It uses
variable-length arrays, so use GCC or Clang rather than MSVC. The original compiler setup is not recorded, and a Windows
build was not verified for this README. With WinBGIm installed in MinGW, the usual command is:

```bash
g++ stockMarket.cpp -o stockWise -lbgi -lgdi32 -lcomdlg32 -luuid -loleaut32 -lole32
```

Before building, change the price file path in the `fopen` call. It is hard-coded to a location on the original
author's machine. The file contents look like this, with one value for every day of the chosen month:

```
100,90,95,110,105,120
```

## Limitations

These are present in the current source:

- The arrays are indexed from 1 but sized for indices `0` to `days - 1`, so reading the last price writes past the end
  of the array. AddressSanitizer reports this when the file has a value for every day. Other loops can also read outside the arrays.
- A missing price file crashes the program, and no input is validated (month, day numbers, quantities, file length).
- Non-numeric input or end of input at the menu makes it loop forever, printing "invalid choice".
- After a purchase or sale in the menu, the budget is adjusted using the initial purchase's price and quantity instead
  of the current transaction's.
- If the initial purchase exceeds the budget, a loop counter is used without being initialised.
- Transactions may be entered in any date order, so shares can be sold on a day before they were bought.
- The chart's vertical scale is computed with integer division, and prices must be integers.
- There are no tests.

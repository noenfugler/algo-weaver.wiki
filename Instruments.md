# Instruments
## What Instruments represent
All trades involve a swap of some sort.  You might swap dollars for Apple Shares, or dollars for euros.  
Instrument classes represent these swaps, and may be unique to an exchange as each swap needs to have a symbol,
which may be different from exchange to exchange.

## How to create a new instrument
An instrument file begins with "Instrument_" and should be stored in the instruments directory.  An instrument file contains a class with a parent class of "Instrument".

Any new instrument class should be imported into "Instruments.py".

## The process for creating a new instrument
1. Copy an existing instrument file
2. Rename the file to reflect the symbol of the instrument (e.g. "Instrument_BTCUSD.py")
3. Update the contents of the file by renaming the subclass, self.buying value, self.using value and self.symbol value
4. Import the new class into Instruments.py.
5. Use the instrument in (TODO: Update this)
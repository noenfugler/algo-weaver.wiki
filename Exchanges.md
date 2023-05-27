Exchanges are objects which allow us to access data from, or issue trading instructions to a broker/exchange.

### Files
Exchanges are defined in files in the 'exchanges' directory.  Exchange files should follow the naming convention "Exchange_{Name}.py"
Copy the template exchange, or copy and modify an existing exchange file.

### Object definition
New exchange objects should have the Exchange class as a parent.

Exchange objects typically allow Algo-weaver to interact with external libraries to brokers/exchanges in an agnostic way.  Keys should be stored in a separate Exhange_NAME_Secrets.py file and imported (See Exchange_Binance_Spot.py for an example)

## Existing Exchanges
- Binance Spot (currently tested and working)
- Binance Futures (was working in 2021, however it is no longer known if this is working).
- Independent Reserve (under construction).


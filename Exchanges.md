Exchanges are objects which allow us to access data from, or issue trading instructions to a broker/exchange.

New exchange objects should have the Exchange class as a parent.

Exchange objects typically allow Alto-weaver to interact with external libraries to brokers/exchanges in an agnostic way.  Keys should be stored in a separate Exhange_NAME_Secrets.py file and imported (See Exchange_Binance_Spot.py for an example)

## Existing Exchanges
- Binance Spot (currently tested and working)
- Binance Futures (was working in 2021, however it is no longer known if this is working).
- Independent Reserve (under construction).


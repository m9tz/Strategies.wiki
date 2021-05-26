## indicators

* ma9H hoch
* ma9L tief
* ma26 ohlc4

## buy (long)
or do the otherway round for buy short


`buy if 
   close > (ma26 and ma9H)`

## sell 
`sell if
   close < ma9L`

## tsl 

tsl=ma9H 
when price > ma9H+2*(ma9H-ma9L)

## sl

sl=ma26
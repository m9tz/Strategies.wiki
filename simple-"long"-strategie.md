## indicators

* ma9H hoch
* ma9L tief
* ma26 ohlc4

## buy (long)
or do the otherway round for buy short
`buy if 
   close > (ma26 AND ma9H)`

## sell (long) 
`sell if
   close < ma9L`

## trailing stop loss 
ma9H as a simple line to follow with an extra respect of the aktual volatility by the difference of the upper and lowerprice ma of a short amount of periods

`sell if price > ma9H + (2*(ma9H - ma9L))

## stop loss

`sell if close < ma26`
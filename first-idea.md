# Welcome to the Strategies wiki!

Here is an idea of a strategie a script should handel

## Indicators to use

### Volumen Indicator
Money Flow Index (MFI)

good when sidemoving market

### Trend Follow
Vortex 
https://www.investopedia.com/terms/v/vortex-indicator-vi.asp

continuation of an existing trend and changing trends
start a trade when the hightprice of the first candel is in the bodyrange of one of the next candels (so dont start to early)

### vwap
closing on the otherside of vwap

### Momentum
ATR 
ATR sets the moneyvolume to be investet and the starting stoploss

## strategie

vwap: candel close on the other side (only close must not open)
AND
vortex cross 1 (or 2) candels later
IS
Trendchange

## take position 
mit StopLoss = Low[0] - 2 * ATR(5, Close[1] - 2*ATR(5), und High[0] - 3*ATR(5) 




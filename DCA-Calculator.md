The DCA calculator helps you to find good settings for the Profit Trailer DCA strategy. The key is to find a balance between 4 values:

* Trading pair count (ALL_max_trading_pairs in PAIRS.PROPERTIES)
* The price for the first buy (ALL_max_cost in PAIRS.PROPERTIES)
* DCA levels (max_buy_times in DCA.PROPERTIES)
* Your BTC balance

If you set the wrong values you probably run into problems. For examle, if your ALL_max_cost (the amount Profit Trailer uses for the first buy of a pair) is too high you may spend your complete BTC when entering higher DCA levels in a bearish market. You will end up with some bags with high percentages.

## How does the DCA calculator work?

You experiment with some values by entering them into the fields shown below.

![](http://profit-trailer-magic.com/wiki/DCA1.PNG)

In this example we set a "Max Cost" of 0.0012, 6 pairs and a maximum of 5 DCA levels. The table now shows the point where our balance (0.18139279) will be exhausted (red numbers). As you can see the 0.0012 BTC is the value in the uper left cell for buying 1 charge of a pair with DCA level 0.

![](http://profit-trailer-magic.com/wiki/DCA4.PNG)

Using 5 DCA levels means that our balance will work for 4 pairs if ALL pairs use the maximum DCA of 5. The other box above the table shows that we will exceed our balance by 27.02% which is ok assuming that not all pairs will go down to 5 DCA levels. Having 6 pairs the maximum DCA would be 4. So if you want to be absolutely safe, use these values.

![](http://profit-trailer-magic.com/wiki/DCA3.PNG)




#Implémentation de robot

Dans le livre __Trading Systems and Methods__ 

[![Image](http://www.dpaninfor.fr/Captures/Trading%20Systems%20and%20Methods%205Th.JPG)](http://eu.wiley.com/WileyCDA/WileyTitle/productCd-1118043561.html)

page 326, l'auteur [Perry J. Kaufman](http://www.perrykaufman.com/index.html)  donne une méthode simple de trading expliquée par le dessin ci-dessous

![Image](http://www.dpaninfor.fr/Captures/Breakout%20Bollinger.JPG)


L'implémentation de cette idée se trouve dans le robot Breakout II. 
```
protected override void OnBar()
		{
			double bbTop = bb.Top.LastValue ;
			double bbBottom = bb.Bottom.LastValue ;
			double middle = (bbTop + bbBottom) / 2;
			int index = 1;

			TradeType? tradeType = null;

			// Cloture si les prix repassent le milieu de la bande de bollinger
			if (this.existBuyPositions() && MarketSeries.CandleIsOver(this, index, middle))
				this.closeAllBuyPositions();
			else
				if (this.existSellPositions() && MarketSeries.CandleIsOver(this, index, middle))
					this.closeAllSellPositions();


			if (Symbol.Ask < bbTop && Symbol.Bid > bbBottom) // Nous sommes entre les bandes de Bollinger.
				return;


			//achat en haut des BB, vente en bas
			if (!(this.existBuyPositions()) && MarketSeries.candleIsAbove(this, index, bbTop))
			{
				this.closeAllSellPositions();
				tradeType = TradeType.Buy;
			}
			else
				if (!(this.existSellPositions()) && MarketSeries.candleIsBelow(this, index, bbBottom))
				{
					this.closeAllBuyPositions();
					tradeType = TradeType.Sell;
				}

			if (tradeType.HasValue)
				ExecuteMarketOrder(tradeType.Value, Symbol, Volume, this.botName());

		}
```
Cela peut paraître simpliste comme idée, toutefois, il faut apprendre du début et en algorithmique les idées simples sont parfois les bonnes.

***

Les résultats du robot sont les suivants :

![Image](http://www.dpaninfor.fr/Captures/breakout%20II%20Result.JPG)
We're using Pureplay golf sim to play league golf.  Pureplay has an Accessory API that shares all the game play data over a websocket.

Here's the info on that:
https://github.com/PureplayGolf/Pureplay-Accessory

I gave that to Claude along with our rules for scoring, betting and league points:

We’re switching to Puerplay…

-	To equalize driving distance, we’ll start with boosting driver distance
-	We play from the same tees, 5200 to 6200yds.  I increased the top end because of the boost.  
-	Mark gets a 0.3 driver boost.  I estimate this as (1.3 x gross) = 160 x 1.3 = 208yds
-	Joe gets a 0.2 driver boost.  I estimate this as (1.2 x gross) = 175 x 1.2 = 210yds
-	John gets 0 boost = average drive 210yds

We may need to tweak this, but we’ll start there.

1. Handicaps
•	Round 1: We all start with a handicap of 14.
That should be a gross score of around 86
Mark and I have hit in the mid to high 80’s in early Pureplay testing.
Looks like Pureplay is a little more realistic and harder, especially putting!
•	Round 2: Average of (Starting Handicap + Round 1 Over Par).
•	Round 3: Average of (Starting Handicap + Round 1 + Round 2 Over Par).
•	Round 4 & Beyond: Rolling average of your last 3 rounds over par.

Handicaps are rounded up or down to the nearest whole number.
Handicaps should go up and down relatively quickly.
I tested this out with the data from the last two years and it helps
-	equalize end-of-season totals and 
-	reduce single player long winning or losing stretches.
________________________________________
2. Daily Bets (Payable After Each Round) – Same as in the past…
All scores are net (after handicap strokes).  $1.00-per-player: Front, Back, Total and Skins.
•	Outright Win: Winner gets +$2.00 ($1.00 from each of the other two players).
•	2-Way Tie: The two tied winners split the single loser's dollar (+$0.50 each; lone loser pays -$1.00).
•	3-Way Tie: Bet cancels ($0.00 exchanged).
•	Skins Rule: Low net score outright on a hole wins a skin. Any tie on a hole cancels that hole's skin. Most total skins at the end of 18 wins the Skins pot.
________________________________________
3. Proposed Add-On: Par 3 Closest to the Pin ($0.25/player/hole/round)
I'd like to propose a $0.25 per player Closest-to-the-Pin (CTP) bet on every Par 3: For a total of approx. $1 per round.
•	How it works: Closest ball on the green (must be on the green, no handicap strokes applied) collects $0.25 from each of the other two players (+$0.50 total).
•	No Green / Tie: If nobody hits the green, the CTP for that hole cancels.
•	I think the software now tracks this, we’ll try it out and see…
________________________________________
4. Season-Long Points (End-of-Year Capper)
We will track league points in the background all season, only when all three of us play, payable on season close at March 31:
•	Each Hole (Net): Outright win = 1.0 pt | 2-way tie = 0.5 pt | 3-way tie = 0 pts.
•	Front 9 (Net): Outright win = 1.0 pt | 2-way tie = 0.5 pt | 3-way tie = 0 pts.
•	Back 9 (Net): Outright win = 1.0 pt | 2-way tie = 0.5 pt | 3-way tie = 0 pts.
•	Total 18 (Net): Outright win = 2.0 pts | 2-way tie = 1.0 pt | 3-way tie = 0 pts.
•	Season Payout: At the end of the season, the overall points leader collects $20.00 from each of the other two players (+$40.00 total).

________________________________________

Claude created asked a few questions, we reviewed a couple of mockup scorecards and Claude wrote the code for a HTML scorecard and league summary sheet that shows a live scorecard. It also updates handicaps and keeps a summary.  

Claude created this: sim-league-scorecard.html which you start after you start the round of golf on Pureplay.  One caveat, you need to enable accessories in Pureplay on the settings page and approve it's use one-time.

Finally, it creates a file to host a website on GitHub where the  guys can see the league results.

Awesome and I'm not even a coder :-)


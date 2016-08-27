Regarding tiiebreakers my recommendation is  SOS (Chess players know it as Solkoff), then MOS (similar to Median or Median-Buchholz in Chess)then MDOS (it doesn't have a name in Chess so let's call it Tampere). There are absolutely no plans to introduce any other tiebreaker. Remember that MOS needs to have at least 3 rounds before it can exist, because it discards the min and max values. A good document to read on tiebreakers is available [here](http://hard.ware.fi/~tasalo/bass/go/tie_breaker_evaluation.pdf). SODOS (Chess players know this one as Sonneborn-Berger), exists, but it is needing an update to allow the number of wins to be taken into account before using it.

Given that, we set the default tiebreaker as SOS.- almost everyone knows what SOS is and it is a straightforwardly decent tiebreaker to use in a McMahon tournament. The settings file has space for 3 tiebreakers by default. Don't feel you have to use all 3. You can actually add a fourth if you're just plain nuts.
    
What do we do if somebody took a bye? Well first off, every player taking a bye gets a half point added to their MMS. Then we say that your imaginary opponent is the average of all your other opponents. Once we've constructed the imaginary opponent, then we make the tiebreak calculations.    

How do handicaps enter into the equation? Well, assuming that you allowed them, they are subtracted or added to the MMS of the opponent when considering the values of SOS, MOS, MDOS, or SODOS.    

Remember that Tiebreakers are used to refine the Draw according to the [PairingTheory](https://github.com/Lecale/Ire/wiki/PairingTheory). So unless you are using Simple pairing, then the order that you choose is important because you are defining the draw according to those tiebreakers. 

One other note. It is true that SODOS has a problem with being [variant on origin](http://senseis.xmp.net/?SODOS%2Fdiscussion). Therefore, if the number of wins are not equal, you can have different ordering. We solve this by making the sane break tie by wins first option.

### Definitions
* **MDOS**: A tiebreaker. I might have invented this one. It is the mean value of your SODOS.
* **MOS**: A tiebreaker. This is the _Most_ Of your SOS. The score from the highest and lowest opponent are dropped. In the case of byes, an average from actual opponents will be used. For a very short tournament, such as 3 rounds, this might be unhelpful. In chess it is called Median or Median-Buchholz. Note that in rounds 1 and 2 we set MOS to equal SOS. 
* **SODOS**: A tiebreaker. This is the sum of your defeated opponents' MMS. In the case of byes, an average from actual opponents will be used. In chess it is called Sonneborn-Berger. NOTE in our implementation we break ties first by looking at the number of wins to solve the McMahon origin problem.
* **SOS**: A tiebreaker. This is the sum of your opponents' MMS. In the case of byes, an average from actual opponents will be used. In chess it is called Solkoff.

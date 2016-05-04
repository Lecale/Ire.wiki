Regarding tiebreakers, my recommendation is MOS (similar to Median or Median-Buchholz in Chess) then SOS (Chess players know it as Solkoff), then either SODOS (Chess players know this one as Sonneborn-Berger), or MDOS (it doesn't have a name in Chess so let's call it Tampere). There are absolutely no plans to introduce any other tiebreaker. Remember that MOS needs to have at least 3 rounds before it can exist, because it discards the min and max values.    

Despite that, we set the default tiebreaker as SOS. Almost everyone knows what SOS is and it is a straightforwardly decent tiebreaker to use in a McMahon tournament. The settings file has space for 3 tiebreakers by default. Don't feel you have to use all 3. You can actually add a fourth if you're just plain nuts.
    
What do we do if somebody took a bye? Well first off, every player taking a bye gets a half point added to their MMS. Then we say that your imaginary opponent is the average of all your other opponents. Once we've constructed the imaginary opponent, then we make the tiebreak calculations.    

How do handicaps enter into the equation? Well, assuming that you allowed them, they are subtracted or added to the MMS of the opponent when considering the values of SOS, MOS, MDOS, or SODOS.    

Remember that Tiebreakers are used to refine the Draw according to the [PairingTheory](https://github.com/Lecale/Ire/wiki/PairingTheory). So unless you are using Simple pairing, then the order that you choose is important because you are defining the draw according to those tiebreakers. 

One other note. It is true that SODOS has a problem with being [variant on origin](http://senseis.xmp.net/?SODOS%2Fdiscussion). Therefore, if the number of wins are not equal, you can have different ordering. In the setup Ire uses, if I am not wrong, it is favouring the player with the most wins. You can basically reverse this preference by choosing MDOS.

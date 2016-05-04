## GIGO

I am a strong believer in GIGO, so know that if you input junk into Ire we will proudly output junk.

## Interface

Everything you are going to do in this file is done through the terminal/command prompt or (depending on your machine) a text file or some sort of spreadsheet.

## Basic Flow

* Start the program from the terminal with a command like "Ire.exe" (on mac I used "mono Ire.exe")
* Choose a new directory for your tournament
* Download the latest ratings file from the EGD if needed or [refresh](https://github.com/Lecale/Ire/wiki/Refresh) the players file
* Enter basic tournament information
* Enter players into Players.txt - you can take their details from the modified ratings file - "egf.txt"
* Set Byes as needed in the file Players.txt
* Enter the full tournament information in Settings.txt
* Check the bar details
* The draw for the first round will be produced
* Enter the results
* Update bye or late player information
* The draw for the next round will be produced
* Enter the results
* etc..

## Players File

After we provide the basic tournament details a players.txt file is created. Here you enter the players who have registered for your tournament. If a player has never played in an EGD tournament before, you need to give them a fake EGD pin. To assign a bye to a player, you should enter in the numbers of the round (or rounds) which they will not play in.
The format of each line is then:    
Pin,Name,Rating,Club,Country,Grade,N1*   where N1 is optional and the round number for a bye to be assigned    
The fie can be read in as either/or comma or tab separated.

## Results Files

The results file has the following format. It is possible to manually alter the pairings, but if you want to do this, then you should know that players are identified by their seeding (which is shown in brackets). When reading in data, a result can be 1 , 0.5 or 0 . Later on we will add some additional parameters to indicate Forfeit.

Round 1  
Bd	White	Result	Black	Handicap  
1	Davis.A(1)	?:?	Jones.B(2)	0  
2	Davis.C(3)	?:?	Evans.D(4)	0  


## Handicap

How are handicaps assigned? Let's take the following example of a first round pairing:
 rating bar: 1800  
 grade width: 200  
 handicap policy: 1  
 handicap above bar: no  

Name	rating	MMS  
P.Colmez	1900	100  
F.Donzet	1789 	99  
G.Zemor		1500 	97  
D.Feldmann	1111 	96  

Ranges(MMS): 1899-1701 (99) 1700-1501 (98) 1500-1301 (97) 1300-1101 (96) 

Colmez:Zemor 0 stones (permit handicap above top bar=no, otherwise 100-97-1=1 handicap)  
Donzet:Zemor 1 stone (99-97-1=1 handicap)  
Feldmann:Donzet	2 stones (99-96-1=2 handicap)  

It is vary rare to see a tournament where handicap above the bar exists, but it is not impossible. Therefore, you have the option to allow it in Ire. The default maximum handicap is 9, because this is the cut off in terms of having a game rated.

## Tiebreakers

Regarding tiebreakers, our recommendation is MOS (similar to Median or Median-Buchholz in Chess) then SOS (Chess players know it as Solkoff), then either SODOS (Chess players know this one as Sonneborn-Berger), or MDOS (which I made up). There are absolutely no plans to introduce any other tiebreaker. Remember that MOS needs to have at least 3 rounds before it can exist, because it discards the min and max values.
    
What do we do if somebody took a bye? Well first off, every player taking a bye gets a half point added to their MMS. Then we say that your imaginary opponent is the average of all your other opponents. Once we've constructed the imaginary opponent, then we make the tiebreak calculations.    

How do handicaps enter into the equation? Well, assuming that you allowed them, they are subtracted or added to the MMS of the opponent when considering the values of SOS, MOS, MDOS, or SODOS.    

Remember that Tiebreakers are used to refine the Draw according to the [PairingTheory](https://github.com/Lecale/Ire/wiki/PairingTheory). So unless you are using Simple pairing, then the order that you choose is important because you are defining the draw according to those tiebreakers. The settings file suggests a max of 3 tiebreakers. You could enter , but that would be a bit silly. 

One other note. It is true that SODOS has a problem with being [variant on origin](http://senseis.xmp.net/?SODOS%2Fdiscussion). Therefore, if the number of wins are not equal, you can have different ordering. In the setup Ire uses, if I am not wrong, it is favouring the player with the most wins. You can basically reverse this preference by choosing MDOS.

## The Bar

If you look around then you can find some [recommendations](http://senseis.xmp.net/?McMahonPairing%2FBarTheory) for the size of the top group (the players above the bar). Since the circumstances of the tournament can change the size of the bar, we simply don't make subjective suggestions for you. We assume that you, as a tournament director, are competent enough to set a reasonable value for the bar. In fact, let's be blunter still, if you don't know how to set the bar then you should consider not being the tournament director.    

If you have a situation where 2 or more players have the same rating, and you have to arbitrarily exclude one of them to make an even number, then just alter the rating of one of the players in the initial input file.

## File Structure

Here is the expected directory structure of a tournament with 3 rounds  
* allworld_lp.html
* egf.txt
* egzipdata.zip
* Players.txt
* Round1Results.txt
* Round1Standings.txt
* Round2Results.txt
* Round2Standings.txt
* Round3Results.txt
* Round3Standings.txt
* Round3Standings.html
* Settings.txt
* TournamentName.h9

## Pairing Theory
Sorry but this has its own page in the [wiki](https://github.com/Lecale/Ire/wiki/PairingTheory)

## Irregular Things
There are always going to be problems which we did not foresee. A player who doesn't turn up for a round is a good example. You can handle this through manual edit of the results file. Byes will be overridden or enforced on players according to your input there.

## EGF File
We download the EGF All Players History file, which contains just about every player ever in the last 30 years be they living or dead. Don't download this more than you need to. We unzip and parse the file both to remove some useless information from it, and to exclude some fake players from it. 
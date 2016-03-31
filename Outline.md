## Results Files

The results file has the following format. It is possible to manually alter the pairings, but if you want to do this, then you should know that players are identified by their seeding. When reading in data, a result can be 1 , 0.5 or 0 .
As usual we apply GIGO.

`Round 1`
`#	White	Result	Black	Handicap`
`1	Davis.A(1)	?:?	Jones.B(2)	0`
`2	Davis.C(3)	?:?	Evans.D(4)	0`
`[a] [name]([seed])	[result]:[result]	[name]([seed])	[handicap]`

## Handicap

How are handicaps assigned? Let's take the following example of a first round pairing:
 rating bar: 1800
 grade width: 200
 handicap policy: 1
 handicap above bar: no

Name	rating	MMS
P.Colmez	1900	100
F.Donzet	1789 	99
G.Zemor		1500 	97 (what is the boundary condidition?)   gap = 400/200 + 1 
D.Feldmann	1111 	96

Ranges(MMS): 1899-1701 (99) 1700-1501 (98) 1500-1301 (97) 1300-1101 (96) 

Colmez:Zemor 0 stones (top bar=no else 100-97-1=1 stone)
Donzet:Zemor 1 stone (99-97-1=1)
Feldmann:Donzet	2 stones (99-96-1=2)

It is vary rare to see a tournament where handicap above the bar exists, but it is not impossible

##Tiebreakers

Regarding tiebreakers, we don't support the nutcase ones. Our recomendation is MOS (similar to Median in Chess, and also known as SOS-2) then SOS (Chess players know it as Solkoff). 
What do we do if somebody took a bye? Well first off, every player taking a bye gets a half point added to their MMS. Then we say that your imaginary opponent is the average of all your other opponents. Once we've constructed the imaginary opponent, then we make MOS calculations.
Direct Comparison will never be implemented. Never.
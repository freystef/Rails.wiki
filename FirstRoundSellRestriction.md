#Sell Restriction during First (Stock) Round

To have some precise definitions, I use the following in the document:

**StartRound(s):** Rounds that use auction/distributions mechanism for share distribution
**ShareRound(s):** Rounds where shares are bought/sold in the standard 18xx fashion

Usually the last StartRound evolves into the first ShareRound.

**FirstRound:** Is the first round of the game, ends after all players pass in sequence
**FirstShareRound:** Is the first round of the game with public certificates offered

If the StartRound is not finished by all players passing, the FirstRound is identical to the FirstShareRound.

## Summary

Sell Restriction is GameOption with two choices: FirstRound or FirstShareRound. Defaults are selected according to the rules summary below.

**FirstRound**: 1830 (18Kaas, 18Lummer), 1880, 18AL, 18GA
**FirstShareRound**: 1856, 1889

1835 and 1851 do not allow selling of shares, that have not operated once.
18EU has no share trading at the start of the game.


## 1830 (Avalon Hill/CLASSIC)

includes 18Kaas and 18Lummer

### Rails implementation

**Sell restriction:** During FirstRound

### 1830 rules

**Avalon Hill 1830 Rules**

**Name of StartRound:** "First Stock Round"

<cite>
Players are not allowed to SELL any certificates during the FIRST Stock Round.
</cite>
(Chapter 7.0)

<cite> 1) No stock may be sold during the first Stock Round.
</cite>
(Chapter 12.0)

** Steve Thomas 1830 Rules Clarification (16th May 1999) **

<cite> Others forbid the sale of stock until the Stock Round after the one in which Corporation stock is first sold. In both cases, these interpretations are unsupported by the rules as written, all authorities, and my group.
</cite>

## 1830 (Mayfair)

### Rails implementation
1830 is only supported as 1830 AH/CLASSIC

### Mayfair 1830 Rules###

**Name of StartRound:** "Buying the private companies"

Their first Stock Round only starts after the "buying the private companies". Thus all players passing during the buying of private companies has no effect on the sale restriction.

<cite>
Certificates may not be sold in the first stock round.
</cite> (Chapter 6.1)


## 1835 

### Rails implementation

**Sell restriction:** for shares of all companies, that have not operated once (except PR)

This is an implicit FirstRound restriction, as the BY can start operating during the StartRound already 

### 1835 rules ###

**Name of StartRound:** Erste Aktienrunde / First Share Round

**Regeln der zweiten Deutsche Auflage **

<cite> In oder vor der Aktienrunde in der eine AG (außer Preußen) in Betrieb
geht, dürfen Aktien dieser Gesellschaft nicht an den Bank-Pool verkauft
werden. Eine Aktiengesellschaft muß also wenigstens ein Mal operiert
haben, bevor ihre Aktien verkäuflich werden (Ausnahme: Preußenaktien
sind sofort nach Inbetriebnahme handelbar).
</cite> (Chapter 2.6.3.2)

**2nd Edition translation by John Webley **

<cite> No shares may be sold during the first share round.
</cite> (Chapter 7.1)

<cite> No shares may be sold in a company which has not yet been floated.
</cite> (Chapter 7.3)

<cite> No shares may be sold in a company which has been floated in the current share round. (Exception the Prussian Railroad).
</cite> (Chapter 7.4)


## 1851

### Rails implementation

**Sell restriction:** for shares of all companies, that have not operated once, 

This is an implicit FirstRound restriction.

### 1851 rules ###

**Name of StartRound:** N/A, privates are shuffeld to players

**Draft rules (Version 0.08)**

<cite>
Shares in a Corporation which has not yet completed its turn in an
Operating Round may not be sold
</cite> (Selling Stock)

## 1856

### Rails implementation

**Sell restriction:** During FirstShareRound

### 1856 rules ###

**Name of StartRounds(!):** Initial Stock Round(s)

** Mayfair rules **
<cite>During the initial stock round, players may purchase, but not sell certificates.
</cite> (Playing 1856 - Initial Stock Round(s))

<cite>After the last private company is sold, the public companies are available for sale. The player may purchase or pass per the rules for a stock round, except that they may not sell any certificates as this is still an initial stock round.
</cite> (Playing 1856 - Initial Stock Round(s))



## 1880

### Rails implementation

**Sell restriction:** During FirstRound

### 1880 rules ###

**Name of StartRound:** Erste Aktienrunde, First Share Buying Round

**Deutsche Regeln**

<cite>
Während seines Spielzugs in einer Aktienrunde kann ein Spieler eine beliebige Anzahl Anteile
verkaufen, mit folgenden Ausnahmen: Die allererste Aktienrunde des Spiels läuft. 
</cite> (Kapitel XII./Verkauf von Anteilen)

**English Rules**

<cite>
During his turn in a Share Round a player can sell as many shares as he wishes, with the following restrictions: You can not sell shares in the very first Share Round. 
</cite> (Chapter XII./Sale of Shares)



## 1889

### Rails implementation

**Sell restriction:** During FirstShareRound

### 1889 rules ###

**Name of StartRound:** Initial Stock Round

**DTG rules (Version 1.0c)**

<cite>
Should all players pass before the last private company is sold, there is one operating round. ... The initial stock round then resumes, following the rules above...
</cite>

<cite>
After the last private company is sold, the next player is offered the choice of the public companies as per normal rules ... Note that this will still be during the initial stock round, so shares bought may be not be sold until the following stock round.
</cite> (Chapter 5.7)

## 18AL

### Rails implementation

**Sell restriction:** During FirstRound

### 18AL rules ###

**Name of StartRound:** No specific name

**Rules and Designer Notes (Version 1.64)**

<cite> No one may sell any certificates to the Bank during the first Stock Round of the game. 
</cite> (Chapter 3.2)

## 18EU

### Rails implementation

**Sell restriction:** N/A

During the Minor Company Initial Sale Round there is no trading of shares.

### 18EU rules ###

**Name of StartRound:** Minor Company Initial Sale Round

**Rules**

not required

## 18GA

### Rails implementation

**Sell restriction:** During FirstRound

### 18GA rules ###

**Name of StartRound:** No specific name

**Rules and Designer Notes (Version 3.26)**

<cite>
No one may sell any certificates to the Bank during the first Stock Round of the game. 
</cite> (Chapter 3.2)


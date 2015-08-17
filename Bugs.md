# Rails 2.0 Bugs

## Bugs fixed in Beta 4 Release

### UI Bugs
* fixed bug in GameSetupWindow that prevented selection of the next player name by mouse
* fixed bug in GameSetupWindow to show options after selection of a different game
* Fixed UI problem in StartRoundWindow: did not show the correct info text for start items
* Removed stock space coordinates from par prices in Game Status window

## Bugs fixed in Beta 3 Release

### Fixed 1830 bugs:
* Add correct handling of Coalfield rights (both tile laying and revenue calculation)

### Fixed 1880 bugs:
* Definition of tiles 8858, 8854, 8885 were wrong (sides connected to sides, instead sides to the towns), Effect was wrong revenue calculations
* Added Beijing 8887, 8888 to handemade tiles, as they cannot be setup correctly with TileDesigner
* Fixed definition of tile 8879 (Shanghai): Loop track from city to city
* Fixed definition of tile 8880 (Shanghai): Duplicate track definition, wrong side to side connection instead of side to city
* Fixed definition of tile 455: wrong name (495)
* Fixed definition of Bejing green 8886: Loop track from city to city, duplicate track definition
* Added Beijing -80004 to handemade tiles, cannot be setup correctly with TileDesigner
* Reverted to the working version of Ferry modifier (based on RevenueBonuses defined on map.xml)
* Fixed omission in Express Modifier: Protect ferry modifier vertices to incorporate ferry maluses for express trains
* Fixed bug on Mouse-Overs for player certificates details: president was always shown as 20% certificate 
* Only offer tile lays for which the company has the permission to lay that tile colour
* Improved undo/redo behavior during operating rounds by adding state variables
* Fixed wrong 1880 Stockmarket attribute
* Fixed double reporting of 'company operates' for investors in 1880
* Fixed display bug in Investor exchange message
* Reordered player order shown in report window
* Selection of Building Rights: Show only selections with the correct number of building rights
* Added Par-Slot and Rights chosen after purchase of director to the report window 
* Fixed bug that have the game terminate before the last company operates
* Fixed bug that 6E, 8, 8E trains ignored towns
* Added brokerage fee to report window
* Do not show zero payoffs of Privates in later phases
* Fixed wrong output to report window: no discard of trains to pool anymore, added option to TrainManager where to discard trains

### Fixed 18EU bugs:
* Rails stopped during StartRound

## Open Bugs

### Open 1880 bugs/issues
* Enforce correct tile lays around Beijing
* Shows Investor Home number below exchanged Token until the OR ends (Investors get closed only at the end of the round currently)

## Start Window
* Duplicate player names are not checked, silent error
* Opens Option panel on choosing different game
* Does not add another player on mouse click 

## Potential Bugs

Many of them are fixed by now, but fix has to be confirmed.

### 1830

From John David Galt after alpha 4 on dev list:

*  The "privates" line of the Game Status window is blank.  Players do
get income for their privates and companies can buy them, but you can't
see who owns them.

*  Once a company does buy a private, it's also not shown as owning it.
Both the Game Status and Map windows have spaces for the purpose, and
both are left blank, at least initially.

*  When buying a share from the bank pool, this dialog comes up:

   Buy a 10% share of B&O from PortfolioModel for $82?

*  I can set "unlimited diesels" in the options screen, but the display
of future trains still says D(6), not D(+).

*  The next OR after my company has bought in privates, the names are
filled in on the Map window, but not the Status window.  But at this
point, the only button not grayed out on the Map window is Buy Privates,
so the game can't continue.

### 1835

From Pieter Lust reported on 1.7.12 on user list ('Bug with Prussian dividends in 1835?':
Prussian dividends are not always calculated correctly.

From Volker Schnell on 1.7.12 on dev list ('Rails 1.7.2, 1835 problems'):

* Priority deal not correct during start round interrupted by operating round: Fixed with test game. 
* Share selling in second+ start round not allowed: Still to be fixed.

From John David Galt on 1.7.12 on dev list ('Bug, 1.7.12, 1835, buying shares'):


Shares allowed to buy not offered to player

From Volker Schnell on 1.7.12 on dev list ('1835 Shareprice of Pru at the End of an SR'):
Issue with share price of PR

From John David Galt on 1.7.12 on dev list ('Bug, 1.7.12, 1835'):
Not all allowed tiles are offered

From Volker Schnell on 1.7.? on dev list ('1835 bug Exchange presedencie'):
Some issues in the selection of the exchanged share for director share.


### 1856

From John David Galt after alpha 4 on dev list:

*  As with 1830, the "privates" line in Game Status is blank, though the
Map window does show them once a company buys them in.

*  The ability to undo several turns (by clicking on a step in Game Report
and then "Play from here" does not function.  I can undo turns, but only
by using Moderator -> Forced Undo in the Game Status window.

*  A railroad that takes a loan buys in the Ship private during the
tile-laying phase of its turn is not being allowed to place the port token
before running.  It is not offered as an option during the token-laying
phase, and if I select Special -> Lay port token, nothing happens.

### 1880

From Martin Brumm after alpha 5 on dev list:

* The player order in the GameStatus Window isnt updated after the
Startround of the Investors ended. It is however updated before the
Investors are chosen. (This was implement by Eric Voss in a number of
commits in February and April 2012 -> b95fd7f, e5581e3).

* The Popup veryfying that you want to buy a share, states buying a share
from PortFolioModel (should be either IPO or Bank).
(fixed)

* The Parslots/Rights in 1880 arent updated
(Confirmed in ATG test game, see save file)

From Peter Lindholm on 1880 Rails Issues in 1.8.7:

1. Undos in Rails do not reset completely to the state prior to the
   previous action
    1. Most obvious is when a company is started then an undo is
       performed if the player changes their mind and wishes to start
       another company. The Undone company still takes a slot in the
       par slot table.
2. Rails does not automatically add the +50 for the Russia to
   Vladivostok run.
3. Communist Phase (Begins when 1st four train is bought, ends when
   first 6 train is bought)
    1. Rails does not prevent the a Foreign Investor that still exists
       from operating (there should be no track lay, no earnings).
    2. Rails does not freeze the stock market (stock values should not
       move from operations and/or stock sales)
    3. Rails does not prevent directors from selling their company
       stock (directors cannot sell shares in companies they control)
4. Occasionally Rails retires trains after the companies operate around
   to the last train purchaser but then does not go into the stock
   round but sticks on Done clicks in the operating round window and
   starts deleting trains.
5. Rails does not make the special two trains ($250, takes up train
   slot on company but does not count as a required train for the
   company) available after the first 6 train is bought.
      


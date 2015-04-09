# Rails 2.x Roadmap

## 2.0 Rails Improvements

### Tile and Token lays

**Done:** 

* Full rule complying Tile and Token lays

**TODO:**

* Special tile and token lays: Cover all edge cases / rules ambiguities, see separate document on Special Privates

### Total worth calculation

**Done**: Total worth calculation works in all cases, except after share price changes.

**TODO:**

* Define Valuable interface and implement that to Portofolios and Certificates
  
        
### Designation of Implementation Levels

There was a discussion on dev list ('Specification of implementation levels for different 18xx games in Rails') how to better define the maturity and implementation of 18xx games.

**TODO:** 

* Finalize discussion and implement that in Rails

        
## Rails 2.0 Bugs

### General

 **StartWindow:** 
 * Duplicate player names are not checked, silent error
 * Opens Option panel on choosing different game
 * Does not add another player on mouse click 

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

* The Parslots in 1880 arent updated.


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
      
        
## Rails 2.1+ Features

### Train buying

**TODO:***
 
* Question: What is the general definition of a route? Currently: Run 2 train, if Revenue > 0, there is a route
* Route check => Forced Train Purchase (2.1)

### Turn-based realtime play
Idea is to base it on Google Play Game Services.
Currently Java on Desktop not supported directly, but it is possible to use the REST-API. For REST there is a Java 1.6 support and several REST-API client libraries.

### Rails save file
The current Rails save file uses Java persistency approach. This has several drawbacks (difficult to evolve over time, not easy to edit/read). 
Replacement via a XML/JSON based approach.

### Java re-implementation of Tile Designer application

Discussed with Martin Brumm and John Tamplin on dev list ('Support needed: New complex Tiles and Maps)

Based on ideas from the Perl code of John Tamplin define the creation of svg-files from the definitions in Tile.xml.

### Replacement of Batik Library
Either replace batik library (for SVG) display by a more lightweight SVG library **OR** leverage power of batik to replace Swing graphic functionality. Currently the output quality is sub-par.

*Remark*:  Salamander SVG library showed in a first test that is no possible replacement.

### Trading of Privates between Players

The last missing piece of functionality for 1830.

### UI Tables

**Done:** Prototype available, testing possible in 18NL (and 18Lummer)

**TODO:** 

* Add missing functionality (2.1)

### Create UI Hierarchy

Create a class hierarchy for the swing UI classes similar to the one for the Rails core engine.

**Done:** Define interfaces (UIRoot, UIItem)

**TODO (2.1):** Implement interfaces

### Merging RailsItem and RailsModel

Let RailsItem implement Model by Default and drop RailsModel abstract class.

Advantage: This reduces complexity of the class hierarchy with little performance cost.

**TODO (2.1)**: Should this be done?

### XML terrain definition

**TODO (2.1):**
Discussed with Martin Brumm on dev list ('Terrain XML definitions)

* Define Terrain in Defaults:

        <Defaults>
           	<Terrain type="mountain" cost="80" />
           	<Terrain type="river" cost="40" />
        </Defaults>

* Terrain on Hexes:

        <Hex name="D8" tile="0"/>
        	<Terrain type="mountain"/>
        </Hex>

* Terrain on Edges:

        <Edge from="D8" to="E9">
        	<Terrain type="river" />
        </Edge>
    
* This also allows moving the impassable definitions from Hexes to Edges:

        <Edge from="D8" to="E9">
        	<Impassable />
        </Edge>


### Rotation attribute in TileSet.xml (todo, sfy)

Requested by Oliver Heck on dev list ('Tile orientation in 1835'):
Add rotation attribute that allows game-specific rotation defaults for tiles.

**TODO (2.1):** Still open...

### Support of game variants

**TODO (2.1):**

Discussed on dev list ('Variants and GameOptions', '1835 Schlesien'):

* An example of the GameVariant tag:

        <Variant name="Schlesien">
        	<Option name="StartRound" value="Clemens" suggest="yes"/>
        	<Option name="LDIncome" value="30M"/>
        </Variant>
This would give the user the checkbox to activate the Schlesien variant 
and would do the following:

    * A GameOption "Schlesien" to true, that can be used itself as a value 
    in a IfOption tag.
    
    * In the option display to the user the options are preset according to 
    the variant. If suggest is not set, the option is grayed out.
    If suggest is set to yes, the user can deviate, however there will be a 
    visual indication that the option is preset by the variant.
    
* Further refinements:

    * If variants are mutually exclusive they can be defined with a group 
    attribute.

            <Variant name="Schlesien" group="map">
            <Variant name="Hessian" group="map">

        In this case the variants with the same group name will be selected from 
        a dropdown list.
    
    * If several variants can be chosen simultaneously and they set the same 
    GameOption the variant which does not have suggest takes precedence. If 
    neither has suggest, the first in ordering will take precendence, but a 
    warning will be issued.
    
### 1835

* OBB auto-close after laying of both tiles
* Transfer of presidency: Allow old president to choose the share(s) received in return.


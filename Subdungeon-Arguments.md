The line will be preceeded by `f;` to denote that this is a floor and not a dungeon.  The following values are comma separated.

0: Floor index (1 indexed)

1: Raw Name of Floor

2: # of floors

3: Flag Set 1

* `& 1 << 0` = Unknown.  Some early normal dungeons.
* `& 1 << 1` = Unknown.  Some very early normal dungeons.
* `& 1 << 2` = Unknown.  Some normal dungeons.
* `& 1 << 3` = Unknown.  Some early normal dungeons.
* `& 1 << 4` = Unknown.  Most normal dungeons. 
* `& 1 << 5` = Unknown.  All versions of Sunday dungeon (All days dungeon Sunday subfloors, old weekend dungeon, current Sunday dungeon), Lightless Devils' Nest, and 2 floors of Start Tower. 
* `& 1 << 6` = Unknown.  All versions of Sunday dungeon (All days dungeon Sunday subfloors, old weekend dungeon, current Sunday dungeon), Dark-Breaking Wings, and all floors of Start Tower. 
* `& 1 << 7` = Technical
* `& 1 << 8` = Something something tournament?  Also a start tower floor.
* `& 1 << 9` = Scorable dungeon

4: Stamina Cost

5: Floor Music

6: Boss Music

7: Disables Flag
* `& 1 << 0` = Disables Fire Orbs
* `& 1 << 1` = Disables Water Orbs
* `& 1 << 2` = Disables Wood Orbs
* `& 1 << 3` = Disables Light Orbs
* `& 1 << 4` = Disables Dark Orbs
* `& 1 << 5` = Disables Heal Orbs
* `& 1 << 6` = Disables Active Skills 
* `& 1 << 7` = Disables Leader Skills
* `& 1 << 8` = No Continues
* `& 1 << 9` = No Rewards (Eggs, EXP, Coins, Pal Points)
* `& 1 << 10` = Disables Awoken Skills

8+: These are the UI-displayed drops for the dungeon.  +10000 is added for a Rare indicator.  All arguments 8 and on are drops until a zero is reached which acts as a sentinal value.

Flag: After the sentinel 0, there's another flag argument.

* `& 1 << 0` = Will include Prev Floor.
* `& 1 << 1` = Unused.
* `& 1 << 2` = Will include Start Timestamp.
* `& 1 << 3` = Will include S-Rank Score.
* `& 1 << 4` = Will include Unknown Value (After Start Timestamp).
* `& 1 << 5` = Special requirements will not be `0, 0`.
* `& 1 << 6` = Will include Pipe Hell.
* `& 1 << 7` = Will include End Timestamp.

Prev Floor: This only appears sometimes, but it signifies a previous dungeon that must be completed to unlock.  It is two values, a dungeon id, and a floor index.

Start Timestamp: This only appears sometimes.

S-Rank Score: An int for minimum score to get S-Rank (?)  (It's unknown where this goes in respect to the other variables, but it goes before pipe hell)

Unknown Value: This sometimes comes after Start Timestamp in story dungeons.  It's 6 for all story dungeons except Mystics & Spectres story mode where it's 20.

Pipe Hell: This only appears sometimes.  This takes the form of a long string of pipe-separated sets of colon-separated key-value pairs with the exception of some keys which show up without a value.  When the value is an array, it is semicolon-separated.

* **\<Multiple \*s>**: Filler. Always appears alone and is in some placeholder subdungeons.
* **5\*4**: The dungeon has a 5\*4 board.  Takes no values.
* **7\*6**: The dungeon has a 7\*6 board.  Takes no values.
* **hp**: Dungeon enemy HP multiplier<sup>1</sup>
* **at**: Dungeon enemy ATK multiplier<sup>1</sup>
* **df**: Dungeon enemy DEF multiplier<sup>1</sup>
* **battr**: Bonus Attribute (Attr ID, HP<sup>1</sup>, ATK<sup>1</sup>, RCV<sup>1</sup>)
* **brare**: Bonus Rarities (Bitmap of buffed rarities (0b1 = 1* buff, 0b10 = 2* buffed, 0b11 = 1* and 2* buffed), HP<sup>1</sup>, ATK<sup>1</sup>, RCV<sup>1</sup>)
* **btype**: Bonus Type (Type ID, HP<sup>1</sup>, ATK<sup>1</sup>, RCV<sup>1</sup>)
* **bossw**: Unknown (Only used in dungeon 4794 (OPM))
* **cmbf**: Combo orb skyfall.  First arg is drop chance * 100, second optional arg is max combo orbs on screen.
* **dg**: Dungeon background (?). Unknown where to match ID to image.
* **dmsg#**: The #th dungeon message.  Unknown where these appear.
* **smsg#**: The #th small message.  Unknown where these appear.
* **fc#**: The #th fixed card.  Somewhere between 1 and 16 args.
    * Monster ID (0 if Empty)
    * Level (default 99)
    * HP+ (default 0)
    * ATK+ (default 0)
    * RCV+ (default 0)
    * Awakening Count (default MAX)
    * Skill Level (default MAX)
    * 6 slots (probably) representing Latent awakenings (default 0,0,0,0,0,0)
    * The Awakening ID of the SA
    * NB: Sometimes, instead of latents and SAs, there's a single `99`.  It's unknown what this represents, but there are multiple examples in Odin's story mode.
    * NB: In one case, instead of latents and SAs, the next arguments are `a, 4058`.  It is unknown why, but it's in dungeon 5514 (58 Million Downloads Tournament-7x6 Board)
* **fdsn**: Fixed Drop Skin Number (forced Orbskin ID)
* **ft**: Fixed Move Time (Seconds * 10)
* **hpfix**: Fixed Player HP
* **mm**: Probably the background monster image in story dungeons.  Story dungeons that share the same **mm** have the same background image, but dungeons that share the same background image don't necessarily share an **mm** (accidental redundancy? kirin images in suzaku's chapter have different IDs).  Numbered from 10001 up.  Unknown how to match.
* **ndf**: No Drop Fall (No Skyfall). Takes no values.
* **rsd76**: Point reduction with 7\*6 board. 
* **rsm#**: Point multiplier<sup>2</sup> when activating awakening ID #.
* **rsma**: Always 000 (0 poorly multiplied by 100?).  No matching bonus?
* **rsmtm**: Multiplier<sup>2</sup> to remaning time point bonus.
* **rtime**: Ranking time limit (in seconds)
* **ta**: Regular time limit (in seconds)
* **tvm**: Fever mode.  Has a colon after, but takes no arguments.
* **vsbmc**: Always 100 in 8p dungeons.
* **vsbmd**: Always 100 in 8p dungeons.
* **vsbme**: Always 100 in 8p dungeons.
* **vsbmw**: Always 100 in 8p dungeons.
* **vsbp**: BP awarded.  8 arguments for awarded BP for 1st, 2nd, etc. place respectively.
* **vsep**: BP awarded.  8 arguments for awarded BP for 1st, 2nd, etc. place respectively.

<sup>1</sup> These stat multipliers are multiplied by 10,000.<br>
<sup>2</sup> These score multipliers are multiplied by 100.

End Timestamp: This only appears sometimes.

Special Requirements: This is multiple values.  First a special dungeon/requirement type and then arguments to that.  If dungeon is not special, the values are `0, 0`

* 0 - No Special Rule
* 2 - Max Cost = arg1
* 4 - Max Rarity = arg1
* 7 - All monsters must have type arg1
* 9 - All Attr. Required.  args are [1, 2, 3, 4, 5]. They could presumably require specific attrs, but that's unused.
* 10 - No Dupes.  [0] for just subs, [4] for leaders too, or [4, 2, 3, 4, 5] in one case (dg 3359). Unknown what the difference is.
* 11 - Special dungeon. args are max_cost, a, b, c, and m in rogue equation
* 13 - Required Monster. arg1 is monster ID
* 14 - Teams of \<arg1> or fewer monsters


NOTE: This data seems manually inputted?  There are plenty of typos and missing characters especially in the pipe hell.  Sometimes a pipe will be missing or they'll forget a colon.


Stuff that has to exist somewhere:
* Whether drops are visible without clear
* Background color of tab
* Background image of tab
* Whether it drops + points
Behavior types:

* `orb_change`
	* `from_orbs`: `List[int]` (List of attributes)
	* `from_invert`: `bool` (If True, from_orbs is orbs that are not changed)
	* `to_orbs`: `List[int]` (List of attributes)
	* `amount`: `int` (Maximum # of changed orbs)


* `board_change`
	* `board_shape`: `List[List[int]]` (Resulting board)


* `damage`
	* `unit`: `str`
		* `flat` - Deals X damage
		* `multiplier` - Deals X times card's ATK
		* `hp_multiplier` - Deals X times team's HP
		* `team_multiplier` - Deals X times team's ATK
		* `grudge_multiplier` - Deals `min_damage` to X damage based on HP
		* `gravity` - Deals X% of enemy's remaining HP 
		* `true_gravity` - Deals X% of enemy's total HP 
	* `amount`: `int` (What unit's X is)
	* `min_damage`: `Optional[int]` (If not null, X is random between `min_damage ` and `damage`)
	* `attribute`: `Optional[int]` (Attribute of damage dealt.  If null, then attribute of card)
	* `recover`: `float` (Recover X percent of damage as HP)
	* `mass_attack`: `bool` (Damage is dealt to all enemies)
	* `laser`: `bool` (Damage is true and attributeless)
	* `team_mult_attr`: `Optional[List[int]]` (If not null, damage is based on team Attr. damage)
	* `target_attribute`: `Optional[int]` (Only target this attribute of monster)


* `recover`
	* `unit`: `str`
		* `flat` - Heals X HP
		* `multiplier` - Heals X times card's RCV HP
		* `team_multiplier` - Heals X times team's RCV HP
		* `n/a` - Do not heal HP
	* `amount`: `int` (What unit's X is)
	* `skill_bind`: `int` (Recover card binds by X turns)
	* `awoken_bind`: `int` (Recover awoken binds by X turns)
	* `match_bind`: `int` (Recover cannot match color effect by X turns)

* `buff`
	* `turns`: `int` (The number of turns the buff lasts for)
	* `buff_type`: `str` (Determines the shape of `details`)
	* `details` (Details about buff)

* `inflict_debuff`
	* `buff_type`: `str` (Determines the shape of `details`)
	* `details` (Details about debuff)


Buff Details:

* `shield` (DMG shield)
	* `strength`: `float` (reduce damage taken by X%) 
	* `attribute`: `List[int]` (reduce damage from attrs (`[]` is all))

* `stat_mult` (fixed ATK multiplier)
	* `stats`: `[float, float, float]` (HP, ATK, and RCV mults)
	* `target`: `Target` (Cards affected)

* `counterattack` (Counterattck)
	* `mult`: `float` (ATK multiplier)

* `mass_attack` (Forced Mass Attacks)

* `skyfall_chance` (Increase skyfall chance)
	* `attributes`: `List[int]` (Which attributes)
	* `percentage`: `float` (Chance increase amount)

* `orb_movement` (Increase orb movement time)
	* `unit`: `str` (`flat` or `multiplier`)
	* `amount`: `int` (The flat amount or multiplier)

* `attribute_change` (Change team attribute)
	* `attribute`: `int` (Attribute)
	* `target`: `Target` (Cards affected)

* `enemy_attribute_change` (Change enemy attribute)
	* `attribute`: `int` (Attribute)

* `increase_combo` (Increase combo)
	* `additional_combos`: `int` (# of additional combos)

* `void` (Void enemy buff)
	* `damage_void`: `bool` (Voids damage void)
	* `attribute_absorb`: `bool` (Voids attribute absorption)
	* `damage_absorb`: `bool` (Voids damage absorption)

* `increase_skyfall` (Increase effect skyfall)
	* `percentage `: `float` (Chance increase amount)
	* `attributes`: `List[int]` (Attributes affected. `[]` is all)
	* `type`: `str` (`enhanced`, `locked`, or `nail`)

* `disable_skills` (Disable ally skills)

* `unmachable` (Orbs are unmatchable)
	`attributes`: `List[int]` (Affected attributes)
	
* `autoheal` (Autoheal HP)
	`percentage`: `float` (Percent of RCV to heal)
	
* `no_skyfall` (No skyfall)

* `spinner` (Roulette creation)\
	* `speed`: `float` (Changes every X seconds)
	* `shape`: `List[List[int]]` (Shape of spinners if not random)
	* `random_count`: `int` (Number of random spinners to place)

	
Debuff Details:

* `delay` (Delay enemy)
	* `turns`: `int` (Number of turns)

* `guard_break` (Break defence)
	* `percent`: `float` (Decrease defence by X%)

* `poison` (Poison)
	* `mult`: `float` (Poison deals X times ATK)


Target: (ORed, but all empty means all affected)

* `attributes`: `List[int]` (Affected attributes)
* `types`: `List[int]` (Affected types)
* `self`: `boolean` (Affects self)
* `target_bitmap`: `int`
	* `1` - self
	* `2` - team leader
	* `4` - friend leader
	* `8` - all subs
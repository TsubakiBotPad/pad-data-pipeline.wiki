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







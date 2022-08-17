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
    
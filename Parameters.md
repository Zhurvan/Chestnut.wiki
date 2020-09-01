### Command Usage:

Use the command `+params` (shorthand is `+p`) along with several possible filters. The command searches through the questions database for bonuses that meet the provided requirements and queues them up for your pk. Note that the bot will only tell you if the filter returns no results and not if you are giving it a nonexistent category or difficulty. This page contains documentation for each possible filter along with examples.

Please read [Category Aliases](https://github.com/Bubblebyb/pk-bot/wiki/Category-Aliases) and [Difficulty Aliases](https://github.com/Bubblebyb/pk-bot/wiki/Category-Aliases) to know what to use in the place of [CATEGORY/SUBCATEGORY] and [DIFFICULTY].

* #### Select a single category, subcategory, difficulty, or year:

    * `+p [CATEGORY/SUBCATEGORY/DIFFICULTY/YEAR]` (clears current selection first)
    * Examples: `+p 3` `+p amhist` `+params 2010`
        * The first example would select all questions at HS Regs difficulty, the second would select all US History questions, and the third would select all questions from 2010

* Select both a category/subcategory and a difficulty

    * `+p [CATEGORY/SUBCATEGORY] [DIFFICULTY] `(clears current selection first)
    * Examples: `+p hist 4` `+params britlit 6`
        * The first example would select all HS Regs+ History questions while the second would select all British Literature questions at Easy College difficulty

* Add more bonuses to existing selection

    * Use the same method as the two previous uses but include 'add' or 'a' after the command
    * Example: `+p a sci 5` `+params add bio`

* Select All Questions

    * `+p all`

* Reset current selection

    * `+p reset` or `+p r`

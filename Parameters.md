### Command Usage:

Use the command `!params` along with several possible filters. The command searches through the questions database for bonuses that meet the provided requirements and queues them up for your pk. Note that the bot will only tell you if the filter returns no results and not if you are giving it a nonexistent category or difficulty. This page contains documentation for each possible filter along with examples.

Please read [Category Aliases](https://github.com/Bubblebyb/pk-bot/wiki/Category-Aliases) and [Difficulty Aliases](https://github.com/Bubblebyb/pk-bot/wiki/Category-Aliases) to know what to use in the place of [CATEGORY] and [DIFFICULTY].

* #### Select with both difficulty and category:
    * `!params [CATEGORY] [DIFFICULTY]` 
    * `!params ce 1`
        * This will select all Current Events bonuses that are at Middle School difficulty.

* #### Select with only the difficulty:
    * `!params diff [DIFFICULTY]`
    * `!params diff 2`
        * This will select all bonuses that are at Easy High School difficulty.

* #### Select with only the category:
    * `!params cat [CATEGORY]`
    * `!params cat history`
        * This will select all History Bonuses

* #### Select more bonuses with another filter
    * `!params add [CATEGORY] [DIFFICULTY]`
    * `!params add science 5`
        * This will add all Science bonuses that are at National High School difficulty to your already selected bonuses.

* #### Select all:
    * `!params all`
        * This will select all bonuses.

* #### Reset the selection:
    * `!params reset`
        * This will reset the current selection.




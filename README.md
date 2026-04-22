# CSV Mod
## CSV file modifying program written in python 🤢

Currently, I'm working on this just to get my finances in order by looking at the CSV files I exported from my bank website lol

Since I'm not tracking versions, etc, I will be taking notes on changes in flight here ATM.

Changes in flight:
- Allow use of different input keys to dictate different sources for the input records
    - `raw_input`: Take the current record value to modify as the input file has it recorded. This will ignore and overwrite previous modifications to this record during this run. 
    - `input`: Alias for `raw_input` since it has the most sane default behavior for a newcomer.
    - `live_input`: Take the current record value to modify as it has been modified during this run. Allows for somewhat more complex modifications (I think). The same behavior *may* possible to achieve using an array of strings rather than a `live_input` key, but i'm not sure if there's 100% parity of feature possibilites there yet... I Haven't run the math in the ol' mental model in my head.
- Allow the input record to have an array of strings as a value instead of a single string so several different inputs can result in the same modification.
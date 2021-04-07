Welcome to the Blackjack wiki!

# Ideas

* instead of recording cards, results, etc to individual class variables, write everything to a nested list for each player:
    * `{1: {'cards': ['A','K'], 'action': 'stand', 'result': 'Blackjack', 'w/l/p': 'win'}}`
    * where the outer key is the hand number (allowing for a split where a single player can have more than one hand)

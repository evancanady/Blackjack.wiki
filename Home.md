Welcome to the Blackjack wiki!

# Ideas

* instead of recording cards, results, etc to individual class variables, write everything to a nested list for each player:
    * `{1: {'cards': ['A','K'], 'action': 'stand', 'result': 'Blackjack', 'w/l/p': 'win'}}`
    * where the outer key is the hand number (allowing for a split where a single player can have more than one hand) 
>>> master[1] = {}
>>> master
{1: {}}
>>> master[1]['hand'] = ['A','K']
>>> master
{1: {'hand': ['A', 'K']}}
>>> master[1]['result'] = 'Blackjack'
>>> master[1]['action'] = 'stand'
>>> master
{1: {'hand': ['A', 'K'], 'result': 'Blackjack', 'action': 'stand'}}
>>> master[1]['result']
'Blackjack'
>>> master[2] = {}
>>> master[2]['hand'] = [2,3]
>>> master[2]['action'] = 'hit' 
>>> master[2]['hand'].append('A')
>>> master
{1: {'hand': ['A', 'K'], 'result': 'Blackjack', 'action': 'stand'}, 2: {'hand': [2, 3, 'A'], 'action': 'hit'}}
>>> master[2]['result'] = 'lose'
>>> master
{1: {'hand': ['A', 'K'], 'result': 'Blackjack', 'action': 'stand'}, 2: {'hand': [2, 3, 'A'], 'action': 'hit', 'result': 'lose'}}
>>> import pandas as pd
>>> df = pd.DataFrame.from_dict(master)
>>> df
                1          2
hand       [A, K]  [2, 3, A]
result  Blackjack       lose
action      stand        hit
>>> df = pd.DataFrame.from_dict(master, orient='index')
>>> df
        hand     result action
1     [A, K]  Blackjack  stand
2  [2, 3, A]       lose    hit
>>> df.reset_index()
   index       hand     result action
0      1     [A, K]  Blackjack  stand
1      2  [2, 3, A]       lose    hit
>>> df
        hand     result action
1     [A, K]  Blackjack  stand
2  [2, 3, A]       lose    hit
>>> df.rename_axis('thing')
            hand     result action
thing                             
1         [A, K]  Blackjack  stand
2      [2, 3, A]       lose    hit
>>> df
        hand     result action
1     [A, K]  Blackjack  stand
2  [2, 3, A]       lose    hit
>>> df = df.rename_axis('thing')
>>> df = df.reset_index()
>>> df
   thing       hand     result action
0      1     [A, K]  Blackjack  stand
1      2  [2, 3, A]       lose    hit
>>> 

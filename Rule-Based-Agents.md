# Rule Based Bots 
For comparison and benchmarking, we have also implemented rule based agents or RB-agents. The RB-agents play the hanabi game by following defined rules, and therefore need no training. We also use these rule based agents to train the RL-agents, and to evaluate if the RL-agents can learn the strategies of the RB-agents.

## Simple Bot 
The Simple Bot is based on the Simple Agent from https://github.com/Quuxplusone/Hanabi. Simple Agent follows a couple of simple rules to play hanabi, and assumes all other players also follow these rules:
1. Any color hint on a card means this card is playable
2. A value hint is not necessary playable. If your left partner gave a value hint on your oldest card, all cards revealed in this hit are not directly playable (see point 5).
3 If no card is playable, Simple Bot will try to give a helpful hint. A helpful hint only hints cards to a player, that are all playable. It can be either a value or color hint to any player.
4. If no helpful hint can be given, Simple Bot will discard his oldest card if possible.
5. If discarding is not possible, Simple Bot will give a rank hint to his right neighbor on his oldest card. This doesn't necessarily mean that the revealed cards are playable, 
Hanabi Doc
===
### Observation Types:
- #### CARD_KNOWLEDGE: Player has all information about past hints
- #### SEER: Player sees all cards, including own ones
- #### MINIMAL: No memory about past hints included

# Available variations of Environment
Environment names are passed as strings into constructor of HanabiEnv via 
```
run_experiment.create_environment(game_type='Hanabi-Small', num_players=4) 
```
## Hanabi-Full or Hanabi-Full-CardKnowledge
- colors: 5
- ranks: 5
- players: adjustable
- info_tokens: 8
- life_tokens: 3
- observation_type: CARD_KNOWLEDGE

## Hanabi-Full-Minimal
- colors: 5
- ranks: 5
- players: adjustable
- info_tokens: 8
- life_tokens: 3
- observation_type: MINIMAL

## Hanabi-Small
- colors: 2
- ranks: 5
- players: adjustable
- hand_size: 2
- info_tokens: 3
- life_tokens: 1
- observation_type: CARD_KNOWLEDGE

## Hanabi-Very-Small
- colors: 1
- ranks: 5
- players: adjustable
- hand_size: 2
- info_tokens: 3
- life_tokens: 1
- observation_type: CARD_KNOWLEDGE


# Main Loop conventions that are used throughout code:


### Phase: 
Runs the agent/environment loop until a desired number of steps. Finishes until minimum number of steps 
is reached.

### Iteration: 
Includes several episodes

### Episode/Trajectory: 
One episode comprises all state-action transitions within one game

### Step: 
Single Step/Interaction between one agent and the environment

# Quickstart with Dopamine-Framework(suggested)
- TBD: For now check out how it's implemented in the agents/rainbow/train file

# Quickstart with env class only 
```
environment = rl_env.make()
config = { 'players': 5 }
observation = environment.reset(config)
while not done:
     # Agent takes action
     action =  ...
     # Environment take a step
     observation, reward, done, info = environment.step(action)
```
Hanabi Game Enviroment - Most important Files and Classes
===
# File: rl_env.py
## class HanabiEnv  
MAIN environment Interface that all implementations should use

### Implemented methods:

#### reset(): 
resets env for a new game 
- returns: observation object 
### !!!CAUTION!!! ###
Observation Object contains ALL HANDS OF ALL PLAYERS
### !!!CAUTION!!! ###

#### num_moves(): 
- returns: total number of moves in this game (legal or not)

#### step(): 
take one step in the game
- args: action dict
##### Possible actions:
- { 'action_type': 'PLAY', 'card_index': int }
- { 'action_type': 'DISCARD', 'card_index': int }
- { 'action_type': 'REVEAL_COLOR','color': str,'target_offset': int >=0}
- { 'action_type': 'REVEAL_RANK','rank': str,'target_offset': int >=0}

- returns: observation dict

#### _extract_dict_from_backend():
Extract a dict of features from an observation from the backend
- args: 
player_id: Int, player from whose perspective we generate the observation.
observation: A `pyhanabi.HanabiObservation` object.
- returns:
obs_dict: dict, mapping from HanabiObservation to a dict


#### make():
- args: env_name, num players, path-to-pyhanabi file
there are several predefined environments.
alternatively, here we can include our own setup
- returns: env object


## class Agent TBD

### Implemented methods:
#### init
#### reset
#### act



Important Object Notations
===
## Observation Object Example

```
{'current_player': 0,
         'player_observations': [{'current_player': 0,
                                  'current_player_offset': 0,
                                  'deck_size': 40,
                                  'discard_pile': [],
                                  'fireworks': {'B': 0,
                                                'G': 0,
                                                'R': 0,
                                                'W': 0,
                                                'Y': 0},
                                  'information_tokens': 8,
                                  'legal_moves': [{'action_type': 'PLAY',
                                                   'card_index': 0},
                                                  {'action_type': 'PLAY',
                                                   'card_index': 1},
                                                  {'action_type': 'PLAY',
                                                   'card_index': 2},
                                                  {'action_type': 'PLAY',
                                                   'card_index': 3},
                                                  {'action_type': 'PLAY',
                                                   'card_index': 4},
                                                  {'action_type':
                                                  'REVEAL_COLOR',
                                                   'color': 'R',
                                                   'target_offset': 1},
                                                  {'action_type':
                                                  'REVEAL_COLOR',
                                                   'color': 'G',
                                                   'target_offset': 1},
                                                  {'action_type':
                                                  'REVEAL_COLOR',
                                                   'color': 'B',
                                                   'target_offset': 1},
                                                  {'action_type': 'REVEAL_RANK',
                                                   'rank': 0,
                                                   'target_offset': 1},
                                                  {'action_type': 'REVEAL_RANK',
                                                   'rank': 1,
                                                   'target_offset': 1},
                                                  {'action_type': 'REVEAL_RANK',
                                                   'rank': 2,
                                                   'target_offset': 1}],
                                  'life_tokens': 3,
                                  'observed_hands': [[{'color': None, 'rank':
                                  -1},
                                                      {'color': None, 'rank':
                                                      -1},
                                                      {'color': None, 'rank':
                                                      -1},
                                                      {'color': None, 'rank':
                                                      -1},
                                                      {'color': None, 'rank':
                                                      -1}],
                                                     [{'color': 'G', 'rank': 2},
                                                      {'color': 'R', 'rank': 0},
                                                      {'color': 'R', 'rank': 1},
                                                      {'color': 'B', 'rank': 0},
                                                      {'color': 'R', 'rank':
                                                      1}]],
                                  'num_players': 2,
                                  'vectorized': [ 0, 0, 1, ... ]},
                                 {'current_player': 0,
                                  'current_player_offset': 1,
                                  'deck_size': 40,
                                  'discard_pile': [],
                                  'fireworks': {'B': 0,
                                                'G': 0,
                                                'R': 0,
                                                'W': 0,
                                                'Y': 0},
                                  'information_tokens': 8,
                                  'legal_moves': [],
                                  'life_tokens': 3,
                                  'observed_hands': [[{'color': None, 'rank':
                                  -1},
                                                      {'color': None, 'rank':
                                                      -1},
                                                      {'color': None, 'rank':
                                                      -1},
                                                      {'color': None, 'rank':
                                                      -1},
                                                      {'color': None, 'rank':
                                                      -1}],
                                                     [{'color': 'W', 'rank': 2},
                                                      {'color': 'Y', 'rank': 4},
                                                      {'color': 'Y', 'rank': 2},
                                                      {'color': 'G', 'rank': 0},
                                                      {'color': 'W', 'rank':
                                                      1}]],
                                  'num_players': 2,
                                  'vectorized': [ 0, 0, 1, ... ]}]}
```

## Config Dict
```
Args:
      config: dict, With parameters for the game. Config takes the following
        keys and values.
          - colors: int, Number of colors \in [2,5].
          - ranks: int, Number of ranks \in [2,5].
          - players: int, Number of players \in [2,5].
          - hand_size: int, Hand size \in [4,5].
          - max_information_tokens: int, Number of information tokens (>=0).
          - max_life_tokens: int, Number of life tokens (>=1).
          - observation_type: int.
            0: Minimal observation.
            1: First-order common knowledge observation.
          - seed: int, Random seed.
          - random_start_player: bool, Random start player.
    """
```






# Encodings
## Game State Encoding
Encoded State Vector that is used by RL Agent Networks comprises the following components:

- EncodedHands: 

Enocded cards in all other player's hands (excluding our unknown hand),
and whether the hand is missing a card for all players (when deck is empty.)
Each card in a hand is encoded with a one-hot representation using
<num_colors> * <num_ranks> bits (25 bits in a standard game) per card.

- 

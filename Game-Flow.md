- Run_experiment:
-- run_one_training_iteration(agent, environment, obs_stacker, iteration,training_steps):
number_steps, sum_returns, num_episodes = run_one_phase(agent, environment, obs_stacker, training_steps, statistics,'train'):
episode_length, episode_return = run_one_episode(agent, environment, obs_stacker):
obs_stacker.reset()
observations = env.reset()
Current_player, legal_moves, observation_vector = (parse_observations(observations, environment.num_moves(), obs_stacker)))
action = agent.begin_episode(current_player, legal_moves, observation_vector)
Is_done = False
Total_reward = 0
Step_number = 0
Has_played = {current_player}
Reward_since_last_action = np.zeros(env.players)
# Main Gaming Loop
while not is_done: 
observations, reward, is_done, _ = environment.step(action.item())
modified_reward = max(reward, 0) if LENIENT_SCORE else reward 
total_reward += modified_reward
reward_since_last_action += modified_reward
step_number += 1
if is_done:
Break
current_player, legal_moves, observation_vector = (parse_observations(observations,environment.num_moves(), obs_stacker))
if current_player in has_played:
action = agent.step(reward_since_last_action[current_player],current_player, legal_moves, observation_vector)
Else:
# Each player begins the episode on their first turn (which may not be # the first move of the game).
action = agent.begin_episode(current_player, legal_moves,observation_vector)
has_played.add(current_player)
# Reset this player's reward accumulator.
reward_since_last_action[current_player] = 0
agent.end_episode(reward_since_last_action)

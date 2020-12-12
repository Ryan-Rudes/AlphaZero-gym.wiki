## Example

The below code sample simulates a game of chess with AlphaZero-style state-action representations:
```python
# Instantiate the environment
env = Chess()

# Reset the environment
state = env.reset()

# AlphaZero state representation shape for Chess
print (state.shape)
>> (8, 8, 119)

# Generate a random policy
p = np.random.random(size = (8, 8, 73))
# Normalize the policy
p = (p - p.min()) / (p.max() - p.min())

# Simulate a game
while not env.terminal:
  state, reward, terminal, info = env.step(p)
  env.render() # defaults to mode = 'human'
  
# Printout to demonstrate the output of the env.step() function
print(state, reward, terminal, info)

>> [[[0. 0. 0. ... 1. 1. 9.]
     [0. 1. 0. ... 1. 1. 9.]
     [0. 0. 1. ... 1. 1. 9.]
  
    ...
  
     [0. 0. 0. ... 1. 1. 9.]
     [0. 0. 0. ... 1. 1. 9.]
     [0. 0. 0. ... 1. 1. 9.]]] 0 True {'last_move': chess.Move.from_uci('c4a4'), 'turn': False}
     
# Close the environment and the display window
env.close()
```
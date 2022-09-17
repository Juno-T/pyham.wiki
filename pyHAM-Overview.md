**pyHAM** is a python implementation of Hierarchies of Abstract Machine, HAM, first introduced by [Parr and Russell (1997)](https://proceedings.neurips.cc/paper/1997/file/5ca3e9b122f61f8f06494c97b1afccf3-Paper.pdf). The goal of this implementation is to make it easy for both researchers and practitioners to start developing reinforcement learning algorithm using HAM. Due to its simplicity for starting and integrating with other RL library, I hope that HAM and Hierarchical Reinforcement Learning (HRL) would receive more attention from the community.

pyHAM consists of two major parts, the [[core HAM]] and the [[RL library integration]].

## Quick start
In this example, a HAM consisted of one machine and one choicepoint to control CartPole environment is shown. The HAM is simply executing the selected action twice.

### Designing HAM
``` python
from pyham import HAM
from gym import spaces

# initializing HAM
myham = HAM(representation="onehot")

# defining choicepoint
my_choice_point = myham.choicepoint("my_binary_choicepoint", spaces.Discrete(2), discount=0.9)

# define and register machine
def infinite_loop_machine(ham: HAM):
  while ham.is_alive:
      action = ham.CALL_choice(my_choice_point)
      ham.CALL_action(action)
      ham.CALL_action(action)
```

### Creating Wrapped HAM (induced MDP *H•M* in the original paper)

```python
from pyham.wrappers.helpers import create_concat_joint_state_env

original_env = gym.make('CartPole-v1')

kwargs = {
  "initial_machine": infinite_loop_machine,
  "initial_args": [],
  "np_pad_config": {"constant_values": 0},
  "machine_stack_cap": 1,
  "eval": False,
  "will_render": False,
}

wrapped_env = create_concat_joint_state_env(ham, 
                                            original_env,
                                            **kwargs)
```
### Running wrapped env
Now you can use `wrapped_env` as if it's a `gym.Env`, i.e. through `reset`, `step` and `render` apis.
Few caveats:
* There may be multiple frames in each action execution.
* Apis for wrapped env of multi-choicepoints HAM will be according to rllib's `MultiAgentEnv` instead of `gym.Env`.

The second major part of pyHAM is **RL library integration**. It makes your life easier by providing integration between HAM you designed and popular RL algorithm python libraries. Currently only two libraries, [ stable-baselines3 ](https://github.com/DLR-RM/stable-baselines3) and [ ray's rllib ](https://github.com/ray-project/ray/tree/master/rllib) were tested. However, because `gym.Env` and rllib's `MultiAgentEnv` are used, it will take little effort to make your HAM work with other RL libraries.

## Wrappers (induced MDP H•M in the original paper)
According to the original paper, the idea is that we can create an induced MDP with the states being the [`JointState`](https://github.com/Juno-T/pyham/blob/master/pyham/utils/units.py) between the environment's state and machine state at the choice point. As shown in the usage section of [[Core HAM]], you can see that HAM operates almost as a `gym.Env`. In fact, those are already an induced MDP but we are going to make it easier with wrappers.

For a HAM with only one choicepoint, we could wrap it into `gym.Env` directly using [SingleChoiceTypeEnv wrapper](#SingleChoiceTypeEnv-wrapper). However, if we have more than one choicepoint, you might want to use different polices for each choicepoint, so we frame multi-choicepoint HAM as a multi-agent problem. In this case, HAM can be wrapped using [MultiChoiceTypeEnv wrapper](#MultiChoiceTypeEnv-wrapper).

To make it even easier, you can use unified wrapper helpers which will return you either `SingleChoiceTypeEnv` or `MultiChoiceTypeEnv` dynamically. Currently there is only one that will process `JointState` with `np.concatenate`. The function is called [`create_concat_joint_state_env`](https://github.com/Juno-T/pyham/blob/master/pyham/wrappers/helpers.py). See its docstring for more details.

### SingleChoiceTypeEnv wrapper
[SingleChoiceTypeEnv](https://github.com/Juno-T/pyham/blob/master/pyham/wrappers/single_choice.py)

### MultiChoiceTypeEnv wrapper
[MultiChoiceTypeEnv](https://github.com/Juno-T/pyham/blob/master/pyham/wrappers/multi_choice.py)

(🚧 Documentation in-progress)
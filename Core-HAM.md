Core HAM is the abstract machine itself which needs to be implemented by the designer. It can be used directly without any wrapper but will be inconvenient to use together with existing RL libraries. To use HAM with wrappers, see [[RL library integration]].

This guide will provide higher level understanding of the `pyham` library. The details of each apis can further be found in the docstrings. A few working examples are also provided in the [examples](https://github.com/Juno-T/pyham/tree/master/examples).

## APIs summary
A quick look at the available apis.  
### Machine level apis  
- Special states
  - `ham.CALL()`
  - `ham.CALL_action()`
  - `ham.CALL_choice()`
- Special properties
  - `ham.is_alive`
  - `ham.current_observation`

### User apis  
- HAM properties
  - `myham.action_executor`
  - `myham.machine_count` (read-only)
  - `myham.set_observation()`
  - `myham.set_eval()`
- HAM design
  - `myham.choicepoint()`
  - `@myham.machine`
  - `@myham.machine_with_repr()`
- HAM control
  - `myham.episodic_reset()`
  - `myham.start()`
  - `myham.step()`
  - `myham.terminate()`

## Designing HAM
There are 3 steps to construct a HAM
### 1. initializing HAM:  
To start implementing HAM, a [`pyham.HAM`](https://github.com/Juno-T/pyham/blob/master/pyham/ham.py#L13) object must first be initialized with 3 optional arguments. By naming convention, avoid naming your object `ham`. The explanation is in the end of the third step.
``` python
ham = pyham.HAM()        # not recommended
myham = pyham.HAM()   # good
```

### 2. Defining choicepoints:  
Choicepoint(s) must be defined **before** the machine(s) definition using [`HAM.choicepoint`](https://github.com/Juno-T/pyham/blob/master/pyham/ham.py#L193). Each choicepoint has its own action space and reward discount value (which technically isn't needed and can be set to `1.0`). It also has reward discount correction mechanic to work around `ray.rllib` discount calculation. In `ray.rllib`, "steps" are being counted globally meaning that the reward will continue to be discounted by the learning algorithm even if it's not responsible for the current choicepoint. You can supply `discount_correction=1/discount` where `discount` being rl algorithm's discount value.

### 3. Registering machines:  
Registering machines is simple! You can define machines using python's function definition. To register a machine, simply use `myham.machine` decorator (or `myham.machine_with_repr(representation)` to manually set and override the machine's representation). 

There are a few rules to follow:
1. **The first argument of the function must be `ham: pyham.HAM`.** By naming convention, `ham` is used for the name of the first argument. This first argument allows you to call special states including `ham.CALL()`, `ham.CALL_action()` and `ham.CALL_choice()`. You will have access to special property such as `ham.is_alive` and `ham.current_observation`. 
2. **Do not use `while True:` and use `while ham.is_alive:` instead.**
3. **Do not call apis other than machine level apis.** You are allow to use `ham.CALL()`, `ham.CALL_action()`, `ham.CALL_choice()`, `ham.is_alive` and `ham.current_observation`. Method other than these such as `myham.start()` must not be use inside a machine.  
⚠️ If you follow naming convention, you will never see something like `myham.CALL()` or `ham.start()`.

There are many examples, you can find them in `*/machines.py` inside [examples folder](https://github.com/Juno-T/pyham/tree/master/examples).

## Usage
You can use HAM through *HAM control APIs*.  
Snippet below is an example of running HAM for 1 episode. This will be the general recipe if you don't use wrappers.
```python

    env = gym.make("CartPole-v1")
    initial_obsv = env.reset()

    myham.episodic_reset(initial_obsv)
    joint_state, reward, done, info = myham.start(your_initial_machine)    # put in the function you have registered.

    cur_cp_name = info["next_choicepoint_name"]
    cur_joint_state = joint_state[cur_cp_name]
    cur_discounted_reward = reward[cur_cp_name]
    
    while not done and myham.is_alive:
        cur_obsv = cur_joint_state.s
        cur_machine_reprs = cur_joint_state.m
        choice = YOUR_CHOICE_SELECTOR(cur_cp_name, cur_obsv, cur_machine_reprs)

        joint_state, rewards, done, info = myham.step(choice)
        cur_cp_name = info["next_choicepoint_name"]
        cur_joint_state = joint_state[cur_cp_name]
        cur_discounted_reward = reward[cur_cp_name]

        if you_want_to_force_termination:
            self.myham.terminate()
            break

    cumulative_reward = info["cumulative_reward"]
```
It's almost similar to `gym.Env` api but there are a few differences:
1. Instead of just env.reset(), HAM needs two methods, `episodic_reset()` and `start()`.
2. The 4 items tuple is quite diffent. See [docstring](https://github.com/Juno-T/pyham/blob/master/pyham/ham.py#L333) for more details.
3. Termination condition now depend on both environment's termination and HAM's termination.

You can instead use wrappers to make your life easier. You will need to supply the environment, joint_state processor and a few things to the wrapper. See [[RL library integration]].
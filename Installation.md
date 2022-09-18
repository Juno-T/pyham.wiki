The installation is pretty straight-forward. Just clone the repo, add current path to `$PYTHONPATH` and install the requirements.  
For [[Core HAM]], you will only need to install `requirements.txt`. If you want to use [[RL library integration]] or run [examples](https://github.com/Juno-T/pyham/tree/master/examples), you need to install `examples/requirements.txt` as well. 

You might want to use [python's virtual environment](https://docs.python.org/3/library/venv.html).

```shell
git clone https://github.com/Juno-T/pyham.git
export PYTHONPATH=$PWD:$PYTHONPATH
cd pyham
pip install -r requirements.txt             # requirements for core ham
pip install -r examples/requirements.txt    # requirements for RL library integration & running examples
```
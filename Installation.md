Most dependencies to the `stung` Python library is handled by `pyproject.toml`. It is recommended that you work in either in a virtual environment or a conda environment. Here we demonstrate how to use `uv` to install the library. You can obtain `uv` following instructions from [here](https://docs.astral.sh/uv/getting-started/installation/).

```
$ git clone https://github.com/haydenji0731/stung.git
$ cd stung
$ uv sync
$ source .venv/bin/activate
```

Additionally, you **MUST** install `pa-bin` program separately, following instructions available [here](https://github.com/RagnarGrootKoerkamp/astar-pairwise-aligner#command-line-application).

To check that everything is installed fine:

```
$ pa-bin --help # should see the pa-bin help message
$ python -c "from stung import bumble, stung, utils, hive; print('stung ok')" # should print "stung ok"
```
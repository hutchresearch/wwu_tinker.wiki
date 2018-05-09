Currently the API is only supported with Python.

# Installation

### Install directly from GitHub

`pip install git+https://github.com/hutchresearch/wwu_tinker`

### PyPi Installation

wwu_tinker is registered on <a href="https://pypi.org/project/wwu-tinker/" target="_blank">PyPi</a>

`pip install wwu_tinker`

***

# Overview

The process to setup and run an experiment to tune your hyperparameters with wwu_tinker is designed to be simple and straight forward

* **Create an Experiment**: Create an experiment object assigned to a variable.
* **Add Variables**: Add the specific hyperparameters you are trying to tune.
* **Submit Experiment**: Submit the experiment to wwu_tinker, the API will return a unique experiment ID.
* **Get Configuration**: Fetch a configuration from the server to run against your model.
* **Train with New Configuration**: Train your model with the latest configurations.
* **Report the Loss**: Send your loss results back to the wwu_tinker server.
* **Repeatedly Get Configurations, Train, and Report Loss**: This cycle is repeated to continually generate configuration options.
* **Get Best Configuration**: Finally, get the hyperparameters that evaluated to the best results.

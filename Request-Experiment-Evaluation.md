Using the `next_configuration` option will request the next configuration for evaluation from the server.

It requires an integer as an input denoting the number of configurations to be retrieved.

This will return a (JSON) Dictionary of hyperparameter values for all variables in the experiment.

Below is a example using a simple cost function that was used to optimize.

```python
def cost_function(x,y):
    return x*x+y*y

for i in range(1, 10):
    config = test_experiment.next_configuration()
    result = cost_function(config['x'],config['y'])
    print (result)
    config.report_loss(result)
```

### Requesting Evaluation History and Best Evaluation

You can request your evaluation history or get your best evaluation.  The following example displays both.

```python
history = experiment_copy.get_evaluation_history()
print(history)
print(test_experiment.get_best_evaluation())
```


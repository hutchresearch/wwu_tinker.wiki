### Requesting Evaluation History and Best Evaluation

You can request your evaluation history or get your best evaluation.  The following example displays both.

The best evaluation is based on the loss reported from the `report_loss` function.

```python
history = experiment_copy.get_evaluation_history()
print(history)
print(test_experiment.get_best_evaluation())
```
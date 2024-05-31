## getDuties()

### Description

This method retrieves the list of all duties defined in the policies.

### Return Value

- `Promise<RuleDuty[]>`: A promise that resolves with an array of `RuleDuty` objects representing the duties defined in the policies.

### Functionality

The `getDuties` method explores all policies loaded in the evaluator and collects the instances of `RuleDuty` present. These instances represent the duties or obligations to be fulfilled according to the policies.

The exploration process uses the `explore` method of the Policy Evaluator, with a specific option to select all instances of `RuleDuty`.

Once the `RuleDuty` instances are collected, the `getDuties` method returns an array containing these instances.

### Usage Example

```javascript
it(`Should retrieve all duties defined in the policies`, async function () {
  const json = {
    // ... (policy definition)
  };

  const policy = instanciator.genPolicyFrom(json);
  if (policy) {
    evaluator.setPolicy(policy);
    const duties = await evaluator.getDuties();
    console.log('Defined duties:', duties);
    // Prints the RuleDuty instances defined in the policies
  }
});
```

In this example, we first load a policy into the evaluator. Then, we call the `getDuties` method to retrieve an array containing all instances of `RuleDuty` defined in the policies. These instances represent the duties or obligations to be fulfilled according to the defined rules.

[See more about this example](https://github.com/Prometheus-X-association/odrl-manager/blob/develop/src/tests/obligations.test.ts)

You can then process this array according to your needs, for example, to verify if the duties are fulfilled or to display information about these duties.
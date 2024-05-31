## getEmittedDuties(assigner: string)

### Description

This method retrieves the list of duties emitted (assigned) by a specific party (assigner) according to the defined policies.

### Parameters

- `assigner` (string): A string representing the unique identifier (`uid`) of the party who emitted (assigned) the duties.

### Return Value

- `Promise<RuleDuty[]>`: A promise that resolves with an array of `RuleDuty` objects representing the duties emitted by the specified party.

### Functionality

The `getEmittedDuties` method explores the policies loaded in the Policy Evaluator and collects the instances of `RuleDuty` that have the specified `assigner` as the party who emitted (assigned) the duty.

The exploration process uses the `explore` method of the Policy Evaluator, with a specific option to filter the `RuleDuty` instances based on the `assigner` property.

Once the relevant `RuleDuty` instances are collected, the `getEmittedDuties` method returns an array containing these instances.

### Usage Example

```javascript
it(`Should retrieve emitted duties for a specific assigner`, async function () {
  const json = {
    // ... (policy definition)
  };

  const policy = instanciator.genPolicyFrom(json);
  if (policy) {
    evaluator.setPolicy(policy);
    const emittedDuties = await evaluator.getEmittedDuties('assigner-1');
    console.log('Emitted duties for "assigner-1":', emittedDuties);
    // Prints the RuleDuty instances emitted by the party with uid 'assigner-1'
  }
});
```

In this example, we first load a policy into the evaluator. Then we call the `getEmittedDuties` method with the unique identifier (`uid`) of the party for which we want to retrieve the emitted duties. The method returns an array containing the `RuleDuty` instances emitted (assigned) by the specified party.

[See more about this example](https://github.com/Prometheus-X-association/odrl-manager/blob/develop/src/tests/obligations.test.ts)

You can then process this array according to your needs, for example, to verify if the emitted duties have been fulfilled or to display information about these duties.
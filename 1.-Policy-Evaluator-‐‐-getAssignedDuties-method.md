## getAssignedDuties(assignee: string)

### Description

This method retrieves the list of duties assigned to a specific party (assignee) according to the defined policies.

### Parameters

- `assignee` (string): A string representing the unique identifier (`uid`) of the party to whom the duties are assigned.

### Return Value

- `Promise<RuleDuty[]>`: A promise that resolves with an array of `RuleDuty` objects representing the duties assigned to the specified party.

### Functionality

The `getAssignedDuties` method explores the policies loaded in the Policy Evaluator and collects the instances of `RuleDuty` that have the specified `assignee` as the assigned party.

The exploration process uses the `explore` method of the Policy Evaluator, with a specific option to filter the `RuleDuty` instances based on the `assignee` property.

Once the relevant `RuleDuty` instances are collected, the `getAssignedDuties` method returns an array containing these instances.

### Usage Example

```javascript
it(`Should retrieve assigned duties for a specific assignee`, async function () {
  const json = {
    // ... (policy definition)
  };

  const policy = instanciator.genPolicyFrom(json);
  if (policy) {
    evaluator.setPolicy(policy);
    const assignedDuties = await evaluator.getAssignedDuties('assignee-1');
    console.log('Assigned duties for "assignee-1":', assignedDuties);
    // Prints the RuleDuty instances assigned to the party with uid 'assignee-1'
  }
});
```

In this example, we first load a policy into the evaluator. Then, we call the `getAssignedDuties` method with the unique identifier (`uid`) of the party for whom we want to retrieve the assigned duties. The method returns an array containing the `RuleDuty` instances assigned to the specified party.

[See more about this example](https://github.com/Prometheus-X-association/odrl-manager/blob/develop/src/tests/obligations.test.ts)

You can then process this array according to your needs, for example, to verify if the assigned duties are fulfilled or to display information about these duties.
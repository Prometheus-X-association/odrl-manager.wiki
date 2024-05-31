## fulfillDuties(assignee: string, defaultResult: boolean = false)

### Description

This method evaluates if the duties assigned to a specific party (assignee) are fulfilled according to the defined policies.

### Parameters

- `assignee` (string): A string representing the unique identifier (`uid`) of the party whose assigned duties are to be evaluated.
- `defaultResult` (boolean, optional, default = false): The default result to return if no duties are found for the specified assignee.

### Return Value

- `Promise<boolean>`: A promise that resolves with a boolean indicating whether the duties assigned to the specified party are fulfilled or not.

### Functionality

The `fulfillDuties` method performs the following steps:

1. Sets the `assignee` as an option in the Policy Data Fetcher, which allows the fetcher to retrieve data specific to the assignee.
2. Explores the policies loaded in the Policy Evaluator and collects the instances of `RuleDuty` assigned to the specified `assignee`.
3. Evaluates each collected `RuleDuty` instance by calling its `evaluate` method.
4. Returns a boolean indicating whether all the evaluated duties are fulfilled or not.

If no duties are found for the specified `assignee`, the method returns the `defaultResult` value.

### Usage Example

```javascript
class Fetcher extends PolicyDataFetcher {
  constructor() {
    super();
  }
  // Overriding
  protected async getPayAmount(): Promise<number> {
    switch (this.options.assignee) {
      case 'assignee-1':
        return 500;
      case 'assignee-2':
        return 10;
      default:
        return 0;
    }
  }
}
const fetcher = new Fetcher();

//...

it(`Should evaluate if duties are fulfilled for a specific assignee`, async function () {
  const json = {
    // ... (policy definition)
  };

  const policy = instanciator.genPolicyFrom(json);
  if (policy) {
    evaluator.setPolicy(policy);
    const dutiesFulfilled = await evaluator.fulfillDuties('assignee-1');
    console.log('Duties fulfilled for "assignee-1":', dutiesFulfilled);
    // Prints true if all duties assigned to the party with uid 'assignee-1' are fulfilled, false otherwise
  }
});
```

In this example, we first load a policy into the evaluator. Then, we call the `fulfillDuties` method with the unique identifier (`uid`) of the party whose assigned duties we want to evaluate. The method returns a boolean indicating whether all the duties assigned to the specified party are fulfilled or not.

[See more about this example](https://github.com/Prometheus-X-association/odrl-manager/blob/develop/src/tests/obligations.test.ts)

You can use this result to take appropriate actions based on whether the duties are fulfilled or not, such as granting or revoking access to certain resources, or enforcing consequences or remedies defined in the policies.
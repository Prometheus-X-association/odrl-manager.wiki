## evalAgreementForAssignee(assignee?: string, defaultResult: boolean = false)

### Description

This method evaluates if the agreement (set of duties) is fulfilled by a specific party (assignee) according to the defined policies.

### Parameters

- `assignee` (string, optional): A string representing the unique identifier (`uid`) of the party whose agreement fulfillment is to be evaluated. If not provided, the assignee will be taken from the first PolicyAgreement in the loaded policies.
- `defaultResult` (boolean, optional, default = false): The default result to return if no duties or agreements are found for the specified assignee.

### Return Value

- `Promise<boolean>`: A promise that resolves with a boolean indicating if the agreement is fulfilled or not by the specified party.

### Functionality

The `evalAgreementForAssignee` method performs the following steps:

1. If no `assignee` is provided, it attempts to retrieve the assignee from the first `PolicyAgreement` in the loaded policies.
2. Sets the `assignee` as an option in the Policy Data Fetcher, which allows the fetcher to retrieve data specific to the assignee.
3. Explores the policies loaded in the Policy Evaluator and collects the instances of `RuleDuty` that are directly associated with the top-level policies (i.e., not nested within other rules).
4. Filters out any `RuleDuty` instances that have an assigned party (`assignee`) specified, as these duties are evaluated separately.
5. Evaluates each collected `RuleDuty` instance by calling its `evaluate` method.
6. Returns a boolean indicating if all the evaluated duties (representing the agreement) are fulfilled or not.

If no duties or agreements are found for the specified `assignee`, the method returns the `defaultResult` value.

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

it(`Should evaluate if the agreement is fulfilled for a specific assignee`, async function () {
  const json = {
    // ... (policy definition)
  };

  const policy = instanciator.genPolicyFrom(json);
  if (policy) {
    evaluator.setPolicy(policy, fetcher);
    const agreementFulfilled = await evaluator.evalAgreementForAssignee('assignee-123');
    console.log('Agreement fulfilled for "assignee-1":', agreementFulfilled);
    // Prints true if the agreement (set of duties) is fulfilled by the party with uid 'assignee-123', false otherwise
  }
});
```

In this example, we first load a policy into the evaluator. Then, we call the `evalAgreementForAssignee` method with the unique identifier (`uid`) of the party whose agreement fulfillment we want to evaluate. The method returns a boolean indicating if the agreement (set of duties) is fulfilled or not by the specified party.

[See more about this example](https://github.com/Prometheus-X-association/odrl-manager/blob/develop/src/tests/obligations.test.ts)

You can use this result to take appropriate actions based on whether the agreement is fulfilled or not, such as granting or revoking access to certain resources, or enforcing consequences or remedies defined in the policies.
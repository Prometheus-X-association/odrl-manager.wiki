## getPerformableActions(target: string)

### Description

This method retrieves a list of performable actions on a specified target by evaluating the permission and prohibition rules defined in the policies.

### Parameters

- `target` (string): A string representing the unique identifier (`uid`) of the target for which the performable actions are to be retrieved.

### Return Value

- `Promise<string[]>`: A promise that resolves with an array of strings representing the performable actions on the specified target.


### Functionality

The Policy Evaluator's 'getPerformableActions' method is to analyze policies and determine which actions are performable on a specific target. Here's an overview of the steps involved:

**Policy Exploration**

The evaluation process begins by exploring all policies associated with the target. This involves identifying the relevant assets and their corresponding rules, which can be either permissions or prohibitions.

**Action Identification**

For each asset, the associated rule is analyzed to extract the specific action being permitted or prohibited. These actions are then grouped by their type, such as "read" or "write".

**Constraint Evaluation**

The Policy Evaluator then evaluates the constraints associated with each action type. This involves checking whether the conditions specified in the policy are met.

**Action Performability**

If all constraints are met, the action is considered performable. The Policy Evaluator aggregates the results of these evaluations to determine which action types are performable on the target.

**Result Filtering**

Finally, the Policy Evaluator filters the performable action types to provide a concise list of actions that can be taken on the target.

By following these steps, the Policy Evaluator provides an assessment of which actions are allowed or prohibited on a specific target, based on the policies in place.


### Usage Example

Let's consider the following test case:

```javascript
it(`Should retrieve performable actions on a specific target`, async function () {
  const json = {
    '@context': 'http://www.w3.org/ns/odrl/2/',
    '@type': 'Set',
    permission: [
      {
        action: 'use',
        target: 'http://offering-target',
      },
      {
        action: 'read',
        target: 'http://contract-target',
      },
      {
        action: 'write',
        target: 'http://contract-target',
      },
    ],
    prohibition: [
      {
        action: 'read',
        target: 'http://contract-target',
      },
    ],
  };

  const policy = instanciator.genPolicyFrom(json);
  if (policy) {
    evaluator.setPolicy(policy);
    const actions = await evaluator.getPerformableActions('http://contract-target');
    console.log('Performable actions:', actions); // ['write']
  }
});
```

In this example, we have a policy with the following rules:

- Permission to use the resource `http://offering-target`
- Permission to read the resource `http://contract-target`
- Permission to write to the resource `http://contract-target`
- Prohibition to read the resource `http://contract-target`

When calling `getPerformableActions('http://contract-target')`, the method evaluates all rules related to this target. Given that there is a prohibition to read this resource, the `read` action will not be included in the result array. However, since there is a permission to write to this resource and no prohibition rule opposes it, the `write` action will be included.

Consequently, the result of `getPerformableActions('http://contract-target')` will be the array `['write']`.

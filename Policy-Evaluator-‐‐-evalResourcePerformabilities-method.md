## evalResourcePerformabilities(json: any, defaultResult: boolean = false)

### Description

This method evaluates if the resources listed in a set of policies are exploitable or not, based on the reference policy stored in the PolicyEvaluator.

### Parameters

- `json` (any): A JSON representation of the policies to be evaluated.
- `defaultResult` (boolean, optional, default = false): The default result to return if no resources are found.

### Return Value

- `Promise<boolean>`: A promise that resolves with a boolean indicating whether the resources are exploitable or not.

### Functionality

The `evalResourcePerformabilities` method follows these steps:

1. Instantiation of a `PolicyInstanciator` object to generate a policy from the provided JSON containing the set of policy to be evaluated.
2. Creation of a new `PolicyEvaluator` object, for the set of policy to be evaluated.
3. Assignment of the generated policy to the Policy Evaluator.
4. Exploration of the resources (targets) present in the set of policies.
5. For each target, the possibility of performing the actions specified in the associated rules from **the set of policies**, is evaluated within the context of **the reference policy**. Note that the method only considers the actions and targets in the policy being evaluated, and the type of rule (permission, prohibition, etc.) does not imply anything here.
6. Return of a boolean indicating whether all actions are performable on their respective targets in the reference policy.

### Usage Example

```javascript
it(`Should confirm the exploitability of resources listed in a policy set.`, async function () {
  const referencePolicy = {
    '@context': 'http://www.w3.org/ns/odrl/2/',
    '@type': 'Set',
    permission: [
      {
        action: 'use',
        target: 'http://contract-target',
      },
      {
        action: 'read',
        target: 'http://contract-target/video',
      },
      {
        action: 'write',
        target: 'http://contract-target/cloud',
      },
    ],
    prohibition: [
      {
        action: 'use',
        target: 'http://contract-target',
      },
    ],
  };

  const policy = instanciator.genPolicyFrom(referencePolicy);
  expect(policy).to.not.be.null;
  expect(policy).to.not.be.undefined;
  policy?.debug();
  const valid = await policy?.validate();
  expect(valid).to.equal(true);
  if (policy) {
    evaluator.setPolicy(policy);
    const resourcesPolicy = {
      '@context': 'http://www.w3.org/ns/odrl/2/',
      '@type': 'Set',
      permission: [
        {
          action: 'use',
          target: 'http://contract-target',
        },
        {
          action: 'read',
          target: 'http://contract-target/video',
        },
        {
          action: 'write',
          target: 'http://contract-target/cloud',
        },
      ],
    };
    const isAccessible =
      await evaluator.evalResourcePerformabilities(resourcesPolicy);
    expect(isAccessible).to.equal(false);
  }
});
```

In this example, we have a **reference policy** with the following rules:

* Permission to use the resource `http://contract-target`
* Permission to read the resource `http://contract-target/video`
* Permission to write to the resource `http://contract-target/cloud`
* Prohibition to use the resource `http://contract-target`

When calling `evalResourcePerformabilities(json)`, the method evaluates all rules related to these resources. Given that there is a prohibition to use the resource `http://contract-target`, the `use` action will not be considered performable, even though there is a permission to use it.

Consequently, the result of `evalResourcePerformabilities(json)` will be `false`, as at least one action is not performable on its corresponding resource.

**Reminder:** This method provides an overview of the performability of actions on the resources specified in a set of policies, in the context of a reference policy.
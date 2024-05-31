## Policy Management

The `PolicyEvaluator` class provides several methods for managing the policies that it evaluates. These methods allow you to add, remove, and inspect policies, as well as associate them with data fetchers.

### cleanPolicies()

**Description**: This method resets the list of policies managed by the evaluator, effectively removing all previously loaded policies.

**Parameters**: None

**Return Value**: None

**Usage**:

```javascript
evaluator.cleanPolicies();
```

### addPolicy(policy: Policy, fetcher?: PolicyDataFetcher)

**Description**: This method adds a policy to the list of policies managed by the evaluator. It takes an optional `PolicyDataFetcher` instance that can be associated with the policy.

**Parameters**:
- `policy` (Policy): The policy instance to be added.
- `fetcher` (PolicyDataFetcher, optional): An instance of a `PolicyDataFetcher` to associate with the policy.

**Return Value**: None

**Usage**:

```javascript
const policy = instanciator.genPolicyFrom(policyJSON);
const fetcher = new MyPolicyDataFetcher();
evaluator.addPolicy(policy, fetcher);
```

After calling `addPolicy()`, the evaluator will include the provided policy in its evaluations. If a `PolicyDataFetcher` is provided, it will be used to fetch data specific to that policy.

### setPolicy(policy: Policy, fetcher?: PolicyDataFetcher)

**Description**: This method replaces the list of policies managed by the evaluator with a single given policy. It takes an optional `PolicyDataFetcher` instance that can be associated with the policy.

**Parameters**:
- `policy` (Policy): The policy instance to be set.
- `fetcher` (PolicyDataFetcher, optional): An instance of a `PolicyDataFetcher` to associate with the policy.

**Return Value**: None

**Usage**:

```javascript
const policy = instanciator.genPolicyFrom(policyJSON);
const fetcher = new MyPolicyDataFetcher();
evaluator.setPolicy(policy, fetcher);
```

After calling `setPolicy()`, the evaluator will have only the provided policy loaded, and any subsequent evaluation will be based on that unique policy. If a `PolicyDataFetcher` is provided, it will be used to fetch data specific to that policy.

### logPolicies()

**Description**: This method logs the details of the policies currently managed by the evaluator to the console.

**Parameters**: None

**Return Value**: None

**Usage**:

```javascript
evaluator.logPolicies();
```

Calling `logPolicies()` will output the details of the loaded policies to the console, providing a way to inspect their contents and structure.

These methods allow you to manage the policies that the `PolicyEvaluator` evaluates, including adding new policies, replacing the current set of policies, and inspecting the loaded policies. The `addPolicy()` and `setPolicy()` methods also enable you to associate specific `PolicyDataFetcher` instances with the policies, allowing for custom data fetching and processing.
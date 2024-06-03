# ODRL-Manager Library -- _From develop branch_

`odrl-manager` is a JavaScript library to allow the management of access and usage policies for digital resources based on the ODRL (Open Digital Rights Language) standard. ODRL is a policy model use to describe permissions, prohibitions, and obligations related to the use of digital resources.

## Key Goals

- **JSON ODRL Policy Interpretation**: Implementation of an engine capable of interpreting ODRL policies in JSON format to determine the rights associated with a digital resource.
- **JSON Policy Validation**: Feature enabling the validation of ODRL policies in JSON format against the official specification.

## Why Use ODRL-Manager?

`odrl-manager` provides a practical JavaScript implementation for managing access and usage policies for digital resources in accordance with the ODRL standard. This allows developers of JavaScript and/or TypeScript online services or applications to control access and usage permissions for resources based on the rules defined in ODRL policies.

This library can be useful in contexts such as:

- **Access Control**: Manage access and usage rights for digital resources such as documents, media, and services.
- **Regulatory Compliance**: Define and enforce access and usage policies to comply with regulations and/or user obligations.
- **Policy Validation**: Validate ODRL policies against the official specification to ensure they are correctly defined and compliant.
- **Policy Management**: Programmatically create, validate, and manipulate ODRL policy instances to dynamically manage access and usage rights.

## Key Features

- **Instantiation of ODRL policies** from JSON representations
- **Validation of ODRL policies** to ensure compliance with the standard
- **Evaluation of authorizations** to determine if a specific action (read, write, use, etc.) is allowed or not on a target resource
- **Fetching of Data Context** to evaluate authorizations based on the specific context.
- **Management of multiple ODRL policies** simultaneously
- **Debugging of Policies** by displaying a hierarchical object with key-value pairs in a more human-readable way.

## Evaluation Functions

The `PolicyEvaluator` class in the `odrl-manager` library provides the following evaluation functions:

1.a **[getPerformableActions(target)](https://github.com/Prometheus-X-association/odrl-manager/wiki/1.-Policy-Evaluator-%E2%80%90%E2%80%90-getPerformableActions--method)**: Returns a list of permitted (performable) actions on a given target. It takes the target URL as a parameter and returns an array of strings representing the permitted actions.

1.b **[listLeftOperandsFor(target)](https://github.com/Prometheus-X-association/odrl-manager/wiki/1.-Policy-Evaluator-%E2%80%90%E2%80%90-listLeftOperandsFor--method)**: Retrieves the list of leftOperands associated with the specified target. It takes the target URL as a parameter and returns an array of strings representing the leftOperands.

1.c **[isActionPerformable(actionType, target, defaultResult = false)](https://github.com/Prometheus-X-association/odrl-manager/wiki/1.-Policy-Evaluator-%E2%80%90%E2%80%90-isActionPerformable-method)**: Checks if a specific action can be performed on a given target. It takes the action type (`ActionType`), the target URL, and an optional default result (boolean) to return if no corresponding target is found. It returns a boolean indicating whether the action is permitted or not.

1.d **[evalResourcePerformabilities(json, defaultResult = false)](https://github.com/Prometheus-X-association/odrl-manager/wiki/1.-Policy-Evaluator-%E2%80%90%E2%80%90-evalResourcePerformabilities-method)**: Evaluates whether the listed resources within a set of policies are exploitable (accessible). It takes a JSON representation of the policies to be evaluated and an optional default result (boolean) to return if no resources are found. It returns a boolean indicating whether the resources are exploitable or not.

1.e **[getDuties()](https://github.com/Prometheus-X-association/odrl-manager/wiki/1.-Policy-Evaluator-%E2%80%90%E2%80%90-getDuties-method)**: Retrieves all the duties defined in the policies.

1.f **[getAssignedDuties(assignee)](https://github.com/Prometheus-X-association/odrl-manager/wiki/1.-Policy-Evaluator-%E2%80%90%E2%80%90-getAssignedDuties-method)**: Retrieves the duties assigned to a specific assignee.

1.g **[getEmittedDuties(assigner)](https://github.com/Prometheus-X-association/odrl-manager/wiki/1.-Policy-Evaluator-%E2%80%90%E2%80%90-getEmittedDuties-method)**: Retrieves the duties emitted by a specific assigner.

1.h **[fulfillDuties(assignee, defaultResult = false)](https://github.com/Prometheus-X-association/odrl-manager/wiki/1.-Policy-Evaluator-%E2%80%90%E2%80%90-fulfillDuties-method)**: Evaluates whether the duties related to an assignee are fulfilled. It takes the assignee value and an optional default result (boolean) to return if no duties are found. It returns a boolean indicating whether the duties are fulfilled or not.

1.i **[evalAgreementForAssignee(assignee, defaultResult = false)](https://github.com/Prometheus-X-association/odrl-manager/wiki/1.-Policy-Evaluator-%E2%80%90%E2%80%90-evalAgreementForAssignee-method-(Duties-Only))**: Evaluates whether the agreement is fulfilled by the assignee. It takes an optional assignee value and an optional default result (boolean) to return if no duties are found. It returns a boolean indicating whether the agreement is fulfilled or not.

1.j **[cleanPolicies()](https://github.com/Prometheus-X-association/odrl-manager/wiki/1.-Policy-Evaluator-%E2%80%90%E2%80%90-Policy-Management-Methods)**: Resets the list of policies managed by the evaluator.

1.k **[addPolicy(policy, fetcher?)](https://github.com/Prometheus-X-association/odrl-manager/wiki/1.-Policy-Evaluator-%E2%80%90%E2%80%90-Policy-Management-Methods)**: Adds a policy to the list of policies managed by the evaluator. It takes an optional `PolicyDataFetcher` instance to associate with the policy.

1.l **[setPolicy(policy, fetcher?)](https://github.com/Prometheus-X-association/odrl-manager/wiki/1.-Policy-Evaluator-%E2%80%90%E2%80%90-Policy-Management-Methods)**: Replaces the list of policies managed by the evaluator with a single given policy. It takes an optional `PolicyDataFetcher` instance to associate with the policy.

1.m **[logPolicies()](https://github.com/Prometheus-X-association/odrl-manager/wiki/1.-Policy-Evaluator-%E2%80%90%E2%80%90-Policy-Management-Methods)**: Logs the details of the policies currently managed by the evaluator to the console.

## Test Cases

The following test cases are included to ensure the proper functioning of the `odrl-manager` library:

3.a **Validate a policy after parsing it**: Checks if a policy can be successfully validated after being parsed from a JSON representation.

3.b **Validate policy constraints and confirm performability of "read" action**: Verifies that policy constraints are correctly evaluated, and the "read" action can be performed on a specified target using a customized data fetcher.

3.c **Retrieve performable actions on a specific target**: Ensures that the library can retrieve the list of performable actions on a given target.

3.d **Retrieve leftOperands associated with a specific target**: Validates that the library can retrieve the list of leftOperands associated with a specific target.

3.e **Confirm the exploitability of resources listed in a policy set**: Checks if the library can correctly evaluate the exploitability of resources listed in a set of policies.

3.f **Evaluate complementary policies**: Verifies that the library can handle and evaluate multiple complementary policies correctly.

3.g **Confirm resource readability if the request occurs 1 second post-creation**: Ensures that the library can correctly evaluate the readability of a resource based on the request timing relative to its creation date.

3.h **Retrieve assigned RuleDuties for specified assignee**: Confirms that the library can correctly retrieve the list of duties assigned to a specific assignee, ensuring that obligations are appropriately handled and linked to the correct entity.

3.i **Verify assignee's fulfillment of obligations**: Ensures that the library can evaluate whether the obligations assigned to a specific assignee have been fulfilled, validating the completion of required actions.

3.j **Validate policy and confirm performability of "play" action on the specified target**: Verifies that the library can validate a policy and confirm that the "play" action is performable on a specified target, considering any duties that must be fulfilled before the action is allowed.

3.k **Validate a policy 'Agreement'**: Ensures that the library can validate an agreement policy, evaluating the fulfillment of obligations and consequences defined within the policy to determine if the agreement terms are met.


These test cases cover different aspects of policy validation, authorization evaluation, and context handling, ensuring the reliability of the `odrl-manager` library.

## Example Usage

Here's an example of using the `odrl-manager` library:

```javascript
// Instantiate an ODRL policy from JSON
const json = {
  // ODRL policy definition in JSON
};
const policy = instanciator.genPolicyFrom(json);

// Validate the policy
const valid = await policy.validate();

// Evaluate authorizations
evaluator.setPolicy(policy);
const isPerformable = await evaluator.isActionPerformable('read', 'http://target');
const actions = await evaluator.getPerformableActions('http://target');

// Evaluate duties
const duties = await evaluator.getDuties();
const assignedDuties = await evaluator.getAssignedDuties('assignee@example.fr');
const fulfilledDuties = await evaluator.fulfillDuties('assignee@example.fr');
```

## Documentation
This wiki is on a work in progress state

## Contributing

Contributions to `odrl-manager` are welcome! Feel free to open issues to report bugs or propose new features. For code contributions, please submit pull requests from your fork.

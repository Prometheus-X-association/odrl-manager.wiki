# `isActionPerformable(actionType: ActionType, target: string, defaultResult: boolean = false)`

## Description

The `isActionPerformable` method evaluates if a specific action can be performed on a given target based on the loaded policies. It takes into account permission and prohibition rules to determine the performability of the action.

## Parameters

- `actionType` (ActionType): A string representing the type of action to be evaluated (e.g., 'read', 'write', 'use').
- `target` (string): A string representing the unique identifier (`uid`) of the target on which the action is to be performed.
- `defaultResult` (boolean) (optional): A boolean value specifying the default result to return if no corresponding target is found in the policies. The default value is `false`.

## Return Value

- `Promise<boolean>`: A promise that resolves with a boolean value indicating if the specified action is performable on the given target based on the policies.

## Functionality

The primary function of the `isActionPerformable` method is to determine if a given action can be executed on a specific target resource within the context of the loaded policies. It follows these steps:

1. **Policy Exploration**: The method explores all policies associated with the target by invoking the `explore` method of the `PolicyEvaluator` class.

2. **Asset Identification**: During the exploration, the method identifies all `Asset` objects related to the target.

3. **Rule Evaluation**: For each identified `Asset`, the method retrieves the associated parent rule (`RulePermission` or `RuleProhibition`) and evaluates it based on the provided action type.

4. **Permission and Prohibition Handling**: The method handles permission and prohibition rules differently:
   - For permission rules, if the associated ODRL Action includes the specified action, the rule is evaluated, and the result is added to an array.
   - For prohibition rules, if the associated ODRL Action includes the specified action, the rule is evaluated, and the negated result is added to the array.

5. **Result Aggregation**: After evaluating all relevant rules, the method checks if the result array is empty. If it is empty, the `defaultResult` value is returned. Otherwise, the method returns `true` if all results in the array are `true` (all permission rules evaluate to `true`, and all prohibition rules evaluate to `false`), indicating that the action is performable on the target. If any result in the array is `false`, the method returns `false`, indicating that the action is not performable.

This method, allows you to determine if a specific action, such as reading, writing, or using a resource, is allowed or prohibited based on the policies associated with that resource.

## Usage Example

Here's an example of how the `isActionPerformable` method can be used:

```javascript
const actionType = 'read';
const target = 'http://example.com/document';
const isReadable = await evaluator.isActionPerformable(actionType, target);
console.log(`Is ${actionType} action performable on ${target}? ${isReadable}`);
```

If the policies allow the 'read' action on the target `http://example.com/document`, the output would be:

```
Is read action performable on http://example.com/document? true
```

However, if the policies prohibit the 'read' action on the target, the output would be:

```
Is read action performable on http://example.com/document? false
```

As said before, you can also specify a custom default result by providing the `defaultResult` parameter:

```javascript
const isReadable = await evaluator.isActionPerformable(actionType, target, true);
```

In this case, if no policies are found for the target, the method will return `true` as the default result.
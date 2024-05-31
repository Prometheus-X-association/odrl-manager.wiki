### PolicyStateFetcher (This functionality and part of the wiki are in a work in progress state)

The `PolicyStateFetcher` is an abstract class derived from `PolicyFetcher`. It is designed to manage the state of actions related to duties in a policy. Unlike the `PolicyDataFetcher` which retrieves policy-specific data, the `PolicyStateFetcher` focuses on retrieving and updating the state of actions.

#### Key Points

- The `PolicyStateFetcher` class extends the `PolicyFetcher` class.
- It provides a `context` property that returns the custom state functions defined using the `@Custom` decorator.
- The `EntityRegistry` class has a method `getStateFetcherFromPolicy` that retrieves the associated `PolicyStateFetcher` instance for a given policy root UID.
- The `Action` class, which represents an action in a policy, uses the `PolicyStateFetcher` to evaluate the state of the action during the `evaluate` method.

#### Example: PolicyStateFetcher Usage

```javascript
class MyStateFetcher extends PolicyStateFetcher {
  private isActionPerformed: boolean = false;

  @Custom()
  public getActionStatus(): boolean {
    return this.isActionPerformed;
  }
}
```

In this example, `MyStateFetcher` defines `getActionStatus` method to retrieve the state of an action.

To associate an instance of `MyStateFetcher` with a policy during evaluation:

```javascript
// wip, not yet available
```

The `PolicyStateFetcher` provides a way to manage and retrieve the state of actions in a policy, allowing for more dynamic evaluation based on the current state of the actions.

In summary, `PolicyStateFetcher` class provides extensible mechanisms to manage policy state during evaluation. By defining custom methods and associating instances with policies, the Policy Evaluator can make dynamic decisions based on the provided context.
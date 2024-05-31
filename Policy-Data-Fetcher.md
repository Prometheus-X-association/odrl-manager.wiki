#### Policy Data Fetcher

The Policy Data Fetcher is an abstract class that provides a mechanism for retrieving data specific to a given policy. It allows defining custom functions that can be used in policy constraints and rules to evaluate dynamic conditions.

### Features

- Definition of custom methods for retrieving policy-specific data
- Association of custom functions with left operands (leftOperands) in policy constraints
- Data type management for left operands
- Decorator mechanism for marking custom methods
- Ability to override base methods and provide custom implementations

### Usage

To create a custom Policy Data Fetcher:
1. Extend the `PolicyDataFetcher` class 
2. Implement the protected methods corresponding to the left operands you want to support
3. Use the `@Custom()` decorator to mark methods that should be considered custom functions

#### Example 1: Custom Methods and Overriding

```javascript
class Fetcher extends PolicyDataFetcher {
  private absolutePosition: number = 0;
  
  constructor() {
    super();
    this.absolutePosition = 9;
  }
  
  // Custom fetching methods
  @Custom()
  protected async getRole(): Promise<string> {
    return 'admin';
  }
  
  @Custom() 
  protected async getAge(): Promise<number> {
    return 18;
  }
  
  // Overriding base method
  protected async getAbsolutePosition(): Promise<number> {
    return this.absolutePosition;
  }
  
  // Other non-decorated method ...
  protected async getPayAmount(): Promise<number> {
    return 0;
  }
}
```

In this example:
- The `getAbsolutePosition` and getPayAmount methods are overridden to return a specific value
- `getRole` and `getAge` are defined as custom methods using `@Custom()`

#### Example 2: Dynamic Data Based on Request Options

```javascript
class Fetcher extends PolicyDataFetcher {
  constructor() {
    super();
  }
  
  // Overriding base method to provide dynamic data based on request options
  protected async getPayAmount(): Promise<number> {
    switch (this.options.assignee) {
      case 'http://example.com/person:44':
        return 500;
      case 'http://example.com/person:45':
        return 10;
      default:
        return 0;
    }
  }
}
```

This example shows using `PolicyDataFetcher` with dynamic data based on request options:
1. The `getPayAmount` method is overridden
2. It checks the `assignee` property from `this.options`
3. Returns a specific value based on the assignee

After creating your custom Policy Data Fetcher class, associate it with a policy during evaluation:

```javascript
const policy = instanciator.genPolicyFrom(policyJSON);
const fetcher = new MyDataFetcher();
evaluator.setPolicy(policy, fetcher);
```

During policy evaluation, the Policy Evaluator will use the methods defined in your Policy Data Fetcher to resolve the left operands present in the constraints.

### Parent PolicyFetcher Class

The abstract `PolicyFetcher` class is the parent of `PolicyDataFetcher` and `PolicyStateFetcher`. It provides a mechanism for registering custom functions in a context accessible from instances of these classes.

Key points:
- `PolicyFetcher` has a protected `_context` property to store custom functions
- The `@Custom` decorator registers marked methods in the `_context`
- `PolicyFetcher` assigns a unique identifier to each instance via `_objectUID`
- It provides a `setRequestOptions` method to set options used by subclasses

The `@Custom` decorator marks methods that should be considered custom functions. These are automatically added to the instance's context during initialization.

In summary, the `PolicyDataFetcher` class provides extensible mechanisms to retrieve policy-specific data during evaluation. By defining custom methods and associating instances with policies, the Policy Evaluator can make dynamic decisions based on the provided context.

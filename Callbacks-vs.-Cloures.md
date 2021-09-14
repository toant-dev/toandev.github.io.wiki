https://fxstudio.dev/delegates-vs-closure-callback/

Callback base pattern: Delegate Pattern, Closure Pattern

# WHATS
1. Breaking the retain cycle
1. One to many relationships
1. Datasources
1. Scalability
1. Enforcing the contract

# CHOOSE
- You have a single callback => Closure
- Your callbacks are more like notifications => Delegate
- You need to become the delegate to multiple instances => Closure
- Your delegate is actually a datasource => Delegate
- Your have many callbacks, and they might change in the future => Delegate
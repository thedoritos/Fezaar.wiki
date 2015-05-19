### How to solve header not found error

[Resolve Unit Test runtime error](https://github.com/thedoritos/Fezaar/commit/90e055ce0e541ef76ada381c7cef5b8a1edf471a)

If you solve the error by adding .xcconfig to test target, your tests may fail. It's because ReactiveCocoa is imported twice.
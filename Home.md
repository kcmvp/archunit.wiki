Welcome to the archunit wiki!

## Principles apply to all checks
- All the checks return an error when it fails, nil error stands for success 
- The **error** contains detail information about the failure
- Two steps to define a check
  - Define the criteria of the objects to be checking
  - Apply rules

## [Package Checks](https://github.com/kcmvp/archunit/blob/main/package_rule_test.go)

### [Selection](https://github.com/kcmvp/archunit/blob/main/package_rule_test.go#L64)
1. package import path to notation a package
2. packages are selected by regular expression 
3. '..' stands for any **single** path

### Rules
- ShouldNotRefer  
- ShouldBeOnlyReferredBy
- NameShouldBeSameAsFolder
- NameShould

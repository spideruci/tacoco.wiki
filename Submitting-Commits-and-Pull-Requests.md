Guidelines for Submitting Commits and Pull Requests:

- Write Junit Tests for your changes. If you cannot write any automated test, justify your reasons and give instructions on how to test your changes manually.
- Run `mvn validate && mvn test` and make sure that it passes. Pull requests will be halted, if `mvn validate && mvn test` is not passing.
    - Exceptions might be made for `mvn validate`, but not for `mvn test`.
- [Recommandation] Run `mvn pmd:pmd` and fix PMD suggestions. 
- Proper commit comments are highly encouraged.
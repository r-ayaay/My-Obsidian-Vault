---

---
**Tags:** #development #development-approach
**Date:** 12-11-2026

Test-Driven Development is an approach to software development in which software tests are written before their corresponding functions. Developers write enough code to pass each test, then both the test and code are refined before moving onto a new test and then a new feature.

While not required, DevOps teams encourage coders, from beginners to professionals, to use TDD.

Programming in this style strengthens the relationship between coding, testing (in the form of automated unit-level tests) and code design. While test-driven development might increase upfront development time, it has been demonstrated to improve code functionality and dexterity and save time overall.

By immediately identifying and addressing any errors, developers that use TDD can prevent small issues from becoming larger problems.

> **Throwback:** a major bug in Passnize where newly created accounts didn't retain their company address. The root cause was that creating a new account silently overwrote the company address of the *previous* entry. Lesson: when an entry looks broken, don't just check that entry — check the ones created around it too, since the bug may actually live in how adjacent records are written.

Alternative testing frameworks include writing the production code before writing all the automated tests or writing the entire test suite before writing the production code. These methods, while not necessarily ineffective, have been shown to increase necessary [debugging](https://www.ibm.com/think/topics/debugging) times, especially with larger and more complex projects.

Writing code specifically to make tests pass not only results in cleaner, more durable code but also helps improve documentation.

Note that [[(DDD) Domain Driven Development|Domain-Driven Design (DDD)]] is another development approach. However, it is not a competing choice against Test-Driven Development — if anything, they are different aspects that work together and often should both be used in the same project.

## Levels of Test-Driven Development

### Acceptance TDD (ATDD)
For acceptance TDD — sometimes called Behavior-Driven Development (BDD) — programmers write a single acceptance test and then enough new code to pass. Acceptance tests are sometimes referred to as customer tests or customer acceptance tests.

They can generally be understood as test cases required for minimum functionality as outlined by product stakeholders.

### Developer TDD
Sometimes referred to as simply TDD, developer TDD requires coders to write a single test to evaluate their own solution to an ATDD test. Developer TDD uses test automation tools, such as JUnit or VBUnit.

## Writing Tests
The test checks the [[Contract]], not the [[Implementation]]. You can write that before the function exists because you (the developer) decide the contract first, then make the code satisfy it.

The test-driven development process is broken down into five [individual steps](https://developer.ibm.com/articles/5-steps-of-test-driven-development/):

1. Before writing the code for a certain software function, developers first write an individual unit test for that function.
2. Developers then run the test, which should fail because the code function hasn't been written yet. This step is important to confirm that the test itself is functional and does not return any false positives. If the code passes, it indicates that the test needs to be rewritten.
3. When the program fails the test, developers write only enough extra software code to pass the test.
4. When the code can pass the test, both the test and the code are refactored for simplicity and to eliminate any unnecessary code.
5. When the sufficiently refactored software can pass the refactored test, developers move on to the next wanted software function. Testers then write and run tests for each new feature.

## Benefits
- **Comprehensive test coverage:** TDD is sometimes referred to as a specification or documentation tool because the practice ensures that all code is covered by at least one test.
- **Improved documentation:** For the same reason that TDD provides comprehensive coverage, it also provides robust documentation and specification. This system helps developers, project managers and other stakeholders validate code features and requirements and establish order through the project lifecycle.
- **Improved confidence:** Developers and DevOps teams that use TDD gain greater confidence in not only their code but also their testing.
- **Facilitates continuous integration:** TDD is well-suited for [continuous integration](https://www.ibm.com/think/topics/continuous-integration) practices, in which live code is continuously updated with new features and patches.
- **Reduced debugging:** TDD front-loads testing in the development process, reducing the need for extensive debugging at the tail end of development.
- **Improved requirement clarity:** TDD helps developers establish a clear understanding of each specific program requirement before beginning work.
- **Improved productivity:** TDD is often linked with increased productivity among developers as the process helps atomize large projects into smaller, more achievable steps.
- **Reinforces simple design:** The critical third step in the green-red-refactor TDD cycle requires developers to refactor and simplify their code. This practice improves general simplicity and quality design.
- **Strengthens mental models:** By examining and integrating every unique function or requirement, TDD helps coders develop a strong mental model of the code at hand. This mental model helps developers visualize the overall functions and requirements of the code as they are working on it.
- **Improved system stability:** The use of test-driven development has been demonstrated to improve overall application stability by creating robust, well-tested code aligned with high standards for simplicity in design.

## Challenges
- **Increased code volume:** TDD requires coders to not only write code for each required feature, but also tests for each feature. Adding the test code with the product code results in a larger overall codebase.
- **False confidence:** As each feature is written to pass a test, coders and project managers can develop a false sense of security in the overall code's functionality. Even though each integrated feature is tested, TDD does not replace the need for final quality control and [API testing](https://www.ibm.com/think/topics/api-testing).
- **Increased overhead:** TDD requires coders to also maintain a large suite of tests in addition to their production code. Maintaining test codebases requires a certain amount of resources and can add to overhead costs.
- **Decreased efficiency:** While TDD has been shown to improve productivity, it can delay project development as it adds more steps to the creation and implementation of each new feature.
- **Increased set up time:** TDD requires developers to set up and maintain suitable testing environments for their code.
- **Neglect of overall design:** Although TDD encourages code simplicity and improved design, focusing too much on individual components can lead to a less harmonious overall code. Coders that use TDD need to know how their individual feature updates will integrate when compiled into the overarching software application.

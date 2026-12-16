---
surface: testing
tier: edit
languages: java
paths: *Test.java, **/*Test.java, *IT.java, **/*IT.java
---

- [parameterize-junit-cases] Combine JUnit tests that differ only by inputs and expected values into one `@ParameterizedTest` with a case source.
  prefer: @ParameterizedTest @CsvSource({"10, 1.00", "20, 2.00"})
  avoid: discountForTen(), discountForTwenty()
- [test-queries-on-real-engine] Run an integration test that exercises database queries against the production database engine, for example through Testcontainers, instead of an in-memory substitute.

---
surface: testing
tier: edit
languages: java
paths: *Test.java, **/*Test.java, *IT.java, **/*IT.java
---

- [parameterize-junit-cases] When JUnit tests differ only by inputs and expected values, combine them in a `@ParameterizedTest` with a case source.
  prefer: @ParameterizedTest @CsvSource({"10, 1.00", "20, 2.00"})
  avoid: discountForTen(), discountForTwenty()
- [test-queries-on-real-engine] When an integration test exercises database queries, run it against the production database engine, for example through Testcontainers, instead of an in-memory substitute.

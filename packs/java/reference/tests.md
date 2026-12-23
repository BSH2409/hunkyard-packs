---
surface: testing
tier: edit
languages: java
paths: *Test.java, **/*Test.java, *IT.java, **/*IT.java
---

- [test-queries-on-real-engine] Run new integration tests of database queries on the same engine as production, for example through Testcontainers, instead of an in-memory substitute.
- [parameterize-junit-cases] Combine JUnit tests that differ only by inputs and expected values into one `@ParameterizedTest` with a case source.
  prefer: @ParameterizedTest @CsvSource({"10, 1.00", "20, 2.00"})
  avoid: discountForTen(), discountForTwenty()

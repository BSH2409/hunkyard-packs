---
surface: security
tier: edit
languages: cpp
---

- [initialize-at-declaration] Initialize each variable where it is declared.
  prefer: int retries = 0;
  avoid: int retries;
- [use-standard-containers] Use `std::array`, `std::vector`, and `std::string` instead of C arrays, `malloc`, and `char*` buffers.
- [replace-unbounded-string-functions] Replace `strcpy`, `strcat`, and `sprintf` with `std::string` operations or bounded formatting.
  prefer: auto label = std::format("{}-{}", prefix, id);
  avoid: sprintf(label, "%s-%d", prefix, id);
- [run-sanitizers-in-ci] Run the test suite under AddressSanitizer and UndefinedBehaviorSanitizer in CI.

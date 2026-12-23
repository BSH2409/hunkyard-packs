---
surface: security
tier: edit
languages: cpp
---

- [run-sanitizers-in-ci] Run the tests for changed C++ code with AddressSanitizer and UndefinedBehaviorSanitizer when the project's build supports them.
- [initialize-at-declaration] Initialize each variable where it is declared.
  prefer: int retries = 0;
  avoid: int retries;
- [use-standard-containers] Use `std::array`, `std::vector` and `std::string` instead of C arrays, `malloc` and `char*` buffers, except at the boundary with a C API.
- [replace-unbounded-string-functions] Use `std::string` operations or bounded formatting instead of `strcpy`, `strcat` and `sprintf` in the code you write.
  prefer: std::string label = prefix + "-" + std::to_string(id);
  avoid: char label[32]; sprintf(label, "%s-%d", prefix, id);

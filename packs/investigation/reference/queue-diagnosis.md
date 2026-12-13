---
surface: jobs
tier: prompt
languages: all
---

- [trace-job-history] When a job appears missing, correlate producer, broker, and worker records by the same job or message identifier.
- [separate-queue-delay] When diagnosing a slow job, measure queue wait and worker execution time separately.
- [read-dead-letter-metadata] When a message is dead-lettered, inspect its recorded reason and delivery history before assigning a failure category.

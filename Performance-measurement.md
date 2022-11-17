To provide better experience to our users we collect some performance metrics to understand how smooth Camellia works and to detect any performance degradations. We use [Sentry](https://sentry.io/) for that purpose.

Currently, we track performance of these things:

1. How long it takes to open Camellia and see what happens during the process,
2. How long React hook is running,
3. And also we measure some browser events, like clicking a folder bookmark to open popup. 

Resources:

- [Overview of Sentry Performance feature](https://docs.sentry.io/product/performance/)
- [Documentation for JavaScript SDK](https://docs.sentry.io/platforms/javascript/performance/)
### Hi, I'm Fei

I'm an independent developer and a Cyber Science and Technology student at Sun Yat-sen University. I work on AI evaluation and tools for agents. I'm an [Area Reviewer for feedback functions and metrics in TruLens](https://github.com/truera/trulens/blob/main/MAINTAINERS.md#area-reviewers).

When a model scores zero, did it get the answer wrong or did the checker fail? In [RewardFail](https://github.com/feiiiiii5/rewardfail), I reproduced a case where moving the same failed check to a different row changed the outcome. In one position, the answer got a zero with no error flag. In another, the whole batch failed.

### Projects

- [TokenReceipt](https://github.com/feiiiiii5/tokenreceipt) checks whether a model server reports the probability of the token it actually sampled.
- [failroute](https://github.com/feiiiiii5/failroute) flags Python exception handlers that might make a failed operation look successful.
- [QuantCore](https://github.com/feiiiiii5/QuantCore) is a local workbench for testing and comparing trading strategies on Chinese A-shares. The backtesting engine is written in C++20.
- [ReleaseFloor](https://github.com/feiiiiii5/releasefloor) checks the architectures and runtime requirements recorded in ELF and Mach-O files without running them.

### A few patches I've contributed

- [Inspect Evals #2132](https://github.com/UKGovernmentBEIS/inspect_evals/pull/2132) keeps each attempt separate when measuring calibration on Humanity's Last Exam. Averaging first could hide a confidently wrong answer.
- [Opik #8152](https://github.com/comet-ml/opik/pull/8152) finds the score in a G-Eval response by its content, even when a score like `10` spans two tokens.
- [PyRIT #3125](https://github.com/microsoft/PyRIT/pull/3125) treats dots in metadata keys literally when looking up or removing records.
- [xgrammar #834](https://github.com/mlc-ai/xgrammar/pull/834) lets a JSON array end before it fills every `prefixItems` slot while still checking each item against the right schema.
- [Serena #2030](https://github.com/oraios/serena/pull/2030) returns an error immediately if a write to the language server fails. The caller used to wait for a timeout.

I use coding agents for much of the implementation and testing. I choose the issues, decide what a fix needs to cover, review the patches and work through feedback with maintainers.

You can find my [merged pull requests](https://github.com/search?q=author%3Afeiiiiii5+is%3Apr+is%3Amerged&type=pullrequests) on GitHub or reach me on [LinkedIn](https://www.linkedin.com/in/yufeiyang-chen-a2167143b/).

### Hi, I'm Fei

I'm a volunteer [Area Reviewer for TruLens](https://github.com/truera/trulens/blob/main/MAINTAINERS.md#area-reviewers), where I review changes to feedback functions and metrics.

A score of zero can mean the model got the answer wrong. It can also mean the checker broke. In [RewardFail](https://github.com/feiiiiii5/rewardfail), I reproduced a case in `verl` where a failed check returned zero with no error flag. Moving the same row to a different position in the batch triggered an exception.

### Other projects

- [TokenReceipt](https://github.com/feiiiiii5/tokenreceipt) checks whether the log probability in an API response belongs to the token the model actually sampled.
- [failroute](https://github.com/feiiiiii5/failroute) flags Python exception handlers that can make a failed operation look successful.
- [QuantCore](https://github.com/feiiiiii5/QuantCore) is a local workbench for backtesting Chinese A-share strategies. The engine is written in C++20.
- [ReleaseFloor](https://github.com/feiiiiii5/releasefloor) checks the runtime requirements of ELF and Mach-O binaries without running them.

### Patches

When a tokenizer split a score of `10` into `1` and `0`, Opik's G-Eval scorer used only the first digit. In [Opik #8152](https://github.com/comet-ml/opik/pull/8152), I changed it to locate the score field and account for both tokens.

- [Inspect Evals #2132](https://github.com/UKGovernmentBEIS/inspect_evals/pull/2132) keeps repeated attempts separate when measuring calibration on Humanity's Last Exam.
- [PyRIT #3125](https://github.com/microsoft/PyRIT/pull/3125) treats dots in metadata keys literally during lookup and deletion.
- [xgrammar #834](https://github.com/mlc-ai/xgrammar/pull/834) lets a JSON array end early while still checking each item against its position in `prefixItems`.
- [Serena #2030](https://github.com/oraios/serena/pull/2030) reports a failed write to the language server immediately instead of waiting for a timeout.

I use coding agents for much of the implementation and testing. I choose the issues, define what a fix needs to cover and review the patches before sending them upstream.

[More merged pull requests](https://github.com/search?q=author%3Afeiiiiii5+is%3Apr+is%3Amerged&type=pullrequests) · [LinkedIn](https://www.linkedin.com/in/yufeiyang-chen-a2167143b/)

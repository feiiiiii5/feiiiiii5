### Hey, I'm Fei 👋

I'm an undergrad at Sun Yat-sen University. I work on AI evaluation tools and volunteer as an [Area Reviewer](https://github.com/truera/trulens/blob/main/MAINTAINERS.md#area-reviewers) for feedback functions and metrics in [TruLens](https://github.com/truera/trulens).

I use coding agents every day to reproduce bugs and draft patches. I decide what a fix needs to do, review the code and tests, and work through revisions with maintainers.

How did two perfect scores average out to 0.33? The TruLens leaderboard counted a third result, `-1`, which meant the judge's reply couldn't be parsed. I [fixed the aggregation](https://github.com/truera/trulens/pull/2905) so a failed parse no longer counts as a score.

In a [Microsoft PyRIT](https://github.com/microsoft/PyRIT) regression test, repeating the same model ratings ten times raised the reported agreement with human reviewers from 0.086 to 0.828. The [metric I added](https://github.com/microsoft/PyRIT/pull/4181) compares median human and model ratings for each response. It gives 0.086 either way.

[Merged pull requests](https://github.com/search?q=author%3Afeiiiiii5+is%3Apr+is%3Amerged&type=pullrequests) · [LinkedIn](https://www.linkedin.com/in/yufeiyang-chen-a2167143b/)

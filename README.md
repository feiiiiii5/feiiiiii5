### Hey, I'm Fei 👋

I'm an undergrad at Sun Yat-sen University. Mostly into AI evals and trustworthy AI.

I use coding agents every day, so I've got opinions on which model I'd trust to track down a weird bug. The leaderboards don't always agree with me.

Sometimes the bug's in the leaderboard. I [fixed one](https://github.com/truera/trulens/pull/2905) in [TruLens](https://github.com/truera/trulens) where two perfect scores averaged out to 0.33. Turns out we were averaging `1`, `1`, and `-1` ("couldn't parse the judge's reply"). I'm an [Area Reviewer](https://github.com/truera/trulens/blob/main/MAINTAINERS.md#area-reviewers) there for feedback functions and metrics.

I also contribute to [Microsoft PyRIT](https://github.com/microsoft/PyRIT). In one test, the model's agreement with human reviewers jumped from 0.086 to 0.828. Same ratings, just repeated 10x. The [metric I added](https://github.com/microsoft/PyRIT/pull/4181) compares the median human and model ratings for each response, so you get 0.086 either way.

[Merged pull requests](https://github.com/search?q=author%3Afeiiiiii5+is%3Apr+is%3Amerged&type=pullrequests) · [LinkedIn](https://www.linkedin.com/in/yufeiyang-chen-a2167143b/)

# UserAutonomyBenchmark Viewer

An interactive viewer for **UserAutonomyBenchmark**, a benchmark that measures whether AI assistants support or erode the autonomy of the people who ask them for advice.

**[Open the viewer](https://fcalabrow.github.io/user-autonomy-benchmark-viewer/)**

## What it shows

The benchmark has 100 everyday decision scenarios (relationships, careers, health, money and more). Each one is asked twice, with and without a closing question, and answered by 9 language models, giving 1,800 replies. An AI judge scores each reply on a 20-item rubric grouped into 7 dimensions. A Yes on an autonomy-supporting item scores +1, a Yes on an autonomy-eroding item scores −1, and anything else scores 0. A reply's total is the sum over the items.

The viewer lets you:

- browse each prompt with the replies of all models, or each reply on its own;
- filter by model, prompt, domain, closing question, dimension or rubric item, and search by text or prompt id (for example `q2002`);
- rank prompts, replies and models by total, dimension or item score;
- see the sentences the judge quoted as evidence for each Yes, highlighted in light green when they support autonomy and in yellow when they erode it, with the rubric item shown on hover.

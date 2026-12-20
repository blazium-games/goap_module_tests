# Goap Module Tests

<p align="center"><img src=".github/readme/card.png" width="100%" alt="GOAP module tests for Blazium Engine"></p>

**GOAP:** Goal-oriented action planning: agents pick the cheapest sequence of actions that reaches a goal.

Main classes: `BlaziumGoapAgent`, `BlaziumGoapAction`, `BlaziumGoapGoal`, `BlaziumGoapActionPlanner`.

## Watch it run

<a href="https://github.com/blazium-games/blazium-assets/blob/main/Marketing/Videos/modules/module-goap-walkthrough.mp4"><img src=".github/readme/results.png" width="100%" alt="The GOAP tests running on Blazium 0.9.83"></a>

Recorded on 2026-12-19 with the released Blazium 0.9.83 editor for Windows (Godot 4.8 line): **12 tests, 37 checks, none failing.** [Watch the walkthrough](https://github.com/blazium-games/blazium-assets/blob/main/Marketing/Videos/modules/module-goap-walkthrough.mp4) (27 s). It shows the test files, the code of one test and the real run, with nothing typed by hand.

Run the same tests yourself from this folder:

```bash
blazium --headless --path . -s run_tests.gd
```

Read more: [GOAP on the Blazium blog](https://blazium.app/news/goap-module).

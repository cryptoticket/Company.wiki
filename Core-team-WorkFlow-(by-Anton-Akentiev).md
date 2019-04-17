## Gitflow - how to branch
1. Use **master** branch for production code and **develop** branch for staging (testing)
1. Always create one branch per feature (or epic), e.g.: from "develop" -> "feature/ct-165"
1. Then create new Pull Request and add a reviewer
1. (if needed) Push new commits to the "feature/ct-165" branch in order to update code in the PullRequest

## Jira - Workflow

## Tasks
1. Put all new tasks in the **backlog** first (top - highest priority)
1. Estimate each task in the **backlog**
1. It is better to have each task attached to the particular Epic
1. Before sprint is started, move tasks from the top of the **backlog** to the **sprint**. Never move task from the **backlog** to the **sprint** if it is still not estimated.
1. If **sprint** has ended, but task is still not completed -> move it back to the **backlog**, update the description *and REestimate*!
1. If new task is added DURING sprint -> estimation is done **by assignee only** (not by the whole team).

## Bugs
1. ~All bugs must be at the top of the **backlog** or **sprint** (highest priority)~
1. Bugs CAN be estimated

## Sprint parameters:
1. one sprint = 2 weeks
1. 1 day is for the planning (when sprint has started)
1. 1 day is for the review (when sprint has ended)

## How we estimate tasks
Please see "How we estimate tasks" Wiki page for details.

## Kanban
1. Move task from **TODO** to **InProgress** if it is currently in progress
1. After task is completed -> move it to **In testing** AND DO NOT CHANGE assignee!
1. Project manager/CTO checks it then and moves task from **In testing** to **Done**
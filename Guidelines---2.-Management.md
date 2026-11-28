# Definitions

**Source of Truth** - any owner-written documentation, that defines business logic and. A vision of the project.

Right now there are two of them:

1. [This wiki](https://github.com/ivanov-gv/cg-map/wiki) - for written documentation
2. [Penpot design](https://design.penpot.app/?screen=workspace&team-id=110d30a4-9d92-80de-8008-f42c17065a4c&file-id=7b7d55f9-965b-8000-8008-f754733b081b&page-id=189df1a5-e745-8045-8008-f7650a1bbf3d) -
   for visual previews

If you spot any difference in code or repo's documentation with any of the Sources, 
- while prototyping - you should flag that inconsistency and suggest changes;
- while implementing an already well-defined feature - you should follow the Sources;

If you spot any conflict ideas inside the Sources - you must flag that. You most likely found a deep misconception that must be fixed before proceeding.

**Dev** - a staging environment for reviewing the current HEAD main state. Has every project deployed exactly as it is on main, with all its dependencies from the same head commit. The preview stand for all changes have been made.

# Workflow

In short:
- Initial idea 
  - --*Shape it via prototyping*->
- Final design in Sources of Truth 
  - --*Split into tasks*-> 
- Implementation plan 
  - --*Agents for implementation*-> 
- Implementation ready for review 
  - --*Review*-> 
- Merge into main
  - --*Final reviews and Hotfixes->*
- Release

```mermaid
flowchart LR
    subgraph Milestone
        direction TD
        subgraph Humans[Humans only]
            Wiki[Edit Wiki, the source of truth] --> Epic[Epic issues]
        end

        subgraph Agents[Agents mostly]
            Epic --> Features[Feature issues]
            Features --> Tasks[Tasks, Bugs, Sub-tasks]
        end

        subgraph Humans2[Humans only]
            Tasks --> Review
        end
        Review --> Humans
    end

    Start:::hidden ~~~ Pre[Previous Release]
    Pre --> Milestone
    Milestone --> NewRelease[New release]
    classDef hidden display: none;
``` 


## Prototyping: Initial idea -> Final design

Every idea must become a commit or set of commits into wiki with links to visual representation in Penpot for UI/UX design. 

Without this step, implementation becomes chaotic and inconsistent. If an idea hides an internal unsolvable inconsistency, its implementation enter an eternal loop of reviews and change requests. Example:

![tenor.gif](files/tenor.gif)

> \> \[*agent name*\], make it Good, Cheap and Fast  
> Indeed! Here is your implementation:  
> \> No, it's not Fast! Fix it  
> You're absolutely right! \*thinking hard...\* Now it is Fast.  
> \> No, it's not Cheap! Fix it  
> You're absolutely right! \*thinking hard...\*  
> ...

**This is the most important step** because a product owner is the only actual source of truth, the decision maker. The Sources are only the current representations of the decisions made. If you don't understand the product, the idea behind it, its audience, problems it solves, trade-offs, you'll likely to fall into the trap described above, eventually. Know your decisions, make them wisely.

**You're ready for the next step, if:**
- Prototype is ready. Every part of it fits the rules and best practices of every project it touches
- Wiki is written, you have a commit to pass to implementation
- Penpot design is ready for implementation

If not - fix your prototype, wiki or design.

## Split into tasks: Final design -> Implementation plan

Your goal here - split the work into smaller reviewable parts and add a batch of them into the current Milestone.

Every idea must have its own Epic issue on GitHub and sub issues of Epic/Feature types, describing the changes per project per functionality. Do not mention which code to change, mention only outcomes you want to have. Every outcome must be easily reviewable on stage environments.

Every task you create yourself is yours and only yours to review.

See [GitHub Issues](#github-issues) for more.

## Agents for implementation: Implementation plan -> Ready for review 

Ask your agents to follow the implementation plan. Some practices you can follow:
1. Use frontier models as Team Leaders and Reviewers, ask them to use free ones as developers. 
   1. It's cheaper and probably you will never run out of limits on paid plans
   2. You have several vastly different models looking at your code, sharing different opinions
2. Setup folders' and files' structure upfront, setup logical rules for structuring
3. Ask a sub-agent to review everything once again before pushing. 
   1. Linters, tests, CI checks is a must. Make them diff-aware to save time and to avoid wasting resources. 

Some useful skills and plugins:
- https://github.com/affaan-m/ecc 
- https://github.com/samber/cc and other tool by https://github.com/samber/
- https://github.com/dietrichgebert/ponytail

Skills and docs I wrote and use: https://github.com/ivanov-gv/agents

## Review: Ready for review -> Merge into main

Full code reviews can't keep up with the pace at which agents produce code. But you still can and totally must to:
- Have a quick look at what's happening in the changes
- Ask your agent follow-up questions about the PR
- Preview the changes in a stage

You're ready to merge only if, after all the steps above, neither you nor your agents have any doubts about the PR.

## Final review and Hotfixes: Main -> Release

Should anything goes wrong on Dev, Stage, Preprod or anywhere else:
- If the corresponding Feature is not yet closed and its feature-brach is not merged - add a Bug as a sub-issue and fix it here
- If the Feature had been closed and merged already - open Hotfix

For release playbook see Platform.  

# GitHub Issues

```mermaid
flowchart LR
    subgraph Issues [GitHub Issues]
        direction TB
        Epics --> Features
        Features --> Tasks
        Features --> Bugs
        Hotfixes --> Tasks
        Hotfixes --> Bugs
    end

    Start:::hidden ~~~ Wiki
    Wiki[Wiki change] --> Issues
    Issues --> Review
    Review --> Wiki
    classDef hidden display: none;
```

Every issue must have:

- Type
- A label with the project it is attached to
- The current milestone
- Proper hierarchy

- A fix found after a Feature merged is a Task or Bug under that Feature. Its pull request targets main and the Feature
  branch is not reopened.

## Epics

- No attached pull requests
- Might have a parent, but only of Epic type
- Have either Features only or Epics only as its children
- Imported into the Overview project
- Never created or edited by agents. Only by hand.

## Features

- May have a separate git branch for development
- Always have a parent issue of type Epic
- May have only Tasks or Bugs as children
- If the parent Epic has a git branch, the Feature must have a pull request to that branch

## Tasks or Bugs

- May only have a Feature as a parent issue
- May only have sub-tasks as child issues

## Hotfixes

- For fixes outside of Epics and Features

# Pull requests

- A PR must have a connected issue
- One PR changes only one Project
- No Task or Bug can have a PR straight into the default branch
- Each Feature or Hotfix must have its own pull request or a stack of pull requests to main
- Several Features under one Epic should be combined in a stack to be merged together
- Pull request must be marked as draft if not ready for review and must not be marked when ready

The owner reviews PRs into main. Agents prepare them: stacked, CI green, ready for review, with progress
tracked on the Feature issues; they never close an Epic.

Agents commit, open PRs and issues with the `contribute` CLI, so that they're authored by a separate bot account. Agents must
never use `gh` with the owner's account for this, because GitHub doesn't let you approve your own PR, so the owner
couldn't approve it. Every 

- Feature or Epic Stacks - The owner approves, then the agent merges the whole stack at once with `gh stack merge`.
- Bug and Task PRs into a Feature branch - The agent merges these itself once local tests and CI pass.

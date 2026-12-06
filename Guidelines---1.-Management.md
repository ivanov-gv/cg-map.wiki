# Definitions

**Source of Truth** - any owner-written documentation, that defines business logic and. A vision of the project.

There are currently two sources:

1. [This wiki](https://github.com/ivanov-gv/cg-map/wiki) - for written documentation
2. [Penpot design](https://design.penpot.app/?screen=workspace&team-id=110d30a4-9d92-80de-8008-f42c17065a4c&file-id=7b7d55f9-965b-8000-8008-f754733b081b&page-id=189df1a5-e745-8045-8008-f7650a1bbf3d) -
   for visual previews

If you spot any differences between the code or the repository's documentation and any of the Sources:

- while prototyping, you should flag the inconsistency and suggest changes;
- while implementing an already well-defined feature, you should follow the Sources.

If you spot any conflicting ideas within the Sources, you must flag them. You have most likely found a deep misconception that
must be fixed before proceeding.

**Dev** - a staging environment for reviewing the current state of main. Every project is deployed exactly as
it is on main, with all its dependencies at the versions it pins. By default, a change in one project reaches another via explicit version bump. There might be exceptions for previews: core-demo is a preview project for Core and Data, which previews map-core and data from main's head.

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
    - --*Final reviews and Hotfixes*->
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

Every idea must be documented in a commit or set of commits to the wiki, with links to a visual representation in Penpot for UI/UX
design.

Without this step, implementation becomes chaotic and inconsistent. If an idea hides an internal, unsolvable
inconsistency, its implementation enters an eternal loop of reviews and change requests. Example:

![tenor.gif](files/tenor.gif)

> \> \[*agent name*\], make it Good, Cheap and Fast  
> Indeed! Here is your implementation:  
> \> No, it's not Fast! Fix it  
> You're absolutely right! \*thinking hard...\* Now it is Fast.  
> \> No, it's not Cheap! Fix it  
> You're absolutely right! \*thinking hard...\*  
> ...

**This is the most important step** because a product owner is the only actual source of truth and the decision maker. The
Sources are only the current representations of the decisions made. If you don't understand the product, the idea behind
it, its audience, the problems it solves, or its trade-offs, you'll likely fall into the trap described above eventually. Know
your decisions and make them wisely.

**You're ready for the next step if:**

- The prototype is ready. Every part of it fits the rules and best practices of every project it touches.
- The wiki is written, and you have a commit to pass on for implementation.
- The Penpot design is ready for implementation.

If not, fix your prototype, wiki, or design.

## Split into tasks: Final design -> Implementation plan

Your goal here is to split the work into smaller reviewable parts and add a batch of them to the current Milestone.

Every idea must have its own Epic issue on GitHub and sub-issues of Epic/Feature types describing the changes for each
project and area of functionality. Do not mention which code to change; mention only the outcomes you want. Every outcome
must be easily reviewable in staging environments.

Every task assigned to you is yours and only yours for final review and decision.

See [GitHub Issues](#github-issues) for more.

## Agents for implementation: Implementation plan -> Ready for review

Ask your agents to follow the implementation plan. Some practices you can follow:

1. Use frontier models as Team Leaders and Reviewers; ask them to use free ones as developers.
    1. It's cheaper, and you will probably never run out of usage allowances on paid plans.
    2. You have several vastly different models looking at your code and offering different opinions.
2. Set up the folder and file structure upfront, along with logical rules for structuring it.
3. Ask a sub-agent to review everything once again before pushing.
    1. Linters, tests, and CI checks are a must. Make them diff-aware to save time and avoid wasting resources.

Some useful skills and plugins:

- https://github.com/affaan-m/ecc
- https://github.com/samber/cc and other tools by https://github.com/samber/
- https://github.com/dietrichgebert/ponytail

Skills and docs I wrote and use: https://github.com/ivanov-gv/agents

## Review: Ready for review -> Merge into main

Full code reviews can't keep up with the pace at which agents produce code. But you still can and totally must:

- Have a quick look at what's happening in the changes
- Ask your agent follow-up questions about the PR
- Preview the changes in a staging or local environment

You're ready to merge only if, after all the steps above, neither you nor your agents have any doubts about the PR.

## Final review and Hotfixes: Main -> Release

Should anything go wrong on Dev, Stage, Preprod, or anywhere else:

- If the corresponding Feature's branch is not merged, add a Bug as a sub-issue and fix it there.
- If the Feature has already been merged, open a Hotfix.

For the release playbook, see Platform.

# GitHub Issues

```mermaid
flowchart LR
    subgraph Issues [GitHub Issues]
        direction TB
        Epics --> Features
        Epics .-> Hotfixes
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
- A label identifying the project it is attached to
- Milestone
- Proper hierarchy

## Milestone

A Milestone defines the scope of the coming release: a set of Epics and their sub-issues. Some issues may not yet be
included in a Milestone and are kept as backlog tasks. A Milestone is closed after its release.

## Epics

- Might have a parent, but only of type Epic
- Have either Features/Hotfixes only or Epics only as their children
- Are imported into the Overview project
- Are never created or edited by agents. Only by hand.

## Features

- May have a separate git branch for development
- Always have a parent issue of type Epic
- May have only Tasks or Bugs as children
- If the parent Epic has a git branch, the Feature must have a pull request to that branch

## Hotfixes

- For fixes outside of Features
- May be under Epics or have no parent

## Tasks or Bugs

- May not have an Epic as a parent issue
- May only have sub-tasks as child issues

# Pull requests

- A PR must have a connected issue
- One PR changes only one Project
- No Task or Bug can have a PR straight into the default branch
- Each Feature or Hotfix must have its own pull request or a stack of pull requests
- Several Features under one Epic should be combined in a stack to be merged together
- A pull request must be marked as a draft if it is not ready for review and must not be marked as a draft when it is ready
- PRs may propose changes to any Source of Truth, if needed

The owner reviews PRs into main. Agents prepare them: stacked, CI green, ready for review, with progress
tracked on their issues; they never close an Epic.

Agents commit and open PRs and issues with the `contribute` CLI so that they're authored by a separate bot account. Agents
must never use `gh` with the owner's account for this, because GitHub doesn't let you approve your own PR, so the owner
wouldn't be able to approve it.

- Anything that goes to the default branch - The owner approves, then the agent merges a PR or a whole stack at once with
  `gh stack merge`.
- Bug and Task PRs into a Feature or Hotfix branch - The agent merges them itself once local tests and CI pass.

# Releases

Each release is a published, immutable built artefact of a project, versioned using SemVer. All its dependencies must be
pinned to release versions.


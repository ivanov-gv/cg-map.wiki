This is a project for testing and polishing AI-first development strategies. The workflow is:

1. Edit Wiki, add everything you want to change in the project
2. Define Epic tasks and add them to a new Milestone
3. Ask your AI Agents to help with defining Features for each Epic
4. Run your Agents to implement everything you have added through creating Tasks and Bugs
5. Review, see the result in a staging environment, add more GitHub Issues if needed
6. When everything is done, make a Release, close the Milestone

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

# Wiki

The single source of truth about the project. The place where every idea is written.

It should contain:

- Home - "what is it about?"
- Getting started - onboarding
- Docs - every document about the project as a whole
    - Management
    - Development
- Per-project docs
    - Web app
    - Editor
    - Core
    - Data
    - Platform

# GitHub Issues

```mermaid
flowchart LR
    subgraph Issues [GitHub Issues]
        direction TB
        Epics --> Features
        Features --> Tasks
        Features --> Bugs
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
- Never have a parent
- Only have Features as children
- Imported into the Overview project

## Features

- May have a separate git branch for development
- Always have a parent issue of type Epic
- May have only Tasks or Bugs as children
- If the parent Epic has a git branch, the Feature must have a pull request to that branch

## Tasks or Bugs

- May only have a Feature as a parent issue
- May only have sub-tasks as child issues

# Pull requests

- Each Feature has its own pull request
- Pull request must be marked as draft if not ready for review and must not be marked when ready
- Several Features under one Epic should be combined in a stack to be merged together

The owner reviews and merges Feature stacks. Agents prepare them: stacked, CI green, ready for review, with progress
tracked on the Feature issues; they never close an Epic.

Agents open PRs and issues with the `contribute` CLI, so that they're authored by a separate bot account. Agents must never use `gh` with the owner's account for this, because GitHub doesn't let you approve your own PR, so the owner couldn't approve it.

- Feature or Epic Stacks - The owner approves, then the agent merges the whole stack at once with `gh stack merge`.
- Bug and Task PRs into a Feature branch - The agent merges these itself once local tests and CI pass.

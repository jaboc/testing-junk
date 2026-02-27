# ADR-0001: Agree on the stucture of our git repo

- **Status:** Accepted
- **Date:** 2026-02-23
- **Owners:** jd77665
- **Tags:** gitflow git

---

## Context

Our project repo doesn't currently have a solid logical flow. As a team we're quite new to collaborative development work.

---

## Decision

We have decided to use the stucture described in gitflow. 

Gitflow is appropriate when you ship versioned releases rather than continuously deploying from main. It provides a clear structure for separating ongoing feature work (develop), production code (main), release stabilization (release/*), and emergency fixes (hotfix/*). That separation makes parallel development, controlled releases, and production hotfixes safer and more predictable, especially in teams that need traceability and structured QA before shipping.

Example flow (top-down)

```mermaid
---
config:
  logLevel: 'debug'
  theme: 'dark'
---
gitGraph TB:
      commit
      branch develop
      commit
      commit
      branch release000
      commit
      commit
      checkout main
      merge release000 tag: "Release 0.0.0"
      checkout develop
      merge release000
      checkout develop
      commit 
      commit
      commit
      branch release001
      commit
      commit
      checkout main
      merge release001 tag: "Release 0.0.1"
      checkout develop
      merge release001
```


---

## Alternatives Considered

The following alternatives were considerd.

### Option 1 – Continue as we are
Pros:

- Nothing needs to change

Cons:

- It doesn't really work
Reason rejected:

This isn't a real option. We need to switch to a proper structure or chaos will ensue. 

---

## Consequences

We will need to carefully restructure the repo (plan below). We will also make sure as a team we're familiar with the new way of working.

Positive:

- Handles versioned releases
- Allows for continued feature development while testing for releases
- Hot fixes can be applied 

Negative:

- Repo restructure
- Team learning curve

Neutral / Trade-offs:

- None come to mind



---

## Implementation Notes 

Currently we're using `Release-0` as we should the `develop` branch.

We need to

- rename release-0 to develop @ origin
- we'll need to do a fetch on our local copies `git fetch --prune` to update the branch name
- We'll then fork `release-0` from develop, this will be the release branch.
- We can then continue to merge into develop

---

## References 

[https://nvie.com/posts/a-successful-git-branching-model/](https://nvie.com/posts/a-successful-git-branching-model/)


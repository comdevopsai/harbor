## Summary

- The adapters team discussed several key areas, including the Hugging Face repository structure, the API credit proposal, progress on adapter list and review, and the benchmark pool.
- A major focus was the need for API credits to support experiments for the adapter review and tech teams.
- Discussions covered implementing dynamic updates for adapter metadata and establishing a process for handling stale adapters.
- Max raised concerns regarding adapting gated datasets like OS World v2, leading to a discussion on handling private data guarantees.

## Discussion

**Hugging Face Repository**

- The current Hugging Face repository is full and cannot upload parity results.
- It was proposed that a new organization should be created on Hugging Face to house the data sets.
- The speaker committed to creating a new organization after the meeting and updating tutorials to reflect the new upload location.

**API Credit Proposal**

- The API credit proposal is ready and was shared in the chat.
- The team needs to send this out ASAP to push forward, as both the adapter review and tech teams require API credits to run experiments.
- The team is not currently fundraising but needs operational API credits to support experiments.
- The team encouraged anyone who can support the Harbor Index project v2.0 with API credits or other formats (like a human reviewer site) to reach out.

**Adapter List and Review Progress**

- The speaker requested more dynamic and concurrent updates on adapter progress, especially since the December 1st PR deadline for Shung has passed.
- A suggestion was made to create a dynamic metadata website (potentially using GitHub Actions within the organization) to scan adapter PRs and update the website.
- The goal of this metadata page is to allow users to see daily updates and track adapters in progress versus stale ones.
- A mechanism is needed to detect adapters that have had no update (code or discussion) for over a week, after which the team would re-engage the contributor or automate the adapter.

**Benchmark Pool**

- Xiangning updated the benchmark pool yesterday.
- There is interest in including benchmarks not currently in Harbor format, such as some human-adapted ones.
- For high and medium difficulty benchmarks, automation should handle the initial PRs, while human reviewers should focus on the most critical ones.
- The benchmark pool is dynamically updated via a GitHub Action that scans existing PRs or benchmarks daily.

**Adapter Automation Pipeline**

- Darren inquired about the next steps for adapter automation.
- The plan is to build an automated pipeline for building adapters, contingent upon receiving API credits.
- Once credits are secured, the pipeline will validate skills against typical benchmarks (Evo, Eva, H-L-E, BFC, and potentially multi-sweet bench).
- The pipeline will then attempt to reproduce and optimize all existing adapters, as newer Harbor versions might make some old adapters outdated.
- After optimization, the pipeline will run over ongoing adapter PRs for cross-validation against human contributions, which could aid in PR review by comparing implementations.
- Finally, the pipeline will be used to select new benchmarks for Harbor Index from the benchmark pool.
- The summary of the plan is: wait for API credits, rerun the pipeline over typical adapters, and then scale up.

**Adapting OS World v2**

- Max asked if the team had consulted with the original benchmark authors regarding gated datasets like OS World v2, and if there was a methodology for adapting gated benchmarks while retaining upstream data guarantees.
- The speaker stated that the team generally does not reach out to original benchmark authors unless special treatment is needed (e.g., private data, policy issues).
- The team's approach is to list desired benchmarks, allowing contributors to build adapters, but they seldom contact the original team unless necessary.
- For gated datasets, the team's willingness to adapt is the primary driver, not a pre-existing request from the author.
- For semi-public datasets (some public, some private), the adaptation code can be kept to transfer private data, while the public set ensures equivalence.
- For entirely private datasets, the team must contact the original benchmark team to determine how to handle it (e.g., encryption, releasing a few tasks for quality demonstration).
- Since OS World v2 is entirely private and Max cannot reach the authors via Discord, the speaker offered to have the adapter team check other channels (like Renose or WeChat) to try and reach the original benchmark team.

**Harbor Infrastructure Changes**

- Lynn raised concerns about potential standardization efforts in the terminal bench science group that might affect the adapters team.
- The speaker acknowledged the potential for significant changes in the Harbor framework infrastructure and agreed to run an automated pipeline to test existing adapters for compatibility with the new infrastructure.
- The speaker invited the terminal bench science group to keep the Harbor Index team in the loop regarding their discussions.

## Decisions

- The team agreed to run an automated pipeline to reproduce existing adapters to check compatibility with the new Harbor infrastructure version.

## Action Items

- [ ] Create a new organization on Hugging Face and update tutorials to reflect the new upload location — Speaker 1

- [ ] Send out the API credit proposal as soon as possible — Speaker 1

- [ ] The adapter team will help check other channels (like Renose or WeChat) to reach the original OS World benchmark team — Speaker 1

- [ ] Max will follow up on his PR for OS World v2 — Max

## Open Questions

- Whether OS World v2 is semi-public or entirely private (Max stated it is entirely private).
- What the terminal bench science group's standardization efforts entail regarding hard requirements for the Harbor framework infrastructure.
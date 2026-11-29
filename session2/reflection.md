Session 2 Reflection



1: How do Issues and pull requests together support change control?



Issues record the reason for a change and its acceptance criteria. Pull requests allow developers to propose and review changes before merging them into the main branch. In my practical activity, I linked Pull Request #2 to Issue #1 using Closes #1. This makes the change easier to track and ensures that it follows a controlled process.



2: Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?



The merge conflict happened because branch-a and branch-b modified the same line in conflict-demo.md with different deployment targets. Git could not automatically decide which version to keep. I resolved the conflict by choosing staging first and production after approval. A team can reduce merge conflicts by communicating regularly, updating their branches frequently and coordinating changes to the same files.



3: What would be lost if people merged straight into main without a pull request?



Without a pull request, developers would lose the opportunity to review and discuss changes before merging. Bugs and unwanted changes could be introduced into the main branch. It would also be more difficult to track the reason for a change and its review history. Pull requests help improve software quality, collaboration and traceability.


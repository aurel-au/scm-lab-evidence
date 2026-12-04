# Reflection

**Q1. How do Issues and pull requests together support change control?**
The issue has information about why a change is necessary and what is considered done, the pull request has information about what is actually changed and who has reviewed it. The two are coupled together because of the pull request that states "Closes 1", so that any person could follow a change from its reason to its code to its approval. When the issue is closed by merging, this indicates that the request is fulfilled. They provide a history of all the changes together.

**Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?**
The conflict occurred because both branch-a and branch-b were based on the same starting point, and they modified the same line in different ways, so Git did not know what to do. A team can minimize this by having short-lived branches, by removing them often from main, and by breaking up the tasks in such a way that users are editing different parts of the files or lines. Clear ownership of files and talk before editing shared lines also helps. In cases of conflicts, membership must be resolved by a person familiar with both changes.

**Q3. What would be lost if people merged straight into main without a pull request?**
There wouldn't be any review so errors and bad changes may go unnoticed to main. They would also not be able to see why it was changed, who approved it or what discussions took place. There would be no association between issues and codes, and issues would not close by themselves – so the traceability would be less. It will also be more difficult to reverse a change or review the change later.
## Set Branch
GitMind analyzes the commits and tries to determine which branch a commit belongs to. Usually this is done correctly, but in some cases, a commit branch cannot be reliably resolved or GitMind makes a false assumption. In these cases, the user can help GitMind by manually specifying a branch name for a specific commit. 

The combo box in the Set Branch dialog contains some possible names, but the user can specify any name in the editable text field.

It is possible to search for all commits, where a user has specified a branch name. Just enter "$gm:" in the search/filter. This is usable in case one needs to find commits with incorrectly manually specified branch names. 

### Background to Branch Analyzes
A commit in git does not, by it self, contain information on which branch it belongs to. However, by starting at branch tip commits and then following parent commits of all commits, it is possible to analyze how commits are related. A commit can be a parent of multiple commits belonging to different branches, which sometimes makes it hard to figure out, which branch the commit logically belongs to. Therefore, commit messages for merges are parsed in order to try to determine which source branch has been merge into another target branch.

When a branch name cannot be reliably determined for a commit, a branch name with a prefix "_Branch" or "_Multibranch" is used as a placeholder. A "_Multibranch" name indicates that multiple branches are equally likely, while "_Branch" prefix just indicate that GitMind could not find an appropriate name.

If you do use GitMind, when committing, GitMind will automatically store the branch name for the commit and therefore make branch analyzes more accurate.   

## Links
GitMind can be configured to parse commit messages and tags to automatically extracts links to e.g. issues and releases. Configure links by adding a ".gitmind" file in the root of the working folder with link patterns. E.g. a .gitmind file might look like:
    issue: https://github.com/michael-reichenauer/GitMind/issues/{0} #(\d+)
    tag: https://github.com/michael-reichenauer/GitMind/releases/tag/{0} (v\d+\.\d+\.\d+\.\d+)
    tag: https://github.com/michael-reichenauer/GitMind/releases/latest (^latest$) 
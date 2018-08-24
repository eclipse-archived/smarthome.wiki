Although we have coding guidelines and JavaDocs on the APIs, there are mistakes that are regularly done by new contributors in PRs, which often slip through the reviews.

This page should serve as a quick checklist for reviewers to remember what to look for to make sure that those things are addressed by the contributors.

This should be a living document, so every committer/reviewer is free to add stuff to the list, which he regularly notices in reviews. 

## Checklist 

1. proper bundle name ("Eclipse SmartHome ...")
1. EPLv2 (LICENSE instead of about.html, up-to-date headers)
1. all dependencies must be listed in LICENSE file
1. conservative use of log levels (mainly debug, unless bugs to report or misconfiguration other than on things)
1. Thing/Channel labels should be short and capitalized
1. no channels that are static
1. handler.initialize() to return fast and set a valid/correct Thing status
1. use of lambdas for runnables
1. include new bundles in build, p2 feature and karaf feature
1. Handle REFRESH commands

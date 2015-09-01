#### General
Carefully check for existing Issues, including Closed Issues; comment or re-open rather than opening a new Issue if possible. If the new Issue is only partially related to an existing Issue, create references with hashtag-issuenumber (#99999).

It is advisable to send email to the [Arctos Group](https://groups.google.com/forum/#!forum/Arctos) or [Advisory Committee](https://groups.google.com/forum/#!forum/arctos-ac) in conjunction with filing an Issue, but email (which becomes lost, diluted, or ignored) is never a suitable replacement for filing an Issue.

Be verbose and specific. Include URLs, screenshots, specific examples, and anything else that might help re-create the Issue. Do not assume the person trying to fix an Issue will have access to your inbox or memories.

#### Assignee
When filing an issue that you don't intend to fix immediately, leave Assignee blank. It's fair game for everyone else to ignore "assigned" issues.

#### [Milestones](https://github.com/ArctosDB/arctos/milestones)
Assign one of the following Milestones to every Issue. Adding Milestones to Issues lacking them should be a priority for everyone.

* Needs Discussion: The path to implementation is unclear and requires discussion by involved parties, the Advisory Committee, and/or the Arctos Group.
* Active Discussion: The Advisory Committee has begun discussions, or emails have been sent to the Arctos group.
* Next Task: The development needed is well-defined and accepted; just needs code written.  __Developers are unlikely to look at anything else, so please open or participate in discussions to help get the Issues important to you categorized here.__ Everything under this Milestone should have a Priority label; please add one if necessary.
* Active Development: Code is being written. Use this as development begins; make sure an Assignee is listed.
* Wish List: Major development, or development requiring major funding.
* Wont Fix: The Issue has closed without action. Leave verbose comments when using this.

#### Status
Please mark all resolved Issues as Closed.

### [Labels](https://github.com/ArctosDB/arctos/labels)
Note that the some of the functionality built into Labels at Google Code has been replaced by Milestones.

#### Priority Labels

* Priority-Critical: Issue is causing major problems; corrupting data, crashing servers, etc.
* Priority-High: Issue is actively preventing progress.
* Priority-Normal: Standard Issue
* Priority-Low: Needs fixed/implemented/discussed, eventually.

#### Classification Labels

* Type-Bug: Issue is related to defective existing code. Example: The "save" button does not.
* Type-Enhancement: Issue is a request for additional or improved functionality. Example: An idea for improving efficiency; a new type of data.
* Type-Performance: Issue is a request for tuning. Example: An important query times out.
* Type-Data: Issue refers to data, not application. Example: A spelling error in a code table is found.

#### Useful Filters

* [Open "Next Task" Issues](https://github.com/ArctosDB/arctos/issues?q=is%3Aopen+is%3Aissue+milestone%3A%22Next+Task%22) are those which are ready for implementation. GitHub has no voting system, but please leave a "+1" (or more) comment to help us prioritize these.
    * [Critical](https://github.com/ArctosDB/arctos/issues?q=is%3Aopen+is%3Aissue+milestone%3A%22Next+Task%22+label%3APriority-Critical)
    * [High](https://github.com/ArctosDB/arctos/issues?q=is%3Aopen+is%3Aissue+milestone%3A%22Next+Task%22+label%3APriority-Critical+label%3APriority-High)
    * [Normal](https://github.com/ArctosDB/arctos/issues?q=is%3Aopen+is%3Aissue+milestone%3A%22Next+Task%22+label%3APriority-Critical+label%3APriority-High+label%3APriority-Normal)
    * [Low](https://github.com/ArctosDB/arctos/issues?q=is%3Aopen+is%3Aissue+milestone%3A%22Next+Task%22+label%3APriority-Critical+label%3APriority-High+label%3APriority-Normal+label%3APriority-Low)
* [Open "Needs Discussion" Issues](https://github.com/ArctosDB/arctos/issues?q=is%3Aopen+is%3Aissue+milestone%3A%22Needs+Discussion%22) are those which sufficient information to proceed is not available. Please start a discussion (with the Advisory Committee or Arctos Group), and leave a link to the discussion in the comments.
* [Open "Active Discussion" Issues](https://github.com/ArctosDB/arctos/issues?q=is%3Aopen+is%3Aissue+milestone%3A%22Active+Discussion%22) are those which are currently being discussed, or more often those for which discussions have stalled. Please join the discussion, or leave a comment if you cannot locate the Issue.
* [Open uncategorized Issues](https://github.com/ArctosDB/arctos/issues?q=is%3Aopen+is%3Aissue+no%3Amilestone) require a Milestone; please assign one.
 
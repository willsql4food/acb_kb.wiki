# Local Development Philosophy & Benefits

___Local___ means a computing environment dedicated to the developer.  It is not shared with others and typically a laptop or desktop.  It can include a virtual machine, Git codespace, etc.

## Benefits of Local Development
When developing locally, there are several benefits to the developer:
* Choice of development environment (Visual Studio, SQL Server Data Tools, etc.)
* Custom configuration of macros, short cuts, styling tools, etc.
* Isolation from changes made by others
* Removes most network lag - Responsive keyboard, mouse, etc.
* Lowers risk of missed communications and reminders (RDP sessions can cover Teams etc.)
* Very friendly to source control and all its benefits

## Difficulties of Shared Environments
A shared remote environment, on the other hand, adds considerable risks and inconvenience:
* Governance is almost impossible to enforce or audit
* If the shared environment is down or undergoing maintenance, all developers are blocked
* Code is often at risk from a single disk failure
* Digital commute costs - the steps involved just to get to work are cumbersome
    * Log in to secure password store
    * Fetch password
    * Log on to remote machine via RDP
    * Work in a _single pane_ - while possible to use all monitors for RDP, 
    this blocks local resources (Teams, Outlook, etc.)
* Developers working simultaneously must coordinate file access 
    * Risk blocking when same file needed
    * Changes made by one are not clearly separate from changes made by another

### `Git` and Shared Environments don't mix well
Further, Git repositories do not handle shared, remote development scenarios well:
* Global and repository configurations list a single person & email for change tracking
    * All changes seem to come from the same developer
* One branch of the repository is checked out on the machine at a time
    * All developers would have to work in the same branch at any given time
* When different credentials are used (e.g. admin accounts) 
the linkage to Github is cumbersome to impossible

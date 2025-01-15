# How to Set-up Your Local Environment

## Install Integrated Development Environment (IDE)

Install [Visual Studio](https://visualstudio.microsoft.com/downloads/) and include the 
___Other Toolsets / Data Storage and Processing___ modules.  
* _If VS is already installed, but Data Tools are not available:
    * _launch the installer_
    * _Modify installation_ 
    * _in the Other Toolsets section, check ___Data Storage and Processing____

![VS Installer][vsInstallDataTools]

## Setup Authentication

### Sign in to Visual Studio with your Windows account.
This will show as your Personalization Account as well as one item in All Accounts

![VS Identity][vsIdentity]

### Add your GitHub account to your Visual Studio keychain

[Detailed instructions here][vsGitKeychain]

You should now have a corporate identity and a GitHub identity associated 
with your Visual Studio environment:

![VS Account][vsAccounts]

![VS All Accounts][vsAllAccounts]

* _Info: [How Single Sign On works][GitSSO]._

## Clone the Repository

1. In Visual Studio, choose _Git > Clone Repository..._

1. Use `https://github.com/FD-Corporate-IT-Systems/edw_Data_Warehouse_2019`  
or click the green `Code` button on the [repo home page][repo] for more options.

* _Prefer the Command Line?  [Read this.][gitCloneDoc]_

## You're Ready

Next, refer to [Branching Strategy][branching] and [Daily Routine][dailyRoutine] helpers.  

Happy Developing!


[repo]: https://github.com/FD-Corporate-IT-Systems/edw_Data_Warehouse_2019

[branching]: https://github.com/FD-Corporate-IT-Systems/edw_Data_Warehouse_2019/wiki/Branching-Strategy

[dailyRoutine]: https://github.com/FD-Corporate-IT-Systems/edw_Data_Warehouse_2019/wiki/Daily-Routine

[vsIdentity]: https://raw.githubusercontent.com/willsql4food/acb_kb/dev/Git/VisualStudio/VS-login-button.png

[vsAccounts]: https://raw.githubusercontent.com/willsql4food/acb_kb/dev/Git/VisualStudio/VS-accounts.png

[vsAllAccounts]: https://raw.githubusercontent.com/willsql4food/acb_kb/dev/Git/VisualStudio/VS-all-accounts.png

[vsInstallDataTools]: https://raw.githubusercontent.com/willsql4food/acb_kb/dev/Git/VisualStudio/VS-install-data-tools.png

[vsGitKeychain]: https://learn.microsoft.com/en-us/visualstudio/ide/work-with-github-accounts?view=vs-2022

[GitSSO]: https://docs.github.com/en/enterprise-cloud@latest/authentication/authenticating-with-saml-single-sign-on/about-authentication-with-saml-single-sign-on

[gitCloneDoc]: https://git-scm.com/docs/git-clone
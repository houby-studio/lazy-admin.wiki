You will learn how to use Lazy Admin as user in the following pages.

You can either read the short overview on this page or you can read detailed pages about each component on the following pages. Or you can do both.

# Navigation

* [Complete overview - Short guide](#Complete-overview)
* [Login Page](Login-Page)
* [Scripts Page](Scripts-Page)
* [Settings Page](Settings-Page)
* [About Page](About-Page)
* [Workflows](Workflows)
* [How to Install CredentialManager Module](How-to-Install-CredentialManager-Module)
* [How to Install PowerShell Core](How-to-Install-PowerShell-Core)

# Complete overview

Lazy Admin is an application, which allows you to use functions and scripts easily, without dealing with console. It is still mainly application for administrators or helpdesk operators. Depending on commands defined by your PowerShell developer, actions performed within Lazy Admin still may have big impact on your environment and your company. You should always use Lazy Admin with caution and be fully informed by experienced coworkers or consultants.

## Login page

When you launch Lazy Admin, you will land on Login Page. You can enter your credentials for privileged account, which will be used to perform administrative tasks on computers or other resources within your company. If you already launched Lazy Admin with privileged account, you can skip loggin by toggling **Login button** with **Skip button** on the side of the button. If you skip login, certain commands may be unavailable, because PowerShell session cannot be created on your computer, which may be utilized by some commands.  
If you have installed CredentialManager module on your computer, your credentials can be saved in [Windows Credential Manager](https://support.microsoft.com/en-us/help/4026814/windows-accessing-credential-manager), meaning you do not have to enter your credentials again on your next Lazy Admin launch. If you change your password, you can either change it in Credential manager, or hit **Change user button** to enter your new credentials.

You can also change display language on Login Page.

If you need [more information about Login Page, you can read them on **Login Page** wiki page](Login-Page).

## Scripts Page

After you log in the Lazy Admin, you will see table of scripts you can run. Each commands is displayed in separate row, displaying its icon, commands name, friendly name, description and help and launch buttons.

If you press **Help button**, external help will be loaded from defined URL. If no URL is defined, description will be shown instead.

When you click **Launch button** for certain command, Parameters dialog will pop up. There, you can specify parameters, which will be used for chosen command. Each paramter contains information about its name, type and whether it is required or optional parameter. Parameters can be on of the following types: 

* String
* Number
* ScriptBlock
* Switch
* Boolean
* Select
* Multiselect

Additionaly, Parameters dialog can contain buttons for online services login and read-only parameters from previous steps.

After you launch your commands, you may be presented with Confirmation dialog, which prompts you to review your final command before execution. You can set visibility of this dialog on [Settings Page](Settings-Page#always-require-confirmation-before-script-execution).

When your commands launches, you may be presented with Progress dialog, which shows you current output of PowerShell's console. You can set visibility of this dialog on [Settings Page](Settings-Page#always-display-script-progress).

After receiving end of output from PowerShell's process, Results dialog will be shown. Results may be displayed either as raw text or in table, depending on whether the results are parsable as JSON or not.

You may also encounter workflow commands, which allow you to chain commands together, passing results from previous commands to another. When workflow command is used, you will be able to transition to next workflow's step by pressing **Arrow** button on Results dialog, optionally allowing you to choose one or multiple results from table results.

Each command you run is saved to history. History tab can be accessed by pressing **History button**, which is located on the right of the **Search bar** in the title bar. History tab allows you to view results or run command again, prelaoding parameters from previous run.

**Search bar** allows you to filter both **Scripts table** and **History table**. Scripts can be also filtered based on Definition file they belong to in the Application's left menu, accessed via **Menu icon** on the left of the **Search bar**.

If you need [more information about Scripts Page, you can read them on **Scripts Page** wiki page](Scripts-Page). We highly recommend to read all information for this page, as it is crucial part of the application.

## Settings Page

Settings Page can be accesed with **Settings** button from Application's left menu.

## About Page

About Page can be accesed with **About** button from Application's left menu.
# Issue Template plugin

<!-- TOC -->

- [Issue Template plugin](#issue-template-plugin)
  - [Information page on Redmine.org](#information-page-on-redmineorg)
  - [Install / Uninstall](#install--uninstall)
  - [Table information](#table-information)
  - [Permission Settings (as Redmine Admin)](#permission-settings-as-redmine-admin)
  - [Enabled Issue Templates as Project Module](#enabled-issue-templates-as-project-module)
  - [Usage & Screenshots](#usage--screenshots)
    - [Use templates](#use-templates)
    - [Create/Edit templates](#createedit-templates)
    - [Manage project templates](#manage-project-templates)
    - [Use parent's templates at the subproject](#use-parent's-templates-at-the-subproject)
    - [Change Template order](#change-template-order)
    - [Default template setting](#default-template-setting)
    - [Global template setting](#global-template-setting)
  - [CI Setting](#ci-setting)
  - [Feedback](#feedback)

<!-- /TOC -->

This is a plugin to generate and use issue templates, and its objective is to **support user's issue creation work**.

## Information page on Redmine.org

- <http://www.redmine.org/plugins/issue_templates>

## Install / Uninstall

Please see **README.md**.

## Table information

- [Table information](./TableInfo)

## Permission Settings (as Redmine Admin)

Now, this plugin works as a project module, and three permissions are defined.

- Show template
- Edit template
  - Right to create/edit templates.
- Manage template
  - Right to add help message for templates, such as usage of templates.

**Note**: These templates are available only for its project.
**Note**: Only Redmine administrator can set permissions for issue templates.

![Permission](img/permission.png)

## Enabled Issue Templates as Project Module

Now, this plugin works as a project module.
So, the project manager needs to check this plugin at the project module settings page for activation.

![Project Module](img/set-as-project-module.png)

## Usage & Screenshots

### Use templates

User who has "show templates" permission can use templates when creating an issue.
First, enable, selectable templates related to the tracker are shown as a pulldown menu.

Select template from pulldown, ajax request is posted and template body is loaded into the issue description field.

![Use template](img/use_template1.png)

NOTE: Since templates are associated with a tracker, that template pulldown menu I changed if the tracker is changed at the new issue page. And if the selected tracker has no associated templates, issue template pulldown is blank. ( only "---" text is shown.)

![Template pulldown](img/template-pulldown-is-blank.png)

### Create/Edit templates

To access create / edit templates menu, click "Issues" or "New Issue" project tab, and you can see the menu at the sidebar.

Click "Add template" and the form for creating template will be shown.

And each template is related to some tracker, so that if you change tracker of new issue, template pulldown is also reloaded and updated related to the tracker.

![Go to Menu](img/gotomenu.png)

![Add template](img/add-template.png)

**Note**: This is not shown without "show templates" permission.

### Manage project templates

Now, this is optional setting.
Who has manage template permission can set custom help messages for template usage on his/her project.

This help message will be shown on the "New Issue" page, beside template pulldown.

![Manage templates](img/manage-template.png)

Here is a screenshot of custom template help message.

![Template help](img/template-help.png)

### Use parent's templates at the subproject

You can inherit templates from the parent project.

1. Marked the template which is defined parent project  

<img src="https://www.redmine.org/attachments/download/10179/inherit-templates.png" width="400">

2. Check the ``Inherit templates`` flag on.

- Enabled to use "Issue template" module at the subproject.
- Go to the setting page for the above subproject's template setting.
- Check ``Inherit templates`` flag on.

<img src="https://www.redmine.org/attachments/download/11445/template-option.png" width="400">

Then you can use templates which defined at the parent project.

### Change Template order

In case a tracker has some related templates, you can reorder the template on the index page.

### Default template setting

If a template marked as default, template text will be loaded when the tracker is changed on creating the issue page.

For example, *Bug* tracker has 3 templates and "Bug3 default" template is marked as default.

![Template list](img/template-list.png)

At the new issue page, when the user selects Bug tracker, soon default template text is appended to the description field.

![Load default template](img/load-default-template.png)

### Global template setting

Administrators can make global templates from Administration menu, and associate global templates with each project.

![Global template](img/global-template.png)

## CI Setting

- [CI setting](./Test---CI-setting)

## Feedback

- Feedback would be appreciated. You can send from issue tracker on bitbucket or tracker on this project.
- Translations, UI idea, CSS are also appreciated.

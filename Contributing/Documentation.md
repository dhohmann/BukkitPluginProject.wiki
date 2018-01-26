# Plugin Documentation

## Content
* [README](#readmemd)

## README.md
Each plugin should contain a README file at its root directory. 
It will automatically display on GitHub and will make it easier to show visitors the main features and purpose.

### Structure

```markdown
# ExamplePlugin
The purpose of this plugin is to show you the basic structure of this README file. 
The document starts with a shout overview about the main purpose of the plugin. 
Of curse, the text can include the basic features, but it should be a summary. 
After reading a user should know if the plugin is useful for him.

## Features
### Plugin Documentation rules
This plugin provides basic examples for the documentation of plugins. 

## Commands
Commands can be documented inside a table or via a textual description. 
The documentation should include usage, purpose, needed permissions and type of allowed sender (server or player).

**Command** | **Aliases** | **Description**         | **Usage**            | **Permissions** | **Player** | **Server**
----------- | ----------- | ----------------------- | -------------------- | --------------- | ---------- | ----------
/doc        |             | Document information    | /doc                 |                 | X          | - 
/doclist    | /list       | Lists all doc files     | /doclist             | example.list    | -          | X

### /doc
Displays the documentation for the plugin. Can only be used by **players** and requires **no permissions**.

## Version History

### Version 0.1
* Added readme structure

```

### Example of a README
***
> # ExamplePlugin
> The purpose of this plugin is to show you the basic structure of this README file. 
> The document starts with a shout overview about the main purpose of the plugin. 
> Of curse, the text can include the basic features, but it should be a summary. 
> After reading a user should know if the plugin is useful for him.

> ## Features
> ### Plugin Documentation rules
> This plugin provides basic examples for the documentation of plugins. 

> ## Commands
> Commands can be documented inside a table or via a textual description. 
> The documentation should include usage, purpose, needed permissions and type of allowed sender (server or player).

> **Command** | **Aliases** | **Description**         | **Usage**            | **Permissions** | **Player** | **Server**
> ----------- | ----------- | ----------------------- | -------------------- | --------------- | ---------- | ----------
> /doc        |             | Document information    | /doc                 |                 | X          | - 
> /doclist    | /list       | Lists all doc files     | /doclist             | example.list    | -          | X

> ### /doc
> Displays the documentation for the plugin. Can only be used by **players** and requires **no permissions**.

> ## Version History

> ### Version 0.1
> * Added readme structure

***


## API Documentation
The API documentation is created using JavaDoc.


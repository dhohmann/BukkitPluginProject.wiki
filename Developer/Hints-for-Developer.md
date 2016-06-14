[**HOME**](https://github.com/dhohmann/BukkitPluginProject/wiki) > Hints-for-Developer

**Default Plugin Project**

After downloading the repository you can find a project named *BukkitDefaultProject* (in Eclipse) or *BukkitLib_1.9.2* (in Explorer). This project contains the server JAR, the JavaDoc location for Eclipse and a default plugin project. Please do not change it. If you want to create a new plugin, you can copy the default project.

**Plugin Project Content**

The source folder have to contain various files. The most important files are the plugin.yml containing general plugin information (e.g. version, commands, name, ...) and the config.yml file. The last one can be used by the user for configurations.

**Classpath Eclipse**

When you are about to push your changes, please make sure that all libraries you are using are accessible for everyone. If not, please do not push the file(s) *.classpath*.
> If you are not using the default project, please push your *.classpath*-file once (right after project creation)

**New Branch for Plugin**

For every separate plugin you should create a new branch in GitHub using the master branch as the parent branch. Please use a meaningful name.

**Steps for Development**

The content of this paragraph references to Eclipse. If you are not using this IDE, it will not work this way.

If you create a plugin project using the default project, please follow the following steps.

1. Copy the default plugin project into your workspace.
2. Rename the new project (Alt + Shift + R).
3. Push your plugin with all containing files to the repository.
4. Add the craftbukkit JAR to the classpath.
5. Develop your plugin. Make sure that you do not push classpath again except when everyone have access to the used library.

If you create a plugin project from scratch please push your new project after the creation.

If you have to push your classpath after you have changed it, remove the entry of the craftbukkit JAR.

**Clean code**

Please make sure that you are programming clean code. Nobody wants to read Spaghetti code or code without or with to many comments.

Clean Code:

* Meaningful names
* Precise and descriptive comments
* JavaDoc if needed
* Unique namespace
* Formatted code



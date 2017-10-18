This page explains the installation and usage of the new, refactored version of the Dawn Web Project. The project is divided into backend / rest packages and frontend packages. If you also want to use the graphical editor, please also have a look at the [DawnWeb-Draw2d](https://github.com/Cooperate-Project/DawnWeb-Draw2d) project.

## Installation
1. **Download** and install Eclipse (Neon 3) Modeling Tools from the [Eclipse website](http://www.eclipse.org/).
2. Use the [provided](https://github.com/Cooperate-Project/DawnWeb/blob/master/EclipseInstallation_Neon.p2f) installation file to **install** required software.
3. **Download** the [Cooperate CDO Server](https://github.com/Cooperate-Project/CooperateModelRepository). More information about CDO Servers can be found [here](https://wiki.eclipse.org/Setting_up_a_CDO_Server).
4. **Checkout** the DawnWeb project from github. If you also want to use the graphical editor, also checkout the [DawnWeb-Draw2d](https://github.com/Cooperate-Project/DawnWeb-Draw2d) project.
   - _**Important**_: Make sure that they are located in the same workspace folder. The strucutre should look like this:
      - Workspace Folder
         - DawnWeb
         - DawnWeb-Draw2d

   The frontend project does currently use static relative links.
5. _Optional_: Use bower to **update** third party libraries. This is optional because they are already included in the DawnWeb-Draw2d project.
6. **Import** all projects into your Eclipse workspace
7. **Configure** DawnWeb
   - Adjust the parameters in [DawnServerConfig](https://github.com/Cooperate-Project/DawnWeb/blob/master/bundles/de.cooperateproject.cdo.dawn.rest/src/de/cooperateproject/cdo/dawn/session/DawnServerConfig.java) according to your CDO server
8. Start DawnWeb
   - Use the existing Eclipse Launcher configuration
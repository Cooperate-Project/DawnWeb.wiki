## Preliminaries
1. Setup CDO server
   * [General manual](https://wiki.eclipse.org/Setting_up_a_CDO_Server)
   * [Cooperate CDO Server](https://github.com/Cooperate-Project/CooperateModelRepository)
2. Start CDO server
3. Setup Eclipse
   * Download [Eclipse Mars Modeling](https://www.eclipse.org/downloads/packages/eclipse-modeling-tools/mars2) edition
   * Install required bundles via [installation file](https://github.com/Cooperate-Project/DawnWeb/blob/master/EclipseInstallation_Mars.p2f)
4. Import projects
   * Checkout projects
   * Run maven build via `mvn clean verify`
     * This is necessary to initialize the `org.draw2d` bundle.
     * Attention: Before running the build, ensure that you have [bought a license](http://www.draw2d.org/draw2d/community.html) for Draw2D
   * Import all projects into your Eclipse workspace
5. Configure DawnWeb
   * Adjust the parameters in [DawnServerConfig](https://github.com/Cooperate-Project/DawnWeb/blob/master/bundles/org.eclipse.emf.cdo.dawn.web/src/org/eclipse/emf/cdo/dawn/web/DawnServerConfig.java) according to your CDO server
6. Start DawnWeb
   * Use the existing [Eclipse Launcher](https://github.com/Cooperate-Project/DawnWeb/blob/master/bundles/org.eclipse.emf.cdo.dawn.web/DawnHTTPServer.launch) configuration

## Working with Diagrams
1. Create a diagram on the CDO server
   * Follow the instructions of [this screencast](https://www.youtube.com/watch?v=iU21I4-ZxiQ) on how to configure the CDO repository and add a new Papyrus Diagram
   * Create a class diagram
   * Do NOT create multiple diagrams in a single Papyrus modeling file because DawnWeb will always select the first diagram only
2. Open DawnWeb in your browser
   * The URL will be http://localhost:8080/diagram?type=draw2d&pluginid=**PLUGINID**&path=**MODELPATH**
   * The plugin id determines the type of diagram and the rendering technique to be used
     * Acore: `org.eclipse.emf.cdo.dawn.examples.acore.diagram.dawn.web`
     * Papyrus Class: `de.cooperateproject.dawnweb.figures.papyrus.clazz`
   * The model path is the path to the `.notation` file
     * do not prepend a slash
     * example: firstFolder/secondFolder/model.notation
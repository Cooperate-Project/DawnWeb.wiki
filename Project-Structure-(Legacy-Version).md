[![Component Diagram of DawnWeb](http://plantuml.com/plantuml/svg/dP8nRiCm34LtdOB87WuTCtJe1LeK1J8K7XZfnvLhMm8bmt62thsEaJG12hI6HmwF__E1KUodbA3Li_hIjrBJKzUw6cb59qFq7hHasDh714QpP-i2E-bRxh4hYFcHjjYzedLGA6seIqZ_SLmbTYhzWojeVS-RC-d0DeG8bOoeeOBD4ta6zxxi58cZn46xnBQMux7uCmy7QU9u3uiD2dPUIfNcTeFvCYPU9RnzU7Nq8fe7sgh4iSMzY4lfwpYsoo4F4LMQrYoeFXcSBMj3EEJHLJBBxwMbaMOsynDmMpAznOnd-kNrmdu3)](http://plantuml.com/plantuml/svg/dP8nRiCm34LtdOB87WuTCtJe1LeK1J8K7XZfnvLhMm8bmt62thsEaJG12hI6HmwF__E1KUodbA3Li_hIjrBJKzUw6cb59qFq7hHasDh714QpP-i2E-bRxh4hYFcHjjYzedLGA6seIqZ_SLmbTYhzWojeVS-RC-d0DeG8bOoeeOBD4ta6zxxi58cZn46xnBQMux7uCmy7QU9u3uiD2dPUIfNcTeFvCYPU9RnzU7Nq8fe7sgh4iSMzY4lfwpYsoo4F4LMQrYoeFXcSBMj3EEJHLJBBxwMbaMOsynDmMpAznOnd-kNrmdu3)

## Original plugins

* org.eclipse.emf.cdo.dawn.web
  * Servlets and business logic to query diagrams and initiate the rendering
* org.eclipse.emf.cdo.dawn.web.js.draw2d
  * Basic common rendering logic for dawn
* org.eclipse.emf.cdo.dawn.examples.acore.diagram.dawn.web
  * Rendering scripts and figures for Acore diagrams
  * Fragment for `org.eclipse.emf.cdo.dawn.web.js.draw2d`
* de.cooperateproject.dawnweb.figures.papyrus.clazz
  * Rendering scripts and figures for Papyrus class diagrams
  * Fragment for `org.eclipse.emf.cdo.dawn.web.js.draw2d`

## Third party wrappers
* org.draw2d
  * GPL, has to be bought
  * javascript files not included in this repository
* org.prototypejs
  * MIT
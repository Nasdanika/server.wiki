Nasdanika SCA
====

NSF features a model/diagram editor for creating executable models of interconnected service components. The graphical notation was inspired by the Service Component Architecture notation, and runtime model execution was created to be similar to OSGi component/service wiring. Nasdanika SCA models can be stored in XMI format and/or in a CDO repository.

### Installation
Open Help > Install New Software, enter ``http://www.nasdanika.org/server/repository`` into "Work with" text field, and then check "Nasdanika SCA Modeler".

![install](sca_install.png)

### Modeling
You'll need Eclipse modeling edition, or you should install Sirius into an existing Eclipse installation.

Create a modeling project, or convert other type of project to a modeling project - right click on the project, select Configure > Convert to Modeling project. Then open File > New wizard and select Nasdanika/Nasdanika SCA Model.

![new_model_wizard](sca_model_wizard.png)

Switch to the Modeling Perspective, right-click on the project and then on "Viewpoints Selection" menu item. Check "Nasdanika SCA" and click OK.

![viewpoint_selection](sca_viewpoint_selection.png)

Then open the new model file, right-click on the root composite and select New Representation > new Composite diagram.

![sca_new_representation](sca_new_representation.png)

Enter a new diagram name and click OK. The new empty diagram will open in the editor.

![sca_empty_diagram](sca_empty_diagram.png)

The diagram will also appear in the model explorer view under the composite and under ``representations.aird`` file.

![diagrams in the model explorer](sca_diagrams_in_the_model_explorer.png)

#### Notation

![sca_notation](sca_notation.png)



Work in progress: scopes, persistence 
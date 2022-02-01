# SPARQL window

The SPARQL window is the main window of _**"Spalod Qgis plugin"**_, this is the first window you will see when you open the plugin:
![Unicorn MainWindow](./unicornImages/SPARQL/sparqlMainWindow1.jpg)

_**Query Text Edit**_ is one of the most important features of the Spalod plugin. In this text editor, you can write your own query, load a query template or even load a previous query that you saved in the plugin.

![Query](./unicornImages/SPARQL/sparqlMainWindowQueryTextEdit.jpg)

The query will change in accordance with your selected endpoint and your chosen concept but as you will see further down in the wiki the _**Query Text Edit**_ is reactive to most of the features in the _**SPARQL Window**_.

Another important feature that stands alongside the _**Query Text Edit**_ are the _**Concept View Tabs**_

![Concept view](./unicornImages/SPARQL/sparqlMainWindowGeoTreeView.jpg)

There are three different tabs

1. As you can see there are a lot of features but don't worry we will go through them step by step. The first feature we need to look at is _**"Select Endpoint"**_.

![endpoint select](./unicornImages/SPARQL/sparqlMainWindowChooseTripleStore.jpg)

_**"Select Endpoint"**_. is a list of Triple Stores click on the combo box and the list will unfold:

![List](./unicornImages/SPARQL/selectEndpointDefold.jpg)

You can select your endpoint in this list by clicking on a Triple store's name(wiki data in this example).

You can also  choose an endpoint via the _**"Quick Add Endpoint"**_ feature to do so, just select _**"Unicorn"**_ in the menu bar then its submenu will appear, in that sub-menu select _**"Endpoint"**_ then in _**"Endpoint"**_ select  _**"Quick Add Endpoint"**_ :

![selectEndpoint](./unicornImages/SPARQL/QuickAddEndpoint.jpg)

Once you have selected _**"Quick Add Endpoint"**_ this window should appear:

![Config.Triplstore](./unicornImages/SPARQL/configTrplStore.jpg)

Enter the TripleStore's name and URL and then click on _**"Quick Add"**_,
you can also check the _**"Add triple store permanently"**_ check the box if you wish to add your triple store on the plugin forever.

2. In the same _**Endpoint**_ sub menu you will find the _**Load Graph**_ feature.

![Load graph](./unicornImages/SPARQL/endpointLoadGraph.jpg)

If you select _**Load Graph**_ the following dialog will pop up :

![load graph dlg](./unicornImages/SPARQL/loadGraph.jpg)

If you wish to load your graph from a file then just click on _**Load From File**_ this will then open your file directory:

![](./unicornImages/Interlink/schoolttlInterlink.jpg)

3. To convert your _**"TTL"**_ files to _**"CRS"**_ first go to the _**Unicorn**_ menu, then go into the SPARQL submenu and select Convert TTL CRS.

![](./unicornImages/SPARQL/convertTtlCrs.jpg)

This window will pop up:

![](./unicornImages/SPARQL/convertTtlCrsDlg.jpg)

First, click on _**"Load TTL File"**_ this will open your file directory just select the _**"TTL"**_ file you want to convert.
There are two active check boxes _**WKT Literals**_ and _**"WKB Literals"*_ you can check one or both.

Choose your Target Projection:

![target](./unicornImages/SPARQL/convertTtlCrsTarget.jpg)

Then click on start convert, then name and save your converted file.

4. You can add specific layers by selecting a concept in the concept view :

![select concept](./unicornImages/SPARQL/selectConcept.jpg)

 Now in the plugin just click on the _**"Add Layer"**_ button.

![Add Layer](./unicornImages/SPARQL/sparqlMainWindowAddLayerButton.jpg)

Your layer should appear in QGIS.

![](./unicornImages/SPARQL/layerView.jpg)

5. You can load any layer that you added.

You first need to go to the _**"load layer"**_ button.
![](./unicornImages/SPARQL/sparqlMainWindowLoadLayerConvertToTTL.jpg)


then choose the layer you want to load.

![](./unicornImages/SPARQL/selectLayer.jpg)

then click on load layers.

From here once you have selected your layer you can also export your layer to a _**TTL**_ file by clicking on the _**Export Loaded Layer as TTL**_ button.

This will open your file directory.

![](./unicornImages/SPARQL/convertToTTL.jpg)

Name your TTL file and then click on the _**"Save"**_ button.

6. To save your query locate the save query button, it will have a text bar where you can name your query.

![](./unicornImages/SPARQL/sparqlMainWindowQueryNameAndSaveQuery.jpg)

First name your query and then click on the _**"Save Query"**_ button.

you can then load your query:

![](./unicornImages/SPARQL/sparqlMainWindowLoadQuery.jpg)

first select your query :

![](./unicornImages/SPARQL/querySelect.jpg)

Once you have chosen which query you want to load click on the _**"Load Query"**_ button. This will directly change your query.

The unicorn plugin also provides a selection of query templates, to access them simply go to the _**"Query Template**"_  Combobox and choose a template :

![](./unicornImages/SPARQL/templateSelection.jpg)
![](./unicornImages/SPARQL/sparqlMainWindowQueryTemplates.jpg)

The query should directly change.

7. This plugin also allows you to constrain layers by BBOX to do this click on the _**"Contstrain by BBOX"**_ button.

![](./unicornImages/SPARQL/sparqlMainWindowConstraintByBBOXButton.jpg)

This will open the BBOX window :

![](./unicornImages/SPARQL/bboxDLG.jpg)

Once you are in this window click on the _**"Select BBOX"**_ button, then create your
BBOX on the map :

![](./unicornImages/SPARQL/bboxMap.jpg)

Then click on _**"Apply BBOX"**_

![](./unicornImages/SPARQL/bboxQueryResult.jpg)

Then click on the _**"Add Layer"**_ button, this will launch the query.

![](./unicornImages/SPARQL/bboxLoadingScreen.jpg)

Normally your layer should appear in QGIS:

![](./unicornImages/SPARQL/layerQgis.jpg)


Click [here](https://github.com/Cprudhomme/Splalod_qgis_plugin/wiki) to go back to the main page!

## Enrichment window
We will be demonstrating with an example that requires some additional plugins so if you wish to recreate this exact example here are their names :
"**QuickOSM**" and "**QuickMapServices**"_ .




3. On the _**"SPARQLing Unicorn"**_ >plugin's MainWindow go to the menu and >select Unicorn:
  ![QgisMainPage](./unicornImages/Enrichment/unicornMenu.jpg)

4. In the _**"Unicorn"**_ menu select _**Enrichment**_, the _**Enrichment Window**_ will pop up :
  ![Enrichment Window](./unicornImages/Enrichment/enrichmentLoadLayer.jpg)
Make sure that you have selected a layer and then just click on the _'**Load Layer**'_ button.

5. Once you've clicked on the load layer button, the Enrichment table should look like this: :
![Enrichment table](./unicornImages/Enrichment/enrichmentTable.jpg)

6. The image below some parts of the _"**Enrichment table**"_ have been surrounded by a colourful box, to highlight them.
![enrichmentTable highlight](./unicornImages/Enrichment/enrichmentTablecolour.jpg)

###### Blue box:
* The tables different columns:
      * EnrichmentConcept
      * TripleStore
      * Strategy
      * Content
      * ID columns
      * ID Property
      * ID Domain
      * Language

  ###### Red box
* Clickable cell
 * When clicked opens the _"**concept search**"_ dialog, in this dialog you Search a Concept and select the TripleStore where you want your search to be done :
        ![Concept search](./unicornImages/Enrichment/EnrichmentConceptSearch.jpg)

  ###### Green box
 * Clickable _"list"_ cells


7. Next you need to click on the _"**What to enrich?**"_ button, this will open up another dialog:
   ![What to enrich dlg](./unicornImages/Enrichment/WhatToEnrich.jpg)
   then click on _"**Search Concept**"_ the _"**concept search**"_ dialog will pop up.

  ![Concept search](./unicornImages/Enrichment/EnrichmentConceptSearch.jpg)


8. Click on Search Concept when you are in the "search concept" dialog in this example: __"**school**"__, you also have to select your Triple Store, in our example, we are using Wikidata. Then select your concept in the _**"Search Results"**_ table :

  ![Concept search](./unicornImages/Enrichment/EnrichConceptSearchschool.jpg)

In this example we chose concept _"***school (Q3914)*"_, once you have selected your concept click on _"**Apply**"_. This action will bring you back to the _"**What To Enrich**"_ dialog, once there make sure that you have the right _"**ID Concept**"_ and that you have the correct triple store. Click on _**Search Properties for Enrichment**_ and then select your property in the "Search Results" Table.

![WTE search results](./unicornImages/Enrichment/WhatToEnrichSearchResults.jpg)

Click on "Apply" to confirm your choice.

This should have added a new row at the bottom of the enrich table with your property in it:
 ![New row](./unicornImages/Enrichment/WhatToEnrichResults.jpg)

9. Now you can change the properties by clicking on the _**"List Cells"**_
  ![Property change](./unicornImages/Enrichment/enrichPropertyChange.jpg)
  As you can see in our example we have chosen _**"name"**_ under the _**ID Column**_ and we have typed _**"en"**_ under the _**"Language"**_ column.

10. After you have changed your properties click on the _**"Start Enrichment"**_ Button and you should get a similar result to the one below :

![Enrichment Result](./unicornImages/Enrichment/startEnrichmentResults.jpg)

As you can see in the red box the plugin was able to gather some information.

11. Then click on _**"Add enriched layer"**_ the _**"Enrichment Window"**_ should close and _**"QGIS"**_ will load your layer it should normally appear in your layers on _**"QGIS"**_ but if they don't go to the _**"Layer menu"**_ and click on _**"Attributes Table"**_:

![Attribute Table](./unicornImages/Enrichment/attributeTable.jpg)

And you should be able to find the same results as in your _***" Enrichment Window"*_:

![Results](./unicornImages/Enrichment/attributeTableResults.jpg)

Click [here](https://github.com/Cprudhomme/Splalod_qgis_plugin/wiki) to go back to the main page!
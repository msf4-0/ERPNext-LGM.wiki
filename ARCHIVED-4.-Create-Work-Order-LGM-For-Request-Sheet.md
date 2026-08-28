1. Click the button `Create Work Order LGM` on the top right corner of the request sheet. It should bring you to the work order document straight away.

2. A table of weights should appear at the bottom of the document. The table consists of all the ingredients gathered from all the stages. 

* If you are creating a new work order from the work order list, please select the request sheet you wish to create the work order, then save the document. A table should appear upon saving.

3. Fill up the workstation. Workstation should be the place the ingredients get weighed. 

4. To get the weight of the ingredient, first, weigh the ingredient on a weighing scale, then click the row you wish to get the weight, and click the button `Get Weight`. 

5. Refresh the document to see the changes.

6. When all the ingredients are weighed, click `Submit` on the top right corner to submit the document. After submitting the document, a button `Create Job Cards LGM` will appear on the top right corner.

* Note: Do make sure to set up the settings correctly. Follow the [guide here](https://github.com/msf4-0/ERPNext-LGM/wiki/6.-Guide-to-Set-Up-Weight-Fetching-from-Node%E2%80%90RED-to-ERPNext) to set up settings for the weight fetching from Node-RED.

* Note: Upon submitting the work order, a `Stock Entry` record is automatically created to let ERPNext know that the ingredients are already fetched from `Stores` warehouse to `Work In Progress` warehouse.
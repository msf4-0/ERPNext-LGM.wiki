1. Before weighing the ingredients, make sure Node-RED is set up and the weighing machine is connected to a PC through a cable. Then, inside Node-RED, 
locate the node COM8, and edit the `Serial Port` by clicking the pencil icon, then click the search icon beside the `Serial Port`. The weighing machine should be found immediately. After that, click `Update` on the top right corner. The weighing mahchine is set up.

2. Before deploying the Node-RED flow, the API key from ERPNext is needed to insert the data from Node-RED to ERPNext. Go to `Settings` at the top right corner of the page, then click `My Settings`, scroll all the way down and find the section `API Access` and `Generate Keys`.

3. The API keys in ERPNext contains two parts: `API Key` and `API Secret`. Save the `API Secret` token somewhere safe as it cannot be viewed or regenerated again. Refresh the page, and `API Key` will appear beside `API Secret`. 

4. In Node-RED, locate a node called `REST-API`. The node contains multiple key fields to be filled in: `msg.url` and `Authorization`. 

* For `Authorization`, fill in the generated API keys in this format `API Key:API Secret`.
![image](https://github.com/msf4-0/ERPNext-LGM/assets/119063674/25942fac-8fad-4cec-9fc2-738b53a92152)

* The format of the `msg.url` is `https://IPv4:8000/method`. Put the Wi-Fi address in the `IPv4`. To find your Wi-Fi address, open a terminal and type in `ipconfig`. Under `Wireless LAN adapter Wi-Fi`, look for `IPv4 address`, as shown in the picture above. 

5. Once the keys are typed in, click `Deploy` on the top right corner to restart the Node-RED flow. 

6. Turn on the weighing scale. On the Node-RED website, first set the zero error of the weighing scale, then type in the work order number, the ingredient name, and desired ingredient weight. Start measuring the ingredient weight.

7. After the ingredient weight is measured, click `Add to table` to send the data to ERPNext, and go back to Node-RED flow to monitor the response message of the debug node connected to `REST-API`. 

* If the response message should be `found`, indicating ERPNext has received and recorded the weight in the `Work Order LGM` doctype. Go back to ERPNext and refresh the work order form to see the ingredient weight being recorded in the table. 

8. Once all the weights have been measured, the form can be submitted. After that, on the top right corner of the work order, a button `Create Job Card LGM` can be clicked to automatically create job cards for the current work order.
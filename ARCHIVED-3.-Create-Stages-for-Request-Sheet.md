1. Select the request sheet that should be linked with the stage to be created in the `Request Sheet Link` field.

2. Tick the `Is First Stage` if the stage to be created is the first stage of mixing for the request sheet. 
* If the stage to be created is not the first stage, select the previously created stage in the `Previous Stage Link` field.
* Select the appropriate stage number in the select field `Select Stage Number`.

3. Check the mixer type that the stage is using (`Two Roll Mill` or `Internal Mixer`).

3.1. If `Internal Mixer` is checked, fields regarding internal mixer details will appear. Select the appropriate mixer and fill in the remaining details for the mixer section.

3.2. If `Two Roll Mill` is checked, fields regarding two roll mill details will appear. Select the appropriate two roll mill.  
* `Masterbatch Weight` should be used to specify the weight of the masterbatch. It is different from the `Two Roll Mill Capacity`. This is used when the masterbatch is created with internal mixer first, then two roll mill is used to further mix the masterbatch with different ingredients.

4. Upon selecting the mixer to be used for the stage, the `Ingredient Table` should be filled up first.

4.1. Add a row, then click the `Ingredient` cell. User should be able to search for the ingredient. Select the desired ingredient, and the ingredient density should be automatically fetched.

4.2. Repeat step 4.1. until all the ingredients are added into the table.

5. Upon filling up the `Ingredient Table`, `Formulation Parts Table` should be filled up subsequently. 

5.1. Add a row, then click the triangle at the end of the row. A dialog should appear.

5.2. Select the number of recipes the ingredient is going to be used. Then, fill up the formulation parts of each recipe for the respective ingredient. 

![Screenshot from 2024-02-07 15-51-30](https://github.com/msf4-0/ERPNext-LGM/assets/119063674/b00f297c-3e08-421b-bddc-c1ad94cb94c3)
* Note: If there are 4 recipes in total, and ingredient X is not used in recipe 1, the number of recipes should still be 4, as shown in the image above.

6. If both tables are filled up correctly, both tables should have equal number of rows. 

7. Save the document. Upon saving, multiple tables should appear beneath the `Formulation Parts Table` and `Ingredient Table`. Those tables are the individual recipe weight tables, and a total weight table. 

8. Scroll down and find a table called `Mixing Instruction`. The left column is the condition to execute the instruction (time is up or temperature is reached), the right column is the instruction itself.

9. Upon filling the instruction table, save the document once more, and submit the document.

10. Upon submitting the document, new items are automatically created. These items are called masterbatch items. For each stage and each recipe the system will create a masterbatch item dedicated to the recipe. If the request sheet name is `RS-01`, stage name is called `Stage-1`, then the first recipe masterbtach item is called `RS-01-STAGE-1-MB-1`, subsequent ones are called `RS-01-STAGE-1-MB-2`, `RS-01-STAGE-1-MB-3` etc.
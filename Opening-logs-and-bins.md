![image](https://github.com/user-attachments/assets/1ac090c7-729a-44e7-b9e3-fa60bf945448)
* Tune WG? - Check to enable WG tuning
* Tune MAF? - Check to enable MAF tuning
* Tune Ignition? - Check to enable tuning ignition tables based on knock
* SWG? - Check if SWG is used, otherwise flow factor tables are used
* S50 / A05 / V30 - Select based on the file format of the bin. One must be selected. Other formats not currently supported (but I am working on a way for unique formats to enter their own addresses, or read them from an XDF in the future.
* Output results to CSV? - If checked a results.csv file will be created for each table output. This will be saved in the same folder as the logs.

Once configured click CONTINUE

![image](https://github.com/user-attachments/assets/6b53e835-a53b-4e23-a010-bf8536137380)
* Select one or multiple logs. Currently logs must be in the same folder and also have the same PID list.
_Recommend to select as many as you have as long as the important parts of your tune have not changed. More data is usually better in this case._


![image](https://github.com/user-attachments/assets/f6435743-2987-4cd7-91da-a4b5f334ae1d)
* Select the bin that you want to apply changes to. Usually this is the bin that was used to get the logs.

![image](https://github.com/user-attachments/assets/89c5581c-9b3c-4a31-9f0d-d327b0f42e42)
* If you have an incorrect, or missing, variable in your logs this prompt will appear
* Select the correct logged PID from the list to pair with the variable requested ("BOOST" in this example, so "Boost (psi)" should be selected).
* If you do not log the variable requested please click the top value (in this example it is shown as "Wrong (Units)"). _Be aware if the PID is required for a function (WG, MAF or Ignition) that function will not work_
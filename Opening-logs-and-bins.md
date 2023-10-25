![image](https://github.com/yakboyslim/YakTuner/assets/58483496/1675fb41-01bc-4818-80c1-b6c22caa9710)
* Tune WG? - Check to enable WG tuning
* Tune MAF? - Check to enable MAF tuning
* Tune Ignition? - Check to enable tuning ignition tables based on knock
* Edit WG Axis? - Enabling this will output a plot of WG data, and allow selection of new axis values if desired
* SWG? - Check if SWG is used
* S50 / A05 - Select based on the file format of the bin. One must be selected. Other formats not currently supported (but I am working on a way for unique formats to enter their own addresses, or read them from an XDF in the future.
* Output results to CSV? - If checked a results.csv file will be created for each table output. This will be saved in the same folder as the logs.

Once configured click CONTINUE

![image](https://github.com/yakboyslim/YakTuner/assets/58483496/281ab4e2-2acd-428c-b4fd-07af0e994b24)
* Select one or multiple logs. Currently logs must be in the same folder and also have the same PID list.
_Recommend to select as many as you have as long as the important parts of your tune have not changed. More data is usually better in this case._


![image](https://github.com/yakboyslim/YakTuner/assets/58483496/2ae8a30e-6503-45ba-85a9-c7526a979063)
* Select the bin that you want to apply changes to. Usually this is the bin that was used to get the logs.

![image](https://github.com/yakboyslim/YakTuner/assets/58483496/06eba26f-05f7-49d3-a9d6-ef1e736f9667)
* If you have an incorrect, or missing, variable in your logs this prompt will appear
* Select the correct logged PID from the list to pair with the variable requested ("BOOST" in this example, so "Boost (psi)" should be selected).
* If you do not log the variable requested please click the top value (in this example it is shown as "Wrong (Units)"). _Be aware if the PID is required for a function (WG, MAF or Ignition) that function will not work_
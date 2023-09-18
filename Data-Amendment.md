![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

<p align="center">
    <img src="images/9-amendments.svg" alt="Image"/>
</p>

### Report Amendment

In exceptional cases, data providers may have to make changes to data confirmed in the EFSA Scientific Data Warehouse already in status _**Accepted DWH**_. For these cases, there is the option _**Amend**_ in the TSE reporting tool.

The ![](images/amend-icon.png) _**Amend**_ button allows the data provider to correct data which were already in status _**Accepted DWH**_.

After clicking the _**Amend**_ button, the user (1) updates the existing records that need to be changed and then proceeds with the steps of (2) checking, (3) sending and (4) submitting. More details are given later in the corresponding sections.

Every time a report or multiple reports are amended, the tool creates a new version of the report and automatically sends and uploads into the DCF only the amended records via a new dataset. The dataset with the changes implemented should be submitted and accepted via the MicroStrategy platform in order to reach the status _**Accepted DWH**_.

- Please note that single or multiple reports can be **submitted for amendment only** via the menu **File** -> **Submit report amendments**.
- Please note that if the first amended single or multiple reports do not reach the status ‘Accepted in DWH’, you cannot proceed with a second round of amendments (e.g., amendments were performed and sent for July, August, September and by accident October was not included when it should have beenn).
    !["Figure 1 File menu \"Submit report amendments\""](images/Submit_Report_Ammendments.png "Figure 1 File menu \"Submit report amendments\" " )
    <center><u><b>Figure 1</b></u>: <i>File menu "Submit report amendments"</i></center>
    Below is an example of a user that performs amendments of Report A and B:

  - User selects File -> Open report -> Report A
    1. User clicks on Amend button 
    2. User performs changes
    3. User clicks on Check button
        - If no errors, then TSE will disable Send and Submit buttons
        - If errors are found, then the user must fix the errors before proceeding
    4. User closes the report via File -> Close report
  - User selects File -> Open report -> Report B 
    - Performs steps 1-4 of previous bullet
  - User selects File -> Submit report amendments 
  
    - TSE tool displays the list of data collections with amended reports (*Figure 2*)
    !["Figure 2 Selection of a data collection with amended reports"](images/Selection_of_a_Data_Collection_with_Amended_Reports.png "Figure 2 Selection of a data collection with amended reports" )<center><u><b>Figure 2</b></u>: <i>Selection of a data collection with amended reports</i></center>

    - User selects a data collection
        - For the selected data collection the TSE tool will display all the reports with amended records (*Figure 3*) and aggregate them to a new report which will be sent to DCF.
        !["Figure 3 Sending/Submitting a single or multiple report amendments"](images/Sending_Submitting_a_Single_or_Multiple_Report_Amendments.png "Figure 3 Sending/Submitting a single or multiple report amendments")
    <center><u><b>Figure 3</b></u>: <i>Sending/Submitting a single or multiple report amendments</i></center>

    - From then on, the user can proceed with the steps of sending and submitting a report as explained in the corresponding [sections](Report-Submission).


<p>&nbsp;</p>
<table style="border: none;border-collapse: collapse;width:646pt;">
    <tbody>
        <tr>
            <td style='color:black;font-size:32px;font-weight:700;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:30.0pt;width:263pt;'><b>Employee<\b></td>
            <td style="color:black;font-size:15px;font-weight:400;font-style:normal;text-decoration:none;font-family:Calibri, sans-serif;text-align:general;vertical-align:bottom;border:.5pt solid windowtext;border-left:none;width:383pt;"><br></td>
        </tr>
        <tr>
            <td style="color:black;font-size:15px;font-weight:700;font-style:normal;text-decoration:none;font-family:Calibri, sans-serif;text-align:center;vertical-align:middle;border:.5pt solid windowtext;height:15.0pt;border-top:none;">Method</td>
            <td style="color:black;font-size:15px;font-weight:700;font-style:normal;text-decoration:none;font-family:Calibri, sans-serif;text-align:center;vertical-align:bottom;border:.5pt solid windowtext;border-top:none;border-left:none;">Description</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public Employee(String name, double baseSalary)</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should construct a new employee object and take in two parameters, one for the name of the user and one for their base salary</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public double getBaseSalary()</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should return the employee&apos;s current salary</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public String getName()</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should return the employee&apos;s current name</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public int getEmployeeID()</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should return the employee&apos;s ID. The ID should be issued on behalf of the employee at the time they are constructed. The first ever employee should have an ID of &quot;1&quot;, the second &quot;2&quot; and so on</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public Employee getManager()</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should return a reference to the Employee object that represents this employee&apos;s manager</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public boolean equals(Employee other)</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should return true if the two employee IDs are the same, false otherwise</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public String toString()</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should return a String representation of the employee that is a combination of their id followed by their name. Example: &quot;1 Kasey&quot;</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public String employeeStatus()</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should return a String representation of that Employee&apos;s current status. This will be different for every subclass of Employee</td>
        </tr>
        <tr>
            <td style="color:black;font-size:15px;font-weight:400;font-style:normal;text-decoration:none;font-family:Calibri, sans-serif;text-align:general;vertical-align:bottom;border:.5pt solid windowtext;height:15.0pt;border-top:none;"><br></td>
            <td style="color:black;font-size:15px;font-weight:400;font-style:normal;text-decoration:none;font-family:Calibri, sans-serif;text-align:general;vertical-align:bottom;border:.5pt solid windowtext;border-top:none;border-left:none;"><br></td>
        </tr>
        <tr>
            <td style='color:black;font-size:32px;font-weight:700;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:30.0pt;border-top:none;'><b>TechnicalEmployee<\b></td>
            <td style="color:black;font-size:15px;font-weight:400;font-style:normal;text-decoration:none;font-family:Calibri, sans-serif;text-align:general;vertical-align:bottom;border:.5pt solid windowtext;border-top:none;border-left:none;"><br></td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public TechnicalEmployee(String name)</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Has a default base salary of 75000</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public String employeeStatus()</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should return a String representation of this TechnicalEmployee that includes their ID, name and how many successful check ins they have had. Example: &quot;1 Kasey has 10 successful check ins&quot; BusinessEmployee Method Header Description</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public BusinessEmployee(String name)</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Has a default salary of 50000</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public double getBonusBudget()</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should establish a running tally of the remaining bonusBudget for the team this employee supports. How that budget is determined will depend on which type of Business Employee it is</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public String employeeStatus()</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should return a String representation of this BusinessEmployee that includes their ID, name and the size of their currently managed budget. Example: &quot;1 Kasey with a budget of 22500.0&quot;</td>
        </tr>
        <tr>
            <td style="color:black;font-size:15px;font-weight:400;font-style:normal;text-decoration:none;font-family:Calibri, sans-serif;text-align:general;vertical-align:bottom;border:.5pt solid windowtext;height:15.0pt;border-top:none;"><br></td>
            <td style="color:black;font-size:15px;font-weight:400;font-style:normal;text-decoration:none;font-family:Calibri, sans-serif;text-align:general;vertical-align:bottom;border:.5pt solid windowtext;border-top:none;border-left:none;"><br></td>
        </tr>
        <tr>
            <td style='color:black;font-size:32px;font-weight:700;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:30.0pt;border-top:none;'><b>SoftwareEngineer<\b></td>
            <td style="color:black;font-size:15px;font-weight:400;font-style:normal;text-decoration:none;font-family:Calibri, sans-serif;text-align:general;vertical-align:bottom;border:.5pt solid windowtext;border-top:none;border-left:none;"><br></td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public SoftwareEngineer(String name)</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should start without access to code and with 0 code check ins</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public boolean getCodeAccess()</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should return whether or not this SoftwareEngineer has access to make changes to the code base</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public void setCodeAccess(boolean access)</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should allow an external piece of code to update the SoftwareEngieer&apos;s code privileges to either true or false</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public int getSuccessfulCheckIns()</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should return the current count of how many times this SoftwareEngineer has successfully checked in code</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public boolean checkInCode()</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should check if this SoftwareEngineer&apos;s manager approves of their check in. If the check in is approved their successful checkin count should be increased and the method should return &quot;true&quot;. If the manager does not approve the check in the SoftwareEngineer&apos;s code access should be changed to false and the method should return &quot;false&quot;</td>
        </tr>
        <tr>
            <td style="color:black;font-size:15px;font-weight:400;font-style:normal;text-decoration:none;font-family:Calibri, sans-serif;text-align:general;vertical-align:bottom;border:.5pt solid windowtext;height:15.0pt;border-top:none;"><br></td>
            <td style="color:black;font-size:15px;font-weight:400;font-style:normal;text-decoration:none;font-family:Calibri, sans-serif;text-align:general;vertical-align:bottom;border:.5pt solid windowtext;border-top:none;border-left:none;"><br></td>
        </tr>
        <tr>
            <td style='color:black;font-size:32px;font-weight:700;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:30.0pt;border-top:none;'><b>Accountant<\b></td>
            <td style="color:black;font-size:15px;font-weight:400;font-style:normal;text-decoration:none;font-family:Calibri, sans-serif;text-align:general;vertical-align:bottom;border:.5pt solid windowtext;border-top:none;border-left:none;"><br></td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public Accountant(String name)</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should start with a bonus budget of 0 and no team they are officially supporting</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public TechnicalLead getTeamSupported()</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should return a reference to the TechnicalLead that this Accountant is currently supporting. If they have not been assigned a TechnicalLead null should be returned</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public void supportTeam(TechnicalLead lead)</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should allow a reference to a TechnicalLead to be passed in and saved. Once this happens the Accountant&apos;s bonus budget should be updated to be the total of each SoftwareEngineer&apos;s base salary that reports to that TechnicalLead plus 10%. For example, if the TechnicalLead supports 2 SoftwareEngineers, each with a salary of 75000, the Accountant&apos;s budget should be 150000 + 15000 for a total of 165000</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public boolean approveBonus(double bonus)</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should take in a suggested bonus amount and check if there is still enough room in the budget. If the bonus is greater than the remaining budget, false should be returned, otherwise true. If the accountant is not supporting any team false should be returned.</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public String employeeStatus()</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should return a String representation of this Accountant that includes their ID, name, the size of their currently managed budget and the name of the TechnicalLead they are currently supporting. Example: &quot;1 Kasey with a budget of 22500.0 is supporting Satya Nadella&quot;</td>
        </tr>
        <tr>
            <td style="color:black;font-size:15px;font-weight:400;font-style:normal;text-decoration:none;font-family:Calibri, sans-serif;text-align:general;vertical-align:bottom;border:.5pt solid windowtext;height:15.0pt;border-top:none;"><br></td>
            <td style="color:black;font-size:15px;font-weight:400;font-style:normal;text-decoration:none;font-family:Calibri, sans-serif;text-align:general;vertical-align:bottom;border:.5pt solid windowtext;border-top:none;border-left:none;"><br></td>
        </tr>
        <tr>
            <td style='color:black;font-size:32px;font-weight:700;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:30.0pt;border-top:none;'><b>TechnicalLead<\b></td>
            <td style="color:black;font-size:15px;font-weight:400;font-style:normal;text-decoration:none;font-family:Calibri, sans-serif;text-align:general;vertical-align:bottom;border:.5pt solid windowtext;border-top:none;border-left:none;"><br></td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public TechnicalLead(String name)</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should create a new TechnicalLead that is a Manager. The TechnicalLead&apos;s base salary should be 1.3 times that of a TechnicalEmployee. TechnicalLeads should have a default head count of 4.</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public boolean hasHeadCount()</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should return true if the number of direct reports this manager has is less than their headcount.</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public boolean addReport(SoftwareEngineer e)</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should accept the reference to a SoftwareEngineer object, and if the TechnicalLead has head count left should add this employee to their list of direct reports. If the employee is successfully added to the TechnicalLead&apos;s direct reports true should be returned, false should be returned otherwise</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public boolean approveCheckIn(SoftwareEngineer e)</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should see if the employee passed in does report to this manager and if their code access is currently set to &quot;true&quot;. If both those things are true, true is returned, otherwise false is returned</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public boolean requestBonus(Employee e, double bonus)</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should check if the bonus amount requested would be approved by the BusinessLead supporting this TechnicalLead. If it is, that employee should get that bonus and true should be returned. False should be returned otherwise</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public String getTeamStatus()</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should return a String that gives insight into this Manager and all their direct reports. It should return a string that is a combination of the TechnicalLead&apos;s employee status followed by each of their direct employee&apos;s status on subsequent lines. If the TechnicalLead has no reports it should print their employee status followed by the text &quot; and no direct reports yet &quot;. Example: &quot;10 Kasey has 5 successful check ins and no direct reports yet&quot;. If the TechnicalLead does have reports it might look something like &quot;10 Kasey has 5 successful check ins and is managing: /n 5 Niky has 2 successful check ins&quot;</td>
        </tr>
        <tr>
            <td style="color:black;font-size:15px;font-weight:400;font-style:normal;text-decoration:none;font-family:Calibri, sans-serif;text-align:general;vertical-align:bottom;border:.5pt solid windowtext;height:15.0pt;border-top:none;"><br></td>
            <td style="color:black;font-size:15px;font-weight:400;font-style:normal;text-decoration:none;font-family:Calibri, sans-serif;text-align:general;vertical-align:bottom;border:.5pt solid windowtext;border-top:none;border-left:none;"><br></td>
        </tr>
        <tr>
            <td style='color:black;font-size:32px;font-weight:700;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:30.0pt;border-top:none;'><b>BusinessLead<\b></td>
            <td style="color:black;font-size:15px;font-weight:400;font-style:normal;text-decoration:none;font-family:Calibri, sans-serif;text-align:general;vertical-align:bottom;border:.5pt solid windowtext;border-top:none;border-left:none;"><br></td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public BusinessLead(String name)</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should create a new BusinessLead that is a Manager. The BusinessLead&apos;s base salary should be twice that of an Accountant. They should start with a head count of 10.</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public boolean hasHeadCount()</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should return true if the number of direct reports this manager has is less than their headcount.</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public boolean addReport(Accountant e, TechnicalLead supportTeam)</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should accept the reference to an Accountant object, and if the BusinessLead has head count left should add this employee to their list of direct reports. If the employee is successfully added to the BusinessLead&apos;s direct reports true should be returned, false should be returned otherwise. Each time a report is added the BusinessLead&apos;s bonus budget should be increased by 1.1 times that new employee&apos;s base salary. That employee&apos;s team they are supporting should be updated to reflect the reference to the TechnicalLead given. If the employee is successfully added true should be returned, false otherwise.</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public boolean requestBonus(Employee e, double bonus)</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; Should check if the bonus amount requested would fit in current BusinessLead&apos;s budget. If it is, that employee should get that bonus, the BusinessLeader&apos;s budget should be deducted and true should be returned. False should be returned otherwise</td>
        </tr>
        <tr>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;height:15.75pt;border-top:none;'>&nbsp;public boolean approveBonus(Employee e, double bonus)</td>
            <td style='color:black;font-size:16px;font-weight:400;font-style:normal;text-decoration:none;font-family:"Times New Roman", serif;text-align:general;vertical-align:middle;border:.5pt solid windowtext;border-top:none;border-left:none;'>&nbsp; This function should look through the Accountants the BusinessLead manages, and if any of them are supporting a the TechnicalLead that is the manager of the Employee passed in then the Accountant&apos;s budget should be consulted to see if the bonus could be afforded. If the team can afford the bonus it should be rewarded and true returned, false otherwise</td>
        </tr>
    </tbody>
</table>
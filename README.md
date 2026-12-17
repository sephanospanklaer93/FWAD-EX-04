EX-04 Slot Time Table using CSS and HTML
21/11/2026
AIM

To write a html webpage page to display your slot timetable.

ALGORITHM

STEP 1
Create a Django-admin Interface.

STEP 2
Create an App inside the Django project.

STEP 2
Create a static folder uder the created App and insert HTML code.

STEP 3
Create a simple table using <table> tag in html with the relevant attributes.

STEP 4
Add rows using table row tag.

STEP 5
Add your course schedule using table tag.

STEP 6
Execute the program using runserver command.

PROGRAM
```
<html>
    <head>
        <title>TIME TABLE</title>
    </head>
    <body>
        <center>
            <img src="logo.png"
             width="750"
             title="Saveetha Engineering College"
             height="150">
        <h2>SLOT TIME SCHEDULE - SEPHANO SPANKLAER S (26011253)</h2>
        </center>
        <center>
            <table border="5" cellpadding="5" cellspacing="2" bgcolor="CadetBlue">
            <tr bgcolor="olivedrab" text-color="white" align="center">
                <th>Day/Time</th>
                <th>Monday</th>
                <th>Tuesday</th>
                <th>Wednesday</th>
                <th>Thursday</th>
                <th>Friday</th>
                <th>Saturday</th>
            </tr>
            <tr bgcolor="cadetblue" align="center">
                <td bgcolor="olivedrab">08:00 - 09:30</td>
                <td colspan="3" align="center">FREE SLOT</td>
                <td>COM</td>
                <td>COM</td>
                <td>PYT</td>
            </tr>
            <tr bgcolor="CadetBlue" align="center">
                <td bgcolor="olivedrab">09:45 - 11:15</td>
                <td>FREE SLOT</td>
                <td>CMA</td>
                <td>FREE SLOT</td>
                <td>PYT</td>
                <td>FREE SLOT</td>
                <td>FWAD</td>
            </tr>
            <tr bgcolor="CadetBlue" align="center">
                <td bgcolor="olivedrab">11:15 - 13:00</td>
                <td colspan="6" align="center">LUNCH</td>
            </tr>
            <tr bgcolor="CadetBlue" align="center">
                <td bgcolor="olivedrab">13:15 - 14:45</td>
                <td>FREE SLOT</td>
                <td>CMA</td>
                <td colspan="2" align="center">FREE SLOT</td>
                <td>FWAD</td>
                <td>FWAD</td>
            </tr>
            <tr bgcolor="CadetBlue" align="center">
                <td bgcolor="olivedrab">15:00 - 16:30</td>
                <td>DE</td>
                <td>PYT</td>
                <td>BEEE</td>
                <td>DE</td>
                <td>EDM</td>
                <td>EDM</td>
            </tr>
            </table>

            <br>
            <br>

            <table border="10" cellpadding="10" cellspacing="1">
            <th>S.No</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
            </tr>
            <tr align="center">
                <td>1.</td>
                <td>19AI414</td>
                <td>Fundamentals of Web Application Development (FWAD)</td>
            </tr>
            <tr align="center">
                <td>2.</td>
                <td>19MA201</td>
                <td>Calculus and Matrix Algebra (CMA)</td>
            </tr>
            <tr align="center">
                <td>3.</td>
                <td>19EE305</td>
                <td>Basic Electrical, Electronics and Measurement Engineering (BEEE)</td>
            </tr>
            <tr align="center">
                <td>4.</td>
                <td>19EE404</td>
                <td>Digital Electronics (DE)</td>
            </tr>
            <tr align="center">
                <td>5.</td>
                <td>19AI301</td>
                <td>Python Programming (PYT)</td>
            </tr>
            <tr align="center">
                <td>6.</td>
                <td>19EN101</td>
                <td>Communicative English (COM)</td>
            </tr>
            <tr align="center">
                <td>7.</td>
                <td>19AI302</td>
                <td>Engineering Design and Modelling (EDM)</td>
            </tr>
        </table>
    </center>
    </body>
</html>

```
OUTPUT
<img width="989" height="1024" alt="image" src="https://github.com/user-attachments/assets/ee4b19a8-ca3e-4386-bdb9-0c4730d7ac24" />

RESULT

The program for creating slot timetable using basic HTML tags is executed successfully.



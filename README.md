# Ex04 Time Table
## Date:22/10/2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```
<html>
<Title>Time Table</Title>
<body>
  <img src="logo.png" >
<h1 align="Center"><u>Time Table SARAVANAN MANI (26018165)</u></h1>
<table width="600pix" cellpadding="10" border="1" bgcolor="lightblue" align="center">
<thead>
<tr>
<th bgcolor="#FFD700"><b>Timing</b></th>
<th bgcolor="#FFD700"><b>Mon</b></th>
<th bgcolor="#FFD700"><b>Tue</b></th>
<th bgcolor="#FFD700"><b>Wed</b></th>
<th bgcolor="#FFD700"><b>Thur</b></th>
<th bgcolor="#FFD700"><b>Fri</b></th>
<th bgcolor="#FFD700"><b>Sat</b></th>
</tr>
</thead>
<tr>
<th bgcolor="#FFD700"><b>8:00 - 9:30</b></th>
<th>Statistics</th>
<th>EDM</th>
<th>Statistics</th>
<th>Python</th>
<th>Comp.Arch</th>
<th>Python</th>
</tr>
<tr>
<th bgcolor="#FFD700"><b>9:45 - 11:15</b></th>
<th>Python</th>
<th>EDM</th>
<th>Free</th>
<th>German</th>
<th>Free</th>
<th>German</th>
</tr>
<tr>
<th bgcolor="#FFD700"><b>11:30 - 12:15</b></th>
<th>Mentor Meet</th>
<th colspan="5">Lunch</th>
</tr>
<tr>
<th bgcolor="#FFD700"><b>12:15 - 1:00</b></th>
<th>Free</th>
<th colspan="5">Mentor Meet</th>
</tr>
<tr>
<th bgcolor="#FFD700"><b>1:15 - 2:45</b></th>
<th>Free</th>
<th>FWAD</th>
<th>Free</th>
<th>FWAD</th>
<th>Free</th>
<th>Comp.Arch</th>
</tr>
<tr>
<th bgcolor="#FFD700"><b>3:00 - 4:30</b></th>
<th>EMPD</th>
<th>Free</th>
<th>FWAD</th>
<th>Free</th>
<th>Free</th>
<th>EMPD</th>
</tr>

<table width="600pix" cellpadding="10" border="1" align="center">
<br>
<br>
<thead>
<tr>
<th bgcolor="lightblue"><strong>S.No.</strong></th>
<th bgcolor="lightblue"><strong>Subject Code</strong></th>
<th bgcolor="lightblue"><strong>Subject Name</strong></th>
</tr>
</thead>
<tr>
<th>1.</th>
<th>19MA211</th>
<th>Statistics and Numerical Methods(S&NM)</th>
</tr>
<tr>
<th>2.</th>
<th>19AI301</th>
<th>Python Programming(python)</th>
</tr>
<tr>
<th>3.</th>
<th>19GE626</th>
<th>German Language A1 Basic(German)</th>
</tr>
<tr>
<th>4.</th>
<th>ECA</th>
<th>SCOFT Mentor Meet</th>
</tr>
<tr>
<th>5.</th>
<th>19AI414</th>
<th>Fundamentals of Wed Application Development</th>
</tr>
<tr>
<th>6.</th>
<th>19AI302</th>
<th>Engineering Design and Modelling(EDM)</th>
</tr>
<tr>
<th>7.</th>
<th>19CS305</th>
<th>Computer Architecture(CA)</th>
</tr>
<tr>
<th>8.</th>
<th>19MA303</th>
<th>Engineering Mechanics and Product Development</th>
</tr>
</body>
</html>

```
## OUTPUT
![alt text](image.png)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.

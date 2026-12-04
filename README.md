# Ex02 Time Table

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
~~~
<!DOCTYPE html>
<html>
<head>
    <title>Slot Timetable</title>
</head>
<body>
<h1 align="center">Bala Ganesh S 26010216</h1>
<h2 align="center">MY SLOT TIMETABLE</h2>

<table border="1" align="center" cellpadding="15">

<tr>
    <th>DAY</th>
    <th>8-9.30</th>
    <th>9.45-11.15</th>
    <th>11.15-1.15</th>
    <th>1.15-3</th>
</tr>

<tr>
    <td>Monday</td>
    <td>Python</td>
    <td>EDM</td>
    <td>Break</td>
    <td>Web</td>
</tr>

<tr>
    <td>Tuesday</td>
    <td>Web</td>
    <td>EDM</td>
    <td>Break</td>
    <td>Python</td>
</tr>

<tr>
    <td>Wednesday</td>
    <td>EDM</td>
    <td>Python</td>
    <td>Break</td>
    <td>Web</td>
</tr>

<tr>
    <td>Thursday</td>
    <td>Python</td>
    <td>Web</td>
    <td>Break</td>
    <td>EDM</td>
</tr>

<tr>
    <td>Friday</td>
    <td>Web</td>
    <td>Python</td>
    <td>Break</td>
    <td>EDM</td>
</tr>

</table>

</body>
</html>

~~~
## OUTPUT

<img width="1441" height="766" alt="image" src="https://github.com/user-attachments/assets/3cd2406d-0af1-4ed4-b060-9437f11e124d" />


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.

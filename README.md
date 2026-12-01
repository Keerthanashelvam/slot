# Ex04 Time Table
## Date:21-11-26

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
    <head>
        <title>timetable</title>
    </head>
    <body>
<centre>
        <img src="logo.png" height="128" width="1000">
        <table border="3" bgcolor="cyan" cellpadding="7" cellspacing="4">
        <h1>Class Slot table -(Keerthana) 26017907</h1>
    <tr bgcolor="red">
        <th>day/time</th>
        <th>Monday</th>
        <th>Tuseday</th>
        <th>Wednesday</th>
        <th>Thursday</th>
        <th>Friday</th>
        <th>Saturday</th>
    </tr>
    <tr>
        <td>8-10</td>
        <td>Python</td>
        <td>CA</td>
        <td>DE</td>
        <td>Python</td>
        <td>Python</td>
        <td>DE</td>
    </tr>
    <tr>
        <td>10-12</td>
        <td>CA</td>
        <td>Free slot</td>
        <td>Free slot</td>
        <td>Free slot</td>
        <td>Free slot</td>
        <td>FWAD</td>
    </tr>
    <tr>
        <td>12-1</td>
        <td>Lunch break</td>
        <td>Lunch break</td>
        <td>Lunch break</td>
        <td>Lunch break</td>
        <td>Lunch break</td>
        <td>Lunch break</td>
    </tr>
    <tr>
        <td>1-3</td>
        <td>Free slot</td>
        <td>Calculus</td>
        <td>Free slot</td>
        <td>CDS</td>
        <td>FWAD</td>
        <td>FWAD</td>
    </tr>
    <tr>
        <td>3-5</td>
        <td>Calculus</td>
        <td>EDM</td>
        <td>Free slot</td>
        <td>Free slot</td>
        <td>Free slot</td>
        <td>EDM</td>
    </tr>
        </table>
    <br>
<table border="3" bgcolor="lime" cellspacing="10" cellpadding="10">
    <tr>
        <th bgcolor="pink">S.No</th>
        <th bgcolor="pink">Subject code</th>
        <th bgcolor="pink">Subject name</th>
    </tr>
    <tr>
        <td>1</td>
        <td>19A1414</td>
        <td>Fundamentals of Web Application</td>
    </tr>
    <tr>
        <td>2</td>
        <td>19MA201</td>
        <td>Calculus And Matrix Algebra</td>
    </tr>
    <tr>
        <td>3</td>
        <td>19AI301</td>
        <td>Python Programming</td>
    </tr>
    <tr>
        <td>4</td>
        <td>19AI302</td>
        <td>Engineering Design and Modelling</td>
    </tr>
    <tr>
        <td>5</td>
        <td>19EE404</td>
        <td>Digital Electronics</td>
    </tr>
    <tr>
        <td>6</td>
        <td>19CS305</td>
        <td>Computer Architecture</td>
    </tr>
    <tr>
        <td>7</td>
        <td>19EY708</td>
        <td>Career Development Skills</td>
    </tr>
</table>
        </centre>
</body>
</html>

```


## OUTPUT
![alt text](<Screenshot (37).png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.

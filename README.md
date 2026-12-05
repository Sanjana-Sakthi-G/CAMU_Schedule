# Ex08 CAMU Schedule using Bootstrap
## Date: 05.12.2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<html>
    <head>
        <title>
            MY TIMETABLE SLOT
        </title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
     <body align="center">
        <table class="table table-bordered table-hover">
            <caption> SLOT TIMETABLE - Sanjana Sakthi G (26002950) </caption>
            <tr class="bg-primary">
                <th> Day/Time </th>
                <th> Monday </th>
                <th> Tuesday </th>
                <th> Wednesday </th>
                <th> Thurday </th>
                <th> Friday </th>
                <th> Saturday </th>                                                                                             
            </tr>
            <tr class="bg-warning">
                <th> 8 - 9:29 </th>
                <td> CA </td>
                <td> FCC </td>
                <td> FWAD </td>
                <td> MATH </td>
                <td> FCC </td>
                <td> MATH </td>
            </tr>
            <tr class="bg-warning">
                <th> 9:45 - 11:14 </th>
                <td> FWAD </td>
                <td> PY </td>
                <td> FREE SLOT </td>
                <td> PY</td>
                <td> PY  </td>
                <td> CA </td>
            </tr>
            <tr class="bg-warning">
               <th> 11:15 - 1:14 </th>
                <td colspan="6"> LUNCH </td> 
            </tr>
            <tr class="bg-warning">
                <th> 1:15 - 2:44 </th>
                <td> FREE SLOT </td>
                <td> FWAD </td>
                <td colspan="4"> FREE SLOT </td>
            </tr>
            <tr class="bg-warning">
                <th> 3 - 4:30  </th>
                <td colspan="4"> FREE SLOT </td>
                <td> BEEE </td>
                <td> FREE SLOT </td>
            </tr>
        </table>
        <br><br>
        <table class="table table-bordered table-hover">
            <tr class="bg-primary">
                <th> S .NO </th>
                <th> Subject Code </th>
                <th> Subject Name</th>
            </tr>
            <tr class="bg-warning">
                <th> 1. </th>
                <th> 19AI414 </th>
                <th> Fundamentals od web application (FWAD) </th>
            </tr>
            <tr class="bg-warning">
                <th> 2. </th>
                <th> 19CS305 </th>
                <th> Computer Architecture (CA) </th>
            </tr>
            <tr class="bg-warning">
                <th> 3. </th>
                <th> 19CS547 </th>
                <th> Fundamental of Cryptocurrency (FCC) </th>
            </tr>
            <tr class="bg-warning">
                <th> 4. </th>
                <th> 19AI301 </th>
                <th> Python Programming (PY) </th>
            </tr>
            <tr class="bg-warning">
                <th> 5. </th>
                <th> 19MA201 </th>
                <th> Calculus and Matrix (MATH) </th>
            </tr>
            <tr class="bg-warning">
                <th> 6 </th>
                <th> 19EE305 </th>
                <th> Basic Electrical, Electronics And Measurement Engineering (BEEE) </th>
            </tr>
        </table>
    </body>
</html>

```

## OUTPUT:

![alt text](image.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.

# Ex04 Time Table
## Date:28/11/2026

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
<!DOCTYPE html>
<html> 
<head>
    <title>Timetable</title>
</head>            
<title>Google <div class="Timetable"></div></title>
    <body> 
     <center> 
     <img src="/logo.png" height="150" width="800">
     </center>
      <h3 align="center">  SLOT TIME TABLE - STUDENT NAME ( ROLL NO. ) </h3>
        <table align="center" border="5" cellpadding="6" cellspacing="2" bgcolor="cyan">
        <tr>
          <th bgcolor="yellow">Day</th>    
          <th bgcolor="yellow">8-10</th>
          <th bgcolor="yellow">10-12</th>
          <th bgcolor="yellow">12-1</th>
          <th bgcolor="yellow">1-3</th>
          <th bgcolor="yellow">3-5</th>
        </tr>
        <tr>
           <th bgcolor="yellow">MONDAY </th>
           <td>FREE SLOT  </td>
           <td>WEB APP    </td>
           <td rowspan="6">L<br>U<br>N<br>C<br>H </td>
           <td>PYTHON     </td>
           <td>FREE SLOT  </td>
        </tr>
        <tr>
            <th bgcolor="yellow">TUESDAY  </th>
            <td>FREE SLOT </td>
            <td>STATISTICS</td>
            <td>ENGLISH   </td>
            <td>FREE SLOT </td>
         </tr> 
         <tr>
            <th bgcolor="yellow">WEDNESDAY </th>
            <td>FREE SLOT </td>
            <td>FREE SLOT </td>
            <td>MENTOR    </td>
            <td>FREE SLOT </td>
         </tr> 
         <tr>
            <th bgcolor="yellow">THURSDAY  </th>
            <td>MACHINE   </td>
            <td>STATISTICS</td>
            <td>ENGLISH   </td>
            <td>FREE SLOT </td>
         </tr>
          <tr>
            <th bgcolor="yellow">FRIDAY    </th>
            <td>MACHINE   </td>
            <td>PYTHON    </td>
            <td>C PROGRAM  </td>
            <td>FREE SLOT </td>
         </tr>
         <tr>
            <th bgcolor="yellow">SATURDAY  </th>
            <td>STATISTICS</td>
            <td>C PROGRAM  </td>
            <td>FREE SLOT </td>
            <td>WEB  APP  </td>
         </tr>
        </table>
        <br> 
        <table border="5" cellpadding="7" cellspacing="2" align="center">
         <tr>
           <th><h4>S.NO</h4></th>    
           <th><h4>SUBJECT CODE </h4></th>
           <th><h4>SUBJECT NAME </h4></th>
         </tr>
         <tr>
            <th>1.</th>
            <td>4S3-1</td>
            <td>PYTHON PROGRAMMING  </td>
         </tr>
         <tr>
             <th>2.</th>
             <td>4V1-2</td>
             <td>COMMUNICATION ENGLISH  </td>
          </tr> 
          <tr>
             <th>3.</th>
             <td>4I3-1</td>
             <td>INTRODUCTION TO MACHINE LEARNING  </td>
          </tr> 
          <tr>
             <th>4.</th>
             <td>4L1-1</td>
             <td>FUNDAMENDALS OF C PROGRAMMING  </td>
          </tr>
           <tr>
             <th>5.</th>
             <td>4M3-1</td>
             <td>STATISTICS AND NUMERICALS METHODS  </td>
          </tr>
          <tr>
             <th>6.</th>
             <td>6J1-1</td>
             <td>FUNDAMENDALS OF WEB APPLICATION DEVELOPMENT   </td>
          </tr>
         </table>   
    </body>
</html>
```


## OUTPUT

<img width="1920" height="993" alt="Screenshot (504)" src="https://github.com/user-attachments/assets/7f3000c7-227a-4c53-af36-48bbeef75786" />

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
>>>>>>> 5b07615b495742f7435a0af8cb26c62aaf14ed6f

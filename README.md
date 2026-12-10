EX-04 Slot Time Table using CSS and HTML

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
{% load static %}
<!DOCTYPE html>
<html>
<head>
    <title>Slot Time Table</title>
    <link rel="stylesheet" href="{% static 'style.css' %}">
</head>
<body>
<div class="box">
    <h1>SAVEETHA ENGINEERING COLLEGE</h1>
    <p class="sub">Approved by AICTE | Affiliated to Anna University</p>

    <table class="tt">
        <caption>SLOT TIME TABLE - ISHANTH PRIYAN R V (26018959)</caption>
        <tr>
            <th>Day/Time</th><th>Monday</th><th>Tuesday</th>
            <th>Wednesday</th><th>Thursday</th><th>Friday</th>
        </tr>
        <tr>
            <th>8-10</th>
            <td class="free">FREE SLOT</td><td class="free">WEB</td>
            <td class="free">DE</td><td>CDS</td><td>FREE SLOT</td>
        </tr>
        <tr>
            <th>10-12</th>
            <td>BEEE</td><td class="free">PYTHON</td>
            <td>FREE SLOT</td><td>PYTHON</td><td>PYTHON</td>
        </tr>
        <tr>
            <th>12-1</th>
            <td colspan="5" class="lunch">LUNCH</td>
        </tr>
        <tr>
            <th>1-3</th>
            <td class="free">FREE SLOT</td><td class="free">MATHS</td>
            <td>FREE SLOT</td><td>WEB</td><td>FREE SLOT</td>
        </tr>
        <tr>
            <th>3-5</th>
            <td class="free">MATHS</td><td class="free">FREE SLOT</td>
            <td>EMPD</td><td>EMPD</td><td>WEB</td>
        </tr>
    </table>

    <table class="sub-table">
        <tr><th>S.No.</th><th>Subject Code</th><th>Subject Name</th></tr>
        <tr><td>1</td><td>19AI414</td><td>Fundamentals of Web Application Development (FWAD)</td></tr>
        <tr><td>2</td><td>19EN612</td><td>Career Development Skills (CDS)</td></tr>
        <tr><td>3</td><td>19PH206</td><td>EMPD (PHY)</td></tr>
        <tr><td>4</td><td>19CY205</td><td>BEEE (PHY)</td></tr>
        <tr><td>5</td><td>19MA201</td><td>Calculus and Matrix Algebra (MAT)</td></tr>
        <tr><td>6</td><td>19EY701</td><td>Python (SS)</td></tr>
        <tr><td>6</td><td>19Ee701</td><td>DE (SS)</td></tr>
    </table>
</div>
</body>
</html>
```

OUTPUT

<img width="937" height="403" alt="Screenshot 2026-11-26 150953" src="https://github.com/user-attachments/assets/54939f38-5462-41ff-adc9-850f2a4c5b64" />
<img width="1155" height="527" alt="Screenshot 2026-12-10 152321" src="https://github.com/user-attachments/assets/27390424-acfa-47fd-b77a-26733c643e68" />


RESULT

The program for creating slot timetable using basic HTML tags is executed successfully.



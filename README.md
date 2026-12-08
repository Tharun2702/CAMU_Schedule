# Ex08 CAMU Schedule using Bootstrap
## Date:07/12/2026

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
<title>My Time Table</title>
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
       <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
       <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>git
<body>
<h3 align="center">TIME TABLE-Tharun.R (26016280)</h3>

<table class="table table-bordered" width="100%">

<tr class="bg-primary" height="50">
<th>DAY / TIME</th>
<th>MONDAY</th>
<th>TUESDAY</th>
<th>WEDNESDAY</th>
<th>THURSDAY</th>
<th>FRIDAY</th>
<th>SATURDAY</th>
</tr>

<tr class="bg-success" height="60">
<th>8:00 - 9:30</th>
<td>FREE SLOT</td>
<td>CE</td>
<td>FWAD</td>
<td>SNM</td>
<td>PY</td>
<td>FREE SLOT</td>
</tr>

<tr class="bg-danger" height="60">
<th>9:45 - 11:15</th>
<td>FWAD</td>
<td>EDM</td>
<td>PY</td>
<td>BEEM</td>
<td>SNM</td>
<td>FREE SLOT</td>
</tr>

<tr class="bg-warning" height="40">
<th>11.15-1.00</th>
<th colspan="6">LUNCH</th>
</tr>

<tr class="bg-info" height="60">
<th>1:15 - 3:00</th>
<td>FREE SLOT</td>
<td>FWAD</td>
<td>FREE SLOT</td>
<td>SNM</td>
<td>PY</td>
<td>FREE SLOT</td>
</tr>

<tr class="bg-primary" height="60">
<th>3:00 - 4:30</th>
<td>FREE SLOT</td>
<td>EDM</td>
<td>PY</td>
<td>BEEM</td>
<td>FREE SLOT</td>
<td>FREE SLOT</td>
</tr>

</table>

</body>
</html>
```

## OUTPUT:
![alt text](image.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.

# db-1code
//Connecting DB in php
<html>
<head>
<title>Connecting with Database </title>
</head>
<body>
<?php
$staruser="root";
$starpass="";
$stardb='staredudatabase';
$stardb= mysqli_connect("localhost",$staruser,$starpass,$stardb) or die ("Can not connect to the database right now");
echo"Established a connectivity with the database";
echo"Welcome to php connection with Database";
?>
</body>
</html>

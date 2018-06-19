
<html>
<head>
<title>Details Page</title>
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">

<!-- jQuery library -->
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>

<!-- Latest compiled JavaScript -->
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>
<style>
table, th,td {
    border: 1px solid black;
    border-collapse: collapse;
	margin-top:120px;
	color:blue ;
}
th{
    padding: 12px;
    text-align: center;
}
td{
    padding: 12px;
    text-align: center;color:black;
}
</style>
</head>
<body>
<div class ="container" style="width:58%">
<table>
	<tr>
		<th >Username</th>
		<th >Phone Number</th>
		<th >Email</th>
		<th >Update</th>
		<th >Delete</th>
	</tr>
<?php
$m = new MongoClient();
$db = $m->mydb;
$collection  =   $db->details;
$cursor  =  $collection->find();
foreach($cursor as $row)
{
	echo  "
        <tr>
            <td>".$row["username"]."</td>
	 <td>".$row["phno"]."</td>
            <td>".$row["email"]."</td>    
            <td><a href='edit.php?username=".$row["username"]."&phno=".$row["phno"]."&email=".$row["email"]."&type=edit'>Update</a></td>   
            <td><a href='edit.php?username=".$row["username"]."&phno=".$row["phno"]."&type=delete'>Delete</a></td>    
        </tr>";
}
?>
</table>
</div>

</body>
</html>
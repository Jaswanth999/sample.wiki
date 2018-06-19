
<html>
<head>
<title>Updation Page</title>
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">

<!-- jQuery library -->
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>

<!-- Latest compiled JavaScript -->
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>
<style>
table, th,td {
    border: 2px solid black;
    border-collapse: collapse;
	
	margin-top:1px;
	color:#F8F9F9  ;
	background-color:#5554;
}
th{
    padding: 15px;
    text-align: left;
}
form
{
width:100%;
}
</style>
</head>
<body>
<div class ="container" style="width:58%">
<div class="jumbotron" style="margin:70px">
<div class="panel panel-primary">
<div class="panel-heading">USERS DETAILS</div>
<table>
	<tr>
		<th style = "background-color:#F39C12 ">Username</th>
		<th style = "background-color:#F39C12 ">Phone Number</th>
		<th style = "background-color:#F39C12 ">Email</th>
		<th style = "background-color:#F39C12 ">Update</th>
		<th style = "background-color:#F39C12 ">Delete</th>
	</tr>
<?php	
		require 'connect.php';	
		$query=mysqli_query($con,"select distinct username,phno,email from users_details");
		/*if((!isset($_SESSION['user']))&&($_SESSION['url']="http://localhost/jaswanth/display_details.php"))
			{
				header('Location:display_details.php');
				exit();
			}
		else if(isset($_SESSION['user']))
		{	
			header('Location:main.php');exit();
			
		}*/
while ($row = mysqli_fetch_assoc($query))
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
</div>
</div>
</body>
</html>
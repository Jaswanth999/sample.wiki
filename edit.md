<?php
session_start();
?>
<html>
<head>
<title>Update Details</title>
 <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">

<!-- jQuery library -->
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>

<!-- Latest compiled JavaScript -->
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>
<style>
.error {color: #FF0000;}
form
{
margin-top:60px;
margin-left:0px;
}
</style>
</head>
<body>
<?php
require 'connect.php';
$username=$_GET['username'];
$phno=$_GET['phno'];
//print_r($_GET);
if($_GET['type']==="delete")
{
	
	$querydelete=mysqli_query($con,"delete  from users_details where username='$username' and phno='$phno' ");
	$query=mysqli_query($con,"select distinct username,phno,email from users_details");
	header('Location: display_details.php');
}
else if($_GET['type']==="edit")
{
$querydelete=mysqli_query($con,"delete  from users_details where username='$username' and phno='$phno' ");
	$query=mysqli_query($con,"select distinct username,phno,email from users_details");
$nameErr = $emailErr = $phnoErr =$passwordErr =$confirmErr= "";
$name = $email = $phno =$password=$confirm= "";
$error = false;
if ($_SERVER["REQUEST_METHOD"] == "POST")
 {
  if (empty($_POST["name"])) {
    $nameErr = "Name is required";
	$error = true;
  } else {
    $name = test_input($_POST["name"]);
  }
  if (empty($_POST["phno"])) {
    $phnoErr= "Please enter phone no";
	$error = true;
  } else {
    $phno = test_input($_POST["phno"]);
  }
  if (empty($_POST["email"])) {
    $emailErr = "Email is required";
	$error = true;
  } else {
    $email = test_input($_POST["email"]);
  }
   if (empty($_POST["password"])) {
    $passwordErr = "password is required";
	$error = true;
  } else {
    $password = test_input($_POST["password"]);
  }
   if (empty($_POST["confirm"])) {
    $confirmErr = "confirm is required";
	$error = true;
  } 
  //
  if($_POST['password']!== $_POST['confirm'])
	{
		$error = true;
		$confirmErr="Passwords do not match";
	}
		
if($error===false && !(empty($_POST['name'])))
{
	
	$query="insert into users_details(username,phno,email,password) values ('$name','$phno','$email','$password')";
	mysqli_query($con,$query);
	header('Location: display_details.php');
}
}  
}
function test_input($data) {
  $data = trim($data);
  $data = stripslashes($data);
  $data = htmlspecialchars($data);
  return $data;
}
?>
<div class ="container" style="width:58%">
<div class="jumbotron" style="margin:70px">
<div class="panel panel-primary">
<div class="panel-heading">Updation Form</div>
<div class="container">
<form method="post" action=" "> 
  <h5>update username:</h5> <input type="text" name="name" class="form-control" value="<?php echo $_GET['username'] ?>" >
  <span class="error"> <?php echo $nameErr;?></span>
  <br><br> <h5>Update phone number:</h5>
  <input type="text" name="phno" class="form-control" value="<?php echo $_GET['phno']?>" >
  <span class="error"> <?php echo $phnoErr;?></span>
  <br><br><h5>Update Email id:</h5>
  <input type="text" name="email" class="form-control" value="<?php echo $_GET['email']?>" >
  <span class="error"> <?php echo $emailErr;?></span>
  <br><br><h5>Update password:</h5>
  <input type="password" name="password" class="form-control" >
  <span class="error"> <?php echo $passwordErr;?></span>
  <br><br><h5>Confirm password:</h5>
   <input type="text" name="confirm" class="form-control" >
  <span class="error"> <?php echo $confirmErr;?></span>
  <br><br>
  <input type="submit" name="submit" value="Submit" class="btn btn-primary" ">  
</form>
</div>
<br><br>
</div>
</div>
</div>
</body>
</html>
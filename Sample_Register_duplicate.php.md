<!DOCTYPE HTML>  
<html>
<head>
<title>Signup Page</title>
 <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
<style>
.error {color: #FF0000;}
form
{
margin-top:60px;
margin-left:0px;
}
</style>
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">

<!-- jQuery library -->
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>

<!-- Latest compiled JavaScript -->
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>
</head>
<body>  

<?php
require 'connect.php';
// define variables and set to empty values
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
<div class="panel-heading">Registration Form</div>
<div class="container">
<form method="post" action="<?php echo htmlspecialchars($_SERVER["PHP_SELF"]);?>"> 
   <input type="text" name="name" class="form-control" placeholder="Enter username">
  <span class="error"> <?php echo $nameErr;?></span>
  <br><br>
  <input type="text" name="phno" class="form-control" placeholder="Enter phone number">
  <span class="error"> <?php echo $phnoErr;?></span>
  <br><br>
  <input type="text" name="email" class="form-control" placeholder="Enter Email id">
  <span class="error"> <?php echo $emailErr;?></span>
  <br><br>
  <input type="password" name="password" class="form-control" placeholder="Enter password">
  <span class="error"> <?php echo $passwordErr;?></span>
  <br><br>
   <input type="text" name="confirm" class="form-control" placeholder="Confirm password">
  <span class="error"> <?php echo $confirmErr;?></span>
  <br>
  <label>Gender:</label>
  <label class="radio-inline" style="margin-left:20px"><input type="radio" name="optradio"> male</label>
<label class="radio-inline"><input type="radio" name="optradio"> female</label><br><br>
<div class="dropdown">
  <button class="btn btn-primary dropdown-toggle" type="button" data-toggle="dropdown">Country
  <span class="caret"></span></button>
  <ul class="dropdown-menu">
    <li>India</li>
    <li>Australia</li>
	<li>England</li>
  </ul>
</div>
<br>
      <div class="form-group"> 
        <label class="control-label" for="date">Date Of Birth:</label>
        <input style="margin-left:20px" input type="date" name="bday" min="1970-01-02"/>
      </div> 
  <input type="reset" name="reset" value="Reset" class=" btn btn-info" "> 
  <input type="submit" name="submit" value="Submit" class="btn btn-primary" ">  
</form>
</div>
<br><br>
</div>
</div>
</div>

</body>
</html>
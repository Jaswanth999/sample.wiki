
<?php
session_start();$_SESSION['url']="http://localhost/jaswanth/main.php";
?>
<html>
<head>
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">

<!-- jQuery library -->
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>

<!-- Latest compiled JavaScript -->
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>
<style>
.jumbotron-special{
    width:100%;
    height: 350px;
    background-color:#f39c12;
    padding:0px;
    margin:0px;
    opacity: 0.7;
    text-align: center;
}
.error {color: #FF0000;}
form
{
margin-top:60px;
margin-left:0px;
}
</style>
<title>Login Page</title>
</head>
<body>
<?php
require 'connect.php';
$nameErr =$passwordErr= "";
$name =$password= "";
$error = false;
if ($_SERVER["REQUEST_METHOD"] == "POST")
 {
	if (empty($_POST["name"])) 
	{
		$nameErr = "Name is required";
		$error = true;
	} 
	else 
	{
		$name = test_input($_POST["name"]);
		if (!preg_match("/^[a-zA-Z ]*$/",$name)) 
		{
			$nameErr = "Only letters and white space allowed";
		}
	}
	if (empty($_POST["password"]))
	{
		$passwordErr = "password is required";
		$error = true;
	}
	else 
	{
		$password = test_input($_POST["password"]);
	}	
	if($error===false && !(empty($_POST['name'])))
	{
		$checkresult=mysqli_query($con,"select * from users_details where username='$name' and password='$password'");
		$checkrows=mysqli_num_rows($checkresult);
		if($checkrows>0)
		{
			//$_SESSION['url']="http://localhost/jaswanth/display_details.php";
			//$_SESSION['check']=1;
			//$_SESSION['user']=$name;
			//$_SESSION['password']=$password;
			header('Location:display_details.php');
		}
		else
		{
			echo '<script language="javascript">';
			echo 'alert("user does not exists")';
			echo '</script>';	
		}
	}
	
}
function test_input($data) 
{
  $data = trim($data);
  $data = stripslashes($data);
  $data = htmlspecialchars($data);
  return $data;
}
?>
<div class ="container" style="width:58%">
<div class="jumbotron jumbotron-special" style="margin:70px">
<div class="panel panel-primary ">
<div class="panel-heading">LOGIN</div>
<div class="container">
<form method="post" action="<?php echo htmlspecialchars($_SERVER["PHP_SELF"]);?>"> 
   <input type="text" name="name" class="form-control" placeholder=" username">
  <span class="error"> <?php echo $nameErr;?></span>
  <br><br>
  <input type="password" maxlength="15" name="password" class="form-control" placeholder="password">
  <span class="error"> <?php echo $passwordErr;?></span>
  <br><br>
  <input type="submit" name="submit" value="Submit" class="btn btn-primary">  
  <input type="Button" onclick="location.href = 'Sample_Register.php';" name="register" id="register_button" value="Register" class="btn btn-success">  
</form>
</div>
</div>
</div>
</div>
</body>
</html>
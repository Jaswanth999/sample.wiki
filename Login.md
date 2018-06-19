<!DOCTYPE HTML>  
<html>
<head>
<style>
.error {color: #FF0000;}
</style>
</head>
<body>  

<?php
require 'connect.php';
// define variables and set to empty values
$nameErr = $emailErr = $phnoErr =$passwordErr =$confirmErr= "";
$name = $email = $phno =$password=$confirm= "";
$error = false;
if ($_SERVER["REQUEST_METHOD"] == "POST") {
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

<form method="post" action="<?php echo htmlspecialchars($_SERVER["PHP_SELF"]);?>">  
  Name: <input type="text" name="name">
  <span class="error">* <?php echo $nameErr;?></span>
  <br><br>
   Phone: <input type="text" name="phno">
  <span class="error">*<?php echo $phnoErr;?></span>
  <br><br>
  E-mail: <input type="text" name="email">
  <span class="error">* <?php echo $emailErr;?></span>
  <br><br>
  Password: <input type="password" name="password">
  <span class="error">* <?php echo $passwordErr;?></span>
  <br><br>
  Confirm password: <input type="text" name="confirm">
  <span class="error">* <?php echo $confirmErr;?></span>
  <br><br>
  <input type="reset" name="reset" value="Reset"> 
  <input type="submit" name="submit" value="Submit">  
</form>



</body>
</html>
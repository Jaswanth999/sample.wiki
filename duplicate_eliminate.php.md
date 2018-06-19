<html>
<head>
<title>Details page</title>
<style>
body{
margin-top:100px;
margin-left:500px;
}
</style> 
</head>
 <body bgcolor="cyan">
<?php
$user= $_POST["username"];
$email=$_POST["email"];
?>

 Welcome <?php echo $user; ?><br>
 Your email address is: <?php echo $email?>
<?php
$con= mysqli_connect("localhost","root", "","users") or die("Connection failed: " . mysqli_connect_error());
$check=mysqli_query($con,"select * from logindetails where username='$user' and email_id='$email'");
    $checkrows=mysqli_num_rows($check);

 if($checkrows>0) {
      echo " <br>**user already exists**";
}
else
{
$query = "INSERT INTO logindetails (username,email_id) VALUES ('$user', '$email')"; 
if(mysqli_query($con, $query))
 {
    echo " <br>New record created successfully";
} 
else
 {
    echo "Error: " . $query . "<br>" . mysqli_error($con);
}
mysqli_close($con);
}
?>
 </body>
 </html> 

<html>
<head><title>First Mongo</title></head>
<body>
<?php
	$m   = 	new MongoClient();
	$db   =  $m->mydb;
	//echo "<br>"."Database mydb selected";
	$collection  =  $db->createCollection("details");
	$document= array(
		"username" => "lflgllg",
		"phno"=>"2338",
		"email"=>"ahfgnkl@gmail.com",
		"password"=>"jak123",
		);
	$collection->insert($document);
	echo "document inserted";
	 

?>
</body>
</html>
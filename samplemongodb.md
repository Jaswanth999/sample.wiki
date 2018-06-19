<html>
<head><title>sample mongo</title></head>
<?php
   // connect to mongodb
   $m = new MongoClient("mongodb://localhost:27017");
	
   echo "Connection to database successfully";
   // select a database
   $db = $m->sampledb;
 echo "Database mydb selected";
?>
</html>
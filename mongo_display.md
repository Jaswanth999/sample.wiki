<?php
$m  =  new MongoClient();
$db  =  $m->sampledb;
$collection  =  $db->createCollection("testcoll");
// $collection->remove(array("title"=>"details"));
// echo "deleted successfully";
 $document= array(
		"title" => "details",
		"username"=>"jaswanth",
		"password"=>"jaswanth123",
		"city"=>"guntur" 
		);
	$collection->insert($document);*/
	 $cursor = $collection->find();
	foreach ($cursor as $data) {
		echo $data["username"]."<br>";
	}
?>
eine HTML eingbettete serverseitige Skriptsprache

```html
<html>

<? php
...
...
?>
</html>

```
# Programmiercode: 

```html

<html>
<body>
<h2> Mein erstes PHP-Programm </h2>

 <?php
  echo "PHP ist super!";
 ?>

</body>
</html>
```

´´´ html
<html>
<?php

$con = mysqli_connect("localhost", "root","", "db01");
$res = mysqli_query($con, "Select * from tbl01");
while($row = myspli_fetch_array($res))
{
  echo $row["Id"];
  echo $echo $row["Nachname"];
}
mysqli_close($con);

</html>
´´´ html
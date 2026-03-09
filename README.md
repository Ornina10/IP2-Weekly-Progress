# IP2-Weekly-Progress
Ornina Dereje-ETS1573/16-Ornina10

WEEk 1

<?php
// Variables and Output
$name = "Ornina";
$id = "ETS1573/16";

echo "Name: " . $name . "<br>";
echo "ID: " . $id;
?>


<?php
//Arithmetic Operators
$x = 10;
$y = 5;

echo "Addition: " . ($x + $y) . "<br>";
echo "Subtraction: " . ($x - $y) . "<br>";
echo "Multiplication: " . ($x * $y) . "<br>";
echo "Division: " . ($x / $y);
?>


<?php
// If...Else Statement
$number = 15;

if ($number > 10) {
    echo "The number is greater than 10";
} else {
    echo "The number is 10 or less";
}
?>


<?php
// For Loop
for ($x = 1; $x <= 5; $x++) {
    echo "Number: $x <br>";
}
?>


<?php
// Arrays and Foreach Loop
$cars = array("Volvo", "BMW", "Toyota");

foreach ($cars as $car) {
    echo $car . "<br>";
}
?>

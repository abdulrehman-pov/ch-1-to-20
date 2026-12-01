# ch-1-to-20
// Answer 1: Declare 3 variables in one statement
var name = "Abdul", age = 16, city = "Peshawar";


// Answer 2: Declare 5 legal and 5 illegal variable names

// 5 Legal Variable Names
var myName = "Abdul";
var age1 = 16;
var _city = "Peshawar";
var $price = 500;
var firstName = "Rehman";

// 5 Illegal Variable Names
// var 1name = "Abdul";      // Cannot start with a number
// var my-name = "Abdul";    // Hyphen is not allowed
// var my name = "Abdul";    // Spaces are not allowed
// var var = 10;             // JS keyword cannot be used
// var @name = "Abdul";      // @ is not allowed


// Answer 3: Display rules in browser

document.write("<h1>Rules for naming JS variables</h1>");

document.write("Variable names can only contain letters, numbers, $ and _. ");
document.write("For example: $my_1stVariable<br>");

document.write("Variable names must begin with a letter, $ or _. ");
document.write("For example: $name, _name or name<br>");

document.write("Variable names are case sensitive<br>");

document.write("Variable names should not be JS keywords");


var num1 = 3;
var num2 = 5;
var sum = num1 + num2;

document.write("Sum of 3 and 5 is " + sum);
var num1 = 10;
var num2 = 5;

var subtraction = num1 - num2;
var multiplication = num1 * num2;
var division = num1 / num2;
var modulus = num1 % num2;

document.write("Subtraction: " + subtraction + "<br>");
document.write("Multiplication: " + multiplication + "<br>");
document.write("Division: " + division + "<br>");
document.write("Modulus: " + modulus);
var num;

document.write("Value after variable declaration is: " + num + "<br>");

num = 5;

document.write("Initial value: " + num + "<br>");

num++;

document.write("Value after increment is: " + num + "<br>");

num = num + 7;

document.write("Value after addition is: " + num + "<br>");

num--;

document.write("Value after decrement is: " + num + "<br>");

var remainder = num % 3;

document.write("The remainder is: " + remainder);
var ticketPrice = 600;
var numberOfTickets = 5;

var totalCost = ticketPrice * numberOfTickets;

document.write("Total cost to buy 5 tickets to a movie is " + totalCost + " PKR");
var num = 4;

document.write("Table of " + num + "<br>");

document.write(num + " x 1 = " + num * 1 + "<br>");
document.write(num + " x 2 = " + num * 2 + "<br>");
document.write(num + " x 3 = " + num * 3 + "<br>");
document.write(num + " x 4 = " + num * 4 + "<br>");
document.write(num + " x 5 = " + num * 5 + "<br>");
document.write(num + " x 6 = " + num * 6 + "<br>");
document.write(num + " x 7 = " + num * 7 + "<br>");
document.write(num + " x 8 = " + num * 8 + "<br>");
document.write(num + " x 9 = " + num * 9 + "<br>");
document.write(num + " x 10 = " + num * 10);
var Celsius = 25;
var Fahrenheit = (Celsius * 9 / 5) + 32;

document.write(Celsius + "°C is " + Fahrenheit + "°F<br>");

var Fahrenheit2 = 70;
var Celsius2 = (Fahrenheit2 - 32) * 5 / 9;

document.write(Fahrenheit2 + "°F is " + Celsius2 + "°C");
var price1 = 650;
var price2 = 100;

var quantity1 = 3;
var quantity2 = 7;

var shippingCharges = 100;

var totalCost = (price1 * quantity1) + (price2 * quantity2) + shippingCharges;

document.write("<h1>Shopping Cart</h1>");

document.write("Price of item 1 is " + price1 + "<br>");
document.write("Quantity of item 1 is " + quantity1 + "<br>");

document.write("Price of item 2 is " + price2 + "<br>");
document.write("Quantity of item 2 is " + quantity2 + "<br>");

document.write("Shipping Charges " + shippingCharges + "<br><br>");

document.write("Total cost of your order is " + totalCost);
var totalMarks = 980;
var marksObtained = 804;

var percentage = (marksObtained / totalMarks) * 100;

document.write("<h1>Marks Sheet</h1>");

document.write("Total marks: " + totalMarks + "<br>");
document.write("Marks obtained: " + marksObtained + "<br>");
document.write("Percentage: " + percentage + "%");
var US_Dollar = 10;
var Saudi_Riyal = 25;

var totalCurrency = (US_Dollar * 104.80) + (Saudi_Riyal * 28);

document.write("<h1>Currency in PKR</h1>");

document.write("Total Currency in PKR: " + totalCurrency);
var num = 10;

var result = ((num + 5) * 10) / 2;

document.write("Result is: " + result);
var currentYear = 2026;
var birthYear = 1992;

var age1 = currentYear - birthYear;
var age2 = age1 - 1;

document.write("<h1>Age Calculator</h1>");

document.write("Current Year: " + currentYear + "<br>");
document.write("Birth Year: " + birthYear + "<br>");

document.write("They are either " + age2 + " or " + age1 + " years old");
var radius = 20;
var pi = 3.142;

var circumference = 2 * pi * radius;
var area = pi * radius * radius;

document.write("<h1>The Geometrizer</h1>");

document.write("Radius of a circle: " + radius + "<br>");

document.write("The circumference is: " + circumference + "<br>");

document.write("The area is: " + area);
var favoriteSnack = "Chocolate Chip";
var currentAge = 15;
var maximumAge = 65;
var amountPerDay = 3;

var totalSnacks = (maximumAge - currentAge) * amountPerDay;

document.write("<h1>The Lifetime Supply Calculator</h1>");

document.write("Favourite Snack: " + favoriteSnack + "<br>");
document.write("Current age: " + currentAge + "<br>");
document.write("Estimated Maximum Age: " + maximumAge + "<br>");
document.write("Amount per day: " + amountPerDay + "<br>");

document.write("You will need " + totalSnacks + " " + favoriteSnack +
" to last you until the age of " + maximumAge);







var input = prompt("Enter a number or a character:");

if (input >= 0 && input <= 9) {
    document.write("It is a number");
}
else if (input >= "A" && input <= "Z") {
    document.write("It is an uppercase letter");
}
else if (input >= "a" && input <= "z") {
    document.write("It is a lowercase letter");
}
else {
    document.write("Invalid input");
}
var num1 = +prompt("Enter first integer:");
var num2 = +prompt("Enter second integer:");

if (num1 > num2) {
    document.write(num1 + " is larger");
}
else if (num2 > num1) {
    document.write(num2 + " is larger");
}
else {
    document.write("Both integers are equal");
}
var num = +prompt("Enter a number:");

if (num > 0) {
    document.write("The number is positive");
}
else if (num < 0) {
    document.write("The number is negative");
}
else {
    document.write("The number is zero");
}
var character = prompt("Enter a character:");

if (character == "a" || character == "e" ||
    character == "i" || character == "o" ||
    character == "u" || character == "A" ||
    character == "E" || character == "I" ||
    character == "O" || character == "U") {

    document.write("true");
}
else {
    document.write("false");
}
var correctPassword = "12345";

var userPassword = prompt("Enter your password:");

if (userPassword == "") {
    document.write("Please enter your password");
}
else if (userPassword == correctPassword) {
    document.write("Correct! The password you entered matches the original password");
}
else {
    document.write("Incorrect password");
}
var greeting;
var hour = 13;

if (hour < 18) {
    greeting = "Good day";
}
else {
    greeting = "Good evening";
}

document.write(greeting);
var time = +prompt("Enter time in 24-hour format:");

if (time >= 0 && time < 1200) {
    document.write("Good morning");
}
else if (time >= 1200 && time < 1700) {
    document.write("Good afternoon");
}
else if (time >= 1700 && time < 2100) {
    document.write("Good evening");
}
else if (time >= 2100 && time <= 2359) {
    document.write("Good night");
}
else {
    document.write("Invalid time");
}







// ANSWER 1: Declare an empty array using JS literal notation

var studentNames = [];


// ANSWER 2: Declare an empty array using JS object notation

var studentNames2 = new Array();


// ANSWER 3: Declare and initialize a strings array

var fruits = ["Apple", "Banana", "Mango", "Orange"];


// ANSWER 4: Declare and initialize a numbers array

var numbers = [10, 20, 30, 40, 50];


// ANSWER 5: Declare and initialize a boolean array

var booleanArray = [true, false, true, false];


// ANSWER 6: Declare and initialize a mixed array

var mixedArray = ["Ali", 25, true, 3.5];


// ANSWER 7: Education Qualifications Array

var qualifications = ["SSC", "HSC", "BCS", "BS", "BCOM", "MS", "M. Phil.", "PhD"];

document.write("<h2>Qualifications:</h2>");

document.write("1) " + qualifications[0] + "<br>");
document.write("2) " + qualifications[1] + "<br>");
document.write("3) " + qualifications[2] + "<br>");
document.write("4) " + qualifications[3] + "<br>");
document.write("5) " + qualifications[4] + "<br>");
document.write("6) " + qualifications[5] + "<br>");
document.write("7) " + qualifications[6] + "<br>");
document.write("8) " + qualifications[7] + "<br><br>");


// ANSWER 8: Student Scores and Percentages

var studentNames = ["Michael", "John", "Tony"];
var scores = [320, 230, 480];
var totalMarks = 500;

document.write("<h2>Student Scores:</h2>");

document.write("Score of " + studentNames[0] + " is " + scores[0] +
    ". Percentage: " + (scores[0] / totalMarks * 100) + "%<br>");

document.write("Score of " + studentNames[1] + " is " + scores[1] +
    ". Percentage: " + (scores[1] / totalMarks * 100) + "%<br>");

document.write("Score of " + studentNames[2] + " is " + scores[2] +
    ". Percentage: " + (scores[2] / totalMarks * 100) + "%<br><br>");


// ANSWER 9: Colors Array

var colors = ["Red", "Green", "Blue"];

document.write("<h2>Colors Array:</h2>");
document.write(colors + "<br><br>");

// a. Add color to the beginning

var colorBeginning = prompt("Enter a color to add to the beginning:");

colors.unshift(colorBeginning);

document.write("After adding color to beginning: " + colors + "<br><br>");

// b. Add color to the end

var colorEnd = prompt("Enter a color to add to the end:");

colors.push(colorEnd);

document.write("After adding color to end: " + colors + "<br><br>");

// c. Add two more colors to the beginning

colors.unshift("Purple", "Yellow");

document.write("After adding two colors to beginning: " + colors + "<br><br>");

// d. Delete the first color

colors.shift();

document.write("After deleting first color: " + colors + "<br><br>");

// e. Delete the last color

colors.pop();

document.write("After deleting last color: " + colors + "<br><br>");

// f. Add color at user-defined index

var index = +prompt("At which index do you want to add a color?");
var newColor = prompt("Enter the color name:");

colors.splice(index, 0, newColor);

document.write("After adding color at index: " + colors + "<br><br>");

// g. Delete colors from user-defined index

var deleteIndex = +prompt("At which index do you want to delete color(s)?");

var deleteCount = +prompt("How many colors do you want to delete?");

colors.splice(deleteIndex, deleteCount);

document.write("After deleting color(s): " + colors + "<br><br>");


// ANSWER 10: Sort Student Scores in Ascending Order

var studentScores = [320, 230, 480, 120];

document.write("<h2>Student Scores:</h2>");

document.write("Scores of Students: " + studentScores + "<br>");

studentScores.sort(function(a, b) {
    return a - b;
});

document.write("Ordered Scores of Students: " + studentScores + "<br><br>");


// ANSWER 11: Cities Array and Selected Cities

var cities = ["Karachi", "Lahore", "Islamabad", "Quetta", "Peshawar"];

var selectedCities = cities.slice(1, 4);

document.write("<h2>Cities List:</h2>");

document.write(cities + "<br><br>");

document.write("Selected Cities List:<br>");

document.write(selectedCities + "<br><br>");


// ANSWER 12: Convert Array into a String Using join()

var arr = ["This ", " is ", " my ", " cat"];

var singleString = arr.join("");

document.write("<h2>Array:</h2>");

document.write(arr + "<br><br>");

document.write("<h2>String:</h2>");

document.write(singleString + "<br><br>");


// ANSWER 13: FIFO (First In First Out)

var devices = [];

devices.push("Keyboard");
devices.push("Mouse");
devices.push("Printer");
devices.push("Monitor");

document.write("<h2>FIFO:</h2>");

document.write("Devices: " + devices + "<br><br>");

document.write("Out: " + devices.shift() + "<br>");
document.write("Out: " + devices.shift() + "<br>");
document.write("Out: " + devices.shift() + "<br>");
document.write("Out: " + devices.shift() + "<br><br>");


// ANSWER 14: LIFO (Last In First Out)

var devices = [];

devices.push("Keyboard");
devices.push("Mouse");
devices.push("Printer");
devices.push("Monitor");

document.write("<h2>LIFO:</h2>");

document.write("Devices: Keyboard,Mouse,Printer,Monitor<br><br>");

document.write("Out: " + devices.pop() + "<br>");
document.write("Out: " + devices.pop() + "<br>");
document.write("Out: " + devices.pop() + "<br>");
document.write("Out: " + devices.pop() + "<br><br>");


// ANSWER 15: Phone Manufacturers Dropdown Menu

var manufacturers = ["Apple", "Samsung", "Motorola", "Nokia", "Sony", "Haier"];

document.write("<h2>Phone Manufacturers:</h2>");

document.write("<select>");

document.write("<option>" + manufacturers[0] + "</option>");
document.write("<option>" + manufacturers[1] + "</option>");
document.write("<option>" + manufacturers[2] + "</option>");
document.write("<option>" + manufacturers[3] + "</option>");
document.write("<option>" + manufacturers[4] + "</option>");
document.write("<option>" + manufacturers[5] + "</option>");

document.write("</select>");









// ANSWER 1: Declare and Initialize an Empty Multidimensional Array

var arr = [[]];


// ANSWER 2: Multidimensional Array Representing Matrix

var matrix = [
    [0, 1, 2, 3],
    [1, 0, 1, 2],
    [2, 1, 0, 1]
];

document.write("<h2>Answer 2: Matrix</h2>");

document.write(matrix[0] + "<br>");
document.write(matrix[1] + "<br>");
document.write(matrix[2] + "<br><br>");


// ANSWER 3: Print Counting from 1 to 10

document.write("<h2>Answer 3: Counting</h2>");

for (var i = 1; i <= 10; i++) {
    document.write(i + "<br>");
}


// ANSWER 4: Multiplication Table Using For Loop

var tableNumber = +prompt("Enter a number to show its multiplication table:");
var tableLength = +prompt("Enter length of multiplication table:");

document.write("<h2>Answer 4: Multiplication Table of " + tableNumber + "</h2>");

document.write("Length: " + tableLength + "<br><br>");

for (var i = 1; i <= tableLength; i++) {
    document.write(tableNumber + " x " + i + " = " + (tableNumber * i) + "<br>");
}


// ANSWER 5: Print Items of Fruits Array Using For Loop

var fruits = ["apple", "banana", "mango", "orange", "strawberry"];

document.write("<h2>Answer 5: Fruits</h2>");

for (var i = 0; i < fruits.length; i++) {
    document.write(fruits[i] + "<br>");
}

document.write("<br>");

for (var i = 0; i < fruits.length; i++) {
    document.write("Element at index " + i + " is " + fruits[i] + "<br>");
}


// ANSWER 6: Generate the Following Series

document.write("<h2>Answer 6: Series</h2>");

// a. Counting
document.write("<b>Counting:</b><br>");

for (var i = 1; i <= 15; i++) {
    document.write(i + ", ");
}

document.write("<br><br>");

// b. Reverse Counting
document.write("<b>Reverse Counting:</b><br>");

for (var i = 10; i >= 1; i--) {
    document.write(i + ", ");
}

document.write("<br><br>");

// c. Even Numbers
document.write("<b>Even:</b><br>");

for (var i = 0; i <= 20; i += 2) {
    document.write(i + ", ");
}

document.write("<br><br>");

// d. Odd Numbers
document.write("<b>Odd:</b><br>");

for (var i = 1; i <= 19; i += 2) {
    document.write(i + ", ");
}

document.write("<br><br>");

// e. Series in k
document.write("<b>Series:</b><br>");

for (var i = 2; i <= 20; i += 2) {
    document.write(i + "k, ");
}

document.write("<br><br>");


// ANSWER 7: Search Item in Bakery Array

var A = ["cake", "apple pie", "cookie", "chips", "patties"];

var userInput = prompt("Welcome to ABC Bakery. What do you want to order sir/ma'am?");

var itemIndex = A.indexOf(userInput.toLowerCase());

if (itemIndex !== -1) {
    document.write("<h2>Answer 7: Bakery Search</h2>");
    document.write(userInput + " is available at index " + itemIndex + " in our bakery");
}
else {
    document.write("<h2>Answer 7: Bakery Search</h2>");
    document.write("We are sorry. " + userInput + " is not available in our bakery");
}

document.write("<br><br>");


// ANSWER 8: Identify the Largest Number in an Array

var A = [24, 53, 78, 91, 12];

var largest = A[0];

for (var i = 1; i < A.length; i++) {
    if (A[i] > largest) {
        largest = A[i];
    }
}

document.write("<h2>Answer 8: Largest Number</h2>");

document.write("Array items: " + A + "<br>");
document.write("The largest number is " + largest);

document.write("<br><br>");


// ANSWER 9: Identify the Smallest Number in an Array

var A = [24, 53, 78, 91, 12];

var smallest = A[0];

for (var i = 1; i < A.length; i++) {
    if (A[i] < smallest) {
        smallest = A[i];
    }
}

document.write("<h2>Answer 9: Smallest Number</h2>");

document.write("Array items: " + A + "<br>");
document.write("The smallest number is " + smallest);

document.write("<br><br>");


// ANSWER 10: Print Multiples of 5 from 1 to 100

document.write("<h2>Answer 10: Multiples of 5</h2>");

for (var i = 5; i <= 100; i += 5) {
    document.write(i + ", ");
}

# Ex.No:06 JavaScript Calculator
## Date:03-12-2026
## Ref No:26019228
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
@import url('https://fonts.googleapis.com/css2?family=Poppins:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap');

body {
    display: flex;
    justify-content: center;
    font-family: "Poppins", sans-serif;
    background-color: palegreen;
}

#brand{
    margin-top: 0;
    text-align: right;
    margin-right: 10px;
    color: white;
    font-size: 20px;
    font-family: "Poppins", sans-serif;
}
.box{
    background-color: rgb(38, 38, 38);
    width: 50vh;
    height: 480px;
    padding: 10px;
    border-radius: 20px;
    margin-top: 80px;
}

#textfield{
    color: white;
    text-align: right;
    line-height: 0px;
    margin-right: 10px;
    font-size: 30px;
    font-family:Cambria, Cochin, Georgia, Times, 'Times New Roman', serif;
}

.textarea{
    background-color: rgb(0, 71, 0);
    height: 60px;
    width: 49vh;
    border-radius: 5px;
    border-color: rgba(80, 80, 80, 0.64);
    border-width: 4px;
    border-style: solid;
}

.buttons {
    width: 50px;
    height: 60px;
    margin-top: 10px;
    display: grid;
    grid-template-columns: repeat(4,minmax(87px,4fr));
}

.btn {
    font-size: 30px;
    background-color: rgb(61, 61, 61);
    border:0;
    margin-right: 5px;
    color: white;
    border-radius: 25%;
}

.spl_btn {
    font-size: 30px;
    background-color: rgb(61, 61, 61);
    border:0;
    margin-right: 5px;
    color: rgb(29, 143, 1);
    border-radius: 25%;
}



## OUTPUT
<img width="697" height="787" alt="Screenshot 2026-12-09 201057" src="https://github.com/user-attachments/assets/21aec678-07c9-40c6-b22b-df7222cfe01f" />


## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.


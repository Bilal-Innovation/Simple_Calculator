# Simple_Calculator🧮 JavaScript Calculator
A simple yet beautiful calculator built using HTML, CSS, and JavaScript. This calculator handles basic arithmetic operations with a smooth and responsive UI.


🚀 Features
Basic arithmetic operations: Addition, Subtraction, Multiplication, Division

Bracket support for operation grouping

Clean and minimalistic UI design

Fully functional using pure JavaScript

Responsive layout for desktop and mobile

🛠️ Technologies Used
🧱 HTML for structure

🎨 CSS for styling

🧠 JavaScript for logic and interactivity

📂 Project Structure
bash
Copy
Edit
/Calculator-Project
│
├── index.html         # Calculator layout (buttons, display)
├── style.css          # Beautiful dark theme with colored buttons
├── Calculator.js      # JavaScript logic and operations
└── 040381fa.png       # Calculator screenshot (optional)
🔧 How It Works
Each button calls a specific JavaScript function (like one(), plus(), equal(), etc.)

The number string is built step-by-step as users press buttons

On pressing =, the full expression is evaluated using eval() and shown in the display

⚠️ Warning
This calculator uses eval() to compute expressions. While fine for a local project or simple calculator, avoid using eval() in production apps due to security risks.

📌 Future Improvements
Add keyboard support

Prevent invalid expressions

Add history log of calculations

Use math.js instead of eval() for safer evaluation

📄 License
This project is open-source and free to use.
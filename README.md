# Sleep Debt Calculator 😴

A simple command-line program built with JavaScript to calculate your weekly sleep debt.

This project determines if you're getting enough sleep by comparing your total actual sleep hours for a week against your ideal sleep goal. It then logs a summary to the console.

## ✨ Project Origin

This project was completed as part of a "Learn JavaScript" course on Codecademy. It serves as a practical exercise for understanding functions, control flow (`if/else`, `switch`), and template literals in JavaScript.

The original project prompt was to build a sleep debt calculator that could:
*   Determine the number of sleep hours for each night of the week.
*   Sum the sleep hours to get a weekly total.
*   Define an ideal number of weekly sleep hours.
*   Compare the actual and ideal totals and output a result.

## 🚀 How It Works

The script is organized into several functions to achieve its goal:

1.  **`getSleepHours(day)`**: Takes a day of the week as an argument and returns the number of hours slept on that night. The values are hardcoded in a `switch` statement.
2.  **`getActualSleepHours()`**: Calls `getSleepHours()` for every day of the week and returns the sum of all hours.
3.  **`getIdealSleepHours()`**: Defines an `idealHours` per night and returns the total ideal hours for a week (ideal hours * 7).
4.  **`calculateSleepDebt()`**: This is the main function. It calls the previous two functions to get the actual and ideal sleep totals, then uses `if/else` statements to compare them. It logs a detailed message to the console, informing the user of their sleep status and how many hours they are over or under their goal.

## 🔧 How to Use

1.  Clone this repository or download the `sleepDebtCalculator.js` file.
2.  Open `sleepDebtCalculator.js` in a text editor.
3.  (Optional) Customize your sleep hours:
    *   In the `getSleepHours` function, change the `return` values for each day to match your actual sleep schedule.
    *   In the `getIdealSleepHours` function, change the `idealHours` variable to your preferred number of hours per night.
4.  Run the script using Node.js in your terminal:
    ```bash
    node sleepDebtCalculator.js
    ```
5.  See your sleep debt analysis printed in the console!

Happy Coding!

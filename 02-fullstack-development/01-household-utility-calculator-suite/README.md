# Household Utility Calculator Suite

A web-based calculator suite built with HTML, CSS, and JavaScript to help users calculate energy consumption, estimate electricity costs, compare appliance energy usage, and perform everyday arithmetic calculations.

## Live Demo

🔗 [Live Demo](https://zesty-gumption-63673b.netlify.app)

---

## Features

### Basic Calculator
- Addition, subtraction, multiplication, and division
- Operator precedence support
- Decimal number support
- Input validation
- Division-by-zero handling
- Clear and delete functionality

### Energy Calculator
- Calculates energy consumption in kilowatt-hours (kWh)
- Displays the energy calculation formula
- Input validation
- Reset functionality

**Formula**

```text
Energy (kWh) = Power (W) × Time (h) ÷ 1000
```

### Electricity Cost Estimator
- Estimates electricity costs from energy consumption and electricity rates
- Currency code validation
- Cost formatting
- Reset functionality

**Formula**

```text
Cost = Consumption (kWh) × Rate
```

### Appliance Comparison
- Compares the energy usage of two appliances
- Indicates which appliance consumes more energy
- Handles equal energy consumption comparisons
- Reset functionality

**Formula**

```text
Energy (kWh) = Power (W) × Time (h) ÷ 1000
```

---

## Screenshots

### Home Page

![Home Page](screenshots/hucs-01.png)

The landing page provides access to all calculators included in the suite.

### Basic Calculator

![Basic Calculator](screenshots/hucs-02.png)

Performs everyday arithmetic calculations with support for operator precedence, decimal values, and input validation.

### Energy Calculator

![Energy Calculator](screenshots/hucs-03.png)

Calculates appliance energy consumption using power ratings and operating time.

### Electricity Cost Estimator

![Electricity Cost Estimator](screenshots/hucs-04.png)

Estimates electricity costs based on energy consumption, tariff rates, and selected currency.

### Appliance Comparison - Input Section

![Appliance Comparison Input](screenshots/hucs-05.png)

Allows users to enter appliance names, power ratings, and operating times for both appliances.

### Appliance Comparison - Comparison Result Section

![Appliance Comparison Results](screenshots/hucs-06.png)

Displays comparison controls and indicates which appliance consumes more energy based on the provided inputs.

---

## Technologies Used

- HTML5
- CSS3
- JavaScript (Vanilla JavaScript)

---

## Concepts Practiced

- Functions
- DOM Manipulation
- Event Listeners
- Input Validation
- Form Handling
- Conditional Logic
- Error Handling
- Code Reusability
- Separation of Logic and UI

---

## Project Structure

```text
project-root/
│
├── index.html
├── styles.css
├── script.js
├── screenshots/
│   ├── hucs-01.png (home screen)
│   ├── hucs-02.png (basic calculator)
│   ├── hucs-03.png (energy calculator)
│   ├── hucs-04.png (cost estimator)
│   ├── hucs-05.png (appliance comparison intputs)
│   └── hucs-06.png (appliance comparison results)
└── README.md
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/household-utility-calculator-suite.git
```

Navigate to the project directory:

```bash
cd household-utility-calculator-suite
```

---

## Usage

1. Open `index.html` in a modern web browser.
2. Select one of the available calculators.
3. Enter the required values.
4. Run the calculation.
5. Review the displayed result.

No installation, dependencies, or build tools are required.

---

## Edge Cases Considered

- Division by zero
- Empty input fields
- Invalid calculator expressions
- Non-numeric user input
- Decimal values
- Invalid currency codes
- Missing energy consumption values
- Equal appliance
- How to manipulate the DOM and update content dynamically
- How to use event listeners to respond to user interactions
- How to validate user input and handle errors gracefully
- How to organize code using reusable functions
- How to separate business logic from the user interface
- The importance of testing both expected and edge-case scenarios

---

## Future Improvements

Potential future enhancements include:

- Tiered electricity tariff support
- Time-of-use tariff calculations
- Appliance operating cost comparisons
- Local Storage data persistence
- Improved keyboard accessibility for the calculator
- Additional mobile responsiveness improvements

---

## Author

**Stephen Cretikos**
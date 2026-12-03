# Ex06 BMI Calculator

## Date: 03/12/2026

## NAME : JENOVIYA D

## REGISTER NO : 212225040151

## AIM
To develop a responsive and interactive Body Mass Index (BMI) Calculator using React that allows users to input their height and weight, and calculates their BMI to categorize their health status (e.g., Underweight, Normal, Overweight, Obese).

## DESIGN STEPS :

### STEP 1: Initialize React Project

<li>Create a new React app using create-react-app.</li>
<li>Install React Router using:</li>
npm install react-router-dom

### STEP 2: Set Up Routing :

Create routing structure with react-router-dom:

<li>Home route (/) – Intro or Navigation</li>

<li>BMI Calculator route (/bmi)</li>

<li>Result route (/result)</li>

### STEP 3: Design the BMI Form Page :

<li>Create a form to accept Height (in cm or m) and Weight (in kg).</li>

<li>On form submit, navigate to the result page with entered values via URL query params or context/state.</li>

## STEP 4: Handle Input Validation :

<li>Check if height and weight are valid numbers.</li>

<li>Optionally, show error messages for invalid inputs.</li>

### STEP 5: Perform BMI Calculation :

<li>In the result component:

<li>Extract height and weight from the route (URL or passed state).</li>

<li>Apply the BMI formula:</li>

![image](https://github.com/user-attachments/assets/ec785506-c96b-489e-8783-fb1a5d36101a)
​
 
<li>Convert height from cm to m if needed.</li></li>

### STEP 6: Display Result :

<li>Show calculated BMI.</li>

<li>Show category based on BMI range:

<li>Underweight, Normal, Overweight, Obese, etc.</li></li>

### STEP 7: Navigation Options :

<li>Provide a button to go back to the BMI form to calculate again.</li>

### STEP 8: Enhancements :

<li>Add styling using CSS or Tailwind.</li>

## PROGRAM

## App.jsx :

~~~
import React, { useState } from 'react';
import './App.css';

function App() {
  const [weight, setWeight] = useState('');
  const [height, setHeight] = useState('');
  const [bmi, setBmi] = useState(null);
  const [status, setStatus] = useState({ label: '', color: '' });
  const [error, setError] = useState('');

  const calculateBMI = (e) => {
    e.preventDefault();

    // Input Validation
    if (!weight || !height || weight <= 0 || height <= 0) {
      setError('Please enter valid positive numbers for height and weight.');
      setBmi(null);
      return;
    }

    setError('');
    // Convert height from cm to meters
    const heightInMeters = parseFloat(height) / 100;
    const bmiValue = (parseFloat(weight) / (heightInMeters * heightInMeters)).toFixed(2);
    setBmi(bmiValue);

    // Categorize Health Status
    if (bmiValue < 18.5) {
      setStatus({ label: 'Underweight', color: '#3b82f6' }); // Blue
    } else if (bmiValue >= 18.5 && bmiValue <= 24.9) {
      setStatus({ label: 'Normal Weight', color: '#22c55e' }); // Green
    } else if (bmiValue >= 25 && bmiValue <= 29.9) {
      setStatus({ label: 'Overweight', color: '#f97316' }); // Orange
    } else {
      setStatus({ label: 'Obese', color: '#ef4444' }); // Red
    }
  };

  const resetForm = () => {
    setWeight('');
    setHeight('');
    setBmi(null);
    setStatus({ label: '', color: '' });
    setError('');
  };

  return (
    <div className="app-container">
      <div className="calculator-card">
        <h1>BMI Calculator</h1>
        <p className="subtitle">Check your Body Mass Index & health category</p>

        <form onSubmit={calculateBMI} className="bmi-form">
          <div className="input-group">
            <label htmlFor="weight">Weight (kg)</label>
            <input
              id="weight"
              type="number"
              step="0.1"
              placeholder="e.g., 68"
              value={weight}
              onChange={(e) => setWeight(e.target.value)}
            />
          </div>

          <div className="input-group">
            <label htmlFor="height">Height (cm)</label>
            <input
              id="height"
              type="number"
              step="0.1"
              placeholder="e.g., 172"
              value={height}
              onChange={(e) => setHeight(e.target.value)}
            />
          </div>

          {error && <p className="error-msg">{error}</p>}

          <div className="button-group">
            <button type="submit" className="btn-primary">Calculate</button>
            <button type="button" onClick={resetForm} className="btn-secondary">Reset</button>
          </div>
        </form>

        {bmi && (
          <div className="result-box" style={{ borderColor: status.color }}>
            <p className="bmi-label">Your BMI Score</p>
            <h2 className="bmi-value" style={{ color: status.color }}>{bmi}</h2>
            <span
              className="status-badge"
              style={{ backgroundColor: status.color }}
            >
              {status.label}
            </span>
          </div>
        )}
      </div>
    </div>
  );
}

export default App;
~~~

## App.css :

~~~
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.app-container {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(135deg, #e0f2fe 0%, #f0fdf4 100%);
  padding: 20px;
}

.calculator-card {
  background: #ffffff;
  width: 100%;
  max-width: 420px;
  padding: 32px;
  border-radius: 16px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.08);
  text-align: center;
}

h1 {
  color: #1e293b;
  font-size: 1.8rem;
  margin-bottom: 6px;
}

.subtitle {
  color: #64748b;
  font-size: 0.9rem;
  margin-bottom: 24px;
}

.bmi-form {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.input-group {
  text-align: left;
}

.input-group label {
  display: block;
  font-weight: 600;
  color: #334155;
  margin-bottom: 6px;
  font-size: 0.9rem;
}

.input-group input {
  width: 100%;
  padding: 12px 14px;
  border: 1.5px solid #cbd5e1;
  border-radius: 8px;
  font-size: 1rem;
  transition: border-color 0.2s;
}

.input-group input:focus {
  outline: none;
  border-color: #0ea5e9;
}

.error-msg {
  color: #ef4444;
  font-size: 0.85rem;
  text-align: left;
}

.button-group {
  display: flex;
  gap: 12px;
  margin-top: 8px;
}

button {
  flex: 1;
  padding: 12px;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: opacity 0.2s, transform 0.1s;
}

button:active {
  transform: scale(0.98);
}

.btn-primary {
  background-color: #0ea5e9;
  color: white;
}

.btn-primary:hover {
  background-color: #0284c7;
}

.btn-secondary {
  background-color: #e2e8f0;
  color: #334155;
}

.btn-secondary:hover {
  background-color: #cbd5e1;
}

.result-box {
  margin-top: 24px;
  padding: 20px;
  border-radius: 12px;
  border: 2px solid #e2e8f0;
  background-color: #f8fafc;
  animation: fadeIn 0.3s ease-in-out;
}

.bmi-label {
  font-size: 0.85rem;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.bmi-value {
  font-size: 2.5rem;
  margin: 6px 0 12px;
}

.status-badge {
  display: inline-block;
  padding: 6px 16px;
  border-radius: 20px;
  color: white;
  font-weight: 600;
  font-size: 0.9rem;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}
~~~



## OUTPUT :

## OUTPUT PAGE :
<img width="1917" height="1078" alt="Screenshot 2026-12-04 000412" src="https://github.com/user-attachments/assets/9ab6eff5-f89e-4c2d-8e29-97df7899bdbd" />


## INPUT GIVEN :
<img width="1917" height="1078" alt="Screenshot 2026-12-04 000424" src="https://github.com/user-attachments/assets/f3c77863-3764-426e-a0b6-5c64bc33d34f" />


## RESULT IMAGE :
<img width="1917" height="1078" alt="Screenshot 2026-12-04 000431" src="https://github.com/user-attachments/assets/5d98729f-dd7a-4971-b67c-2ad806c94177" />





## RESULT
The BMI Calculator successfully takes user input for height and weight, performs the BMI calculation in real-time using React state and event handling, and displays the BMI value along with the corresponding health category.

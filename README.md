<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>BiGi – OCBC AI Agent</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background-color: #fff;
    }
    .header {
      background-color: #cc0000; /* OCBC red */
      color: white;
      padding: 15px;
      text-align: center;
      font-size: 24px;
      font-weight: bold;
    }
    .dashboard {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      max-width: 1200px;
      margin: 20px auto;
      gap: 20px;
    }
    .card {
      flex: 1 1 300px;
      border: 1px solid #ddd;
      border-radius: 8px;
      padding: 15px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }
    .card h3 {
      margin-top: 0;
      color: #cc0000;
    }
    /* Chat section below dashboard */
    .chat-section {
      max-width: 1200px;
      margin: 40px auto;
      border: 2px solid #cc0000;
      border-radius: 10px;
      overflow: hidden;
      height: 600px;
      box-shadow: 0 0 10px rgba(0,0,0,0.3);
    }
  </style>
</head>
<body>
  <div class="header">BiGi – Your OCBC Financial Companion</div>

  <!-- Dashboard Section -->
  <div class="dashboard">
    <div class="card">
      <h3>Profile</h3>
      <p><strong>Name:</strong> Sarah Tan</p>
      <p><strong>Income:</strong> $5,500/month</p>
      <p><strong>Child:</strong> 1 | Supporting Parents: Yes</p>
      <p><strong>Financial Health Score:</strong> 78/100</p>
    </div>

    <div class="card">
      <h3>Monthly Cash Flow</h3>
      <ul>
        <li>Income: $5,500</li>
        <li>Bills & Living: $2,500</li>
        <li>Parents Support: $800</li>
        <li>Savings: $1,200</li>
        <li>Investments: $300</li>
        <li>Education Fund: $700</li>
      </ul>
    </div>

    <div class="card">
      <h3>Child Education Goal</h3>
      <p>62% funded ($31,000 of $50,000)</p>
      <button>View Projection</button>
    </div>

    <div class="card">
      <h3>Retirement Readiness</h3>
      <p>Current Progress: 48%</p>
      <button>Generate Retirement Plan</button>
    </div>

    <div class="card">
      <h3>AI Recommendations</h3>
      <ul>
        <li>Increase education fund by $150/month</li>
        <li>Move $200/month into diversified low-risk investments</li>
        <li>Maintain 6-month emergency fund</li>
      </ul>
      <button>Apply Plan</button>
    </div>

    <div class="card">
      <h3>Budget Tracker</h3>
      <p>PayNow & Bills: On Track ✅</p>
      <p>Family Expenses: 85% of budget used</p>
      <p>Entertainment: 65% of budget used</p>
    </div>

    <div class="card">
      <h3>Scam Protection Center</h3>
      <p>No suspicious transactions detected.</p>
      <button>Run Security Check</button>
    </div>
  </div>

  <!-- Chat Section -->
  <div class="chat-section">
    <iframe 
      src="https://cdn.botpress.cloud/webchat/v3.6/shareable.html?configUrl=https://files.bpcontent.cloud/2026/07/02/17/20260702173108-EVMT9ZY3.json" 
      style="width:100%; height:100%; border:none;">
    </iframe>
  </div>
</body>
</html>

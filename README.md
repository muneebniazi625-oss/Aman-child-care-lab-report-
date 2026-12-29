# Aman-child-care-lab-report-
Online check patient reports
index.html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Aman Child Care Center - Lab Reports</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f0f5fa;
      color: #183047;
    }
    header {
      background: #087f8c;
      color: white;
      text-align: center;
      padding: 28px 12px;
    }
    header h1 { margin: 0 0 8px; }
    main {
      max-width: 480px;
      margin: 35px auto;
      padding: 25px;
      background: white;
      border-radius: 12px;
      box-shadow: 0 3px 15px #0001;
    }
    h2 { text-align: center; }
    label { display: block; margin: 18px 0 7px; }
    input {
      width: 100%;
      padding: 13px;
      border: 1px solid #ccd6df;
      border-radius: 7px;
      font-size: 16px;
    }
    button {
      width: 100%;
      margin-top: 22px;
      padding: 14px;
      background: #087f8c;
      color: white;
      border: 0;
      border-radius: 7px;
      font-size: 17px;
    }
    #message { text-align: center; margin-top: 15px; }
    footer { text-align: center; color: #667; padding: 20px; }
  </style>
</head>
<body>
  <header>
    <h1>Aman Child Care Center</h1>
    <p>Laboratory Reports Portal</p>
  </header>

  <main>
    <h2>Check Your Lab Report</h2>
    <p>Enter your MR Number and Date of Birth.</p>

    <form id="reportForm">
      <label for="mr">MR Number</label>
      <input id="mr" type="text" required placeholder="Enter MR Number">

      <label for="dob">Date of Birth</label>
      <input id="dob" type="date" required>

      <button type="submit">Check Report</button>
    </form>

    <p id="message"></p>
  </main>

  <footer>© Aman Child Care Center</footer>

  <script>
    document.getElementById("reportForm").addEventListener("submit", function(e) {
      e.preventDefault();
      document.getElementById("message").textContent =
        "Report lookup will be connected securely in the next step.";
    });
  </script>
</body>
</html>

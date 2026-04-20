<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>College Lost & Found</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #667eea, #764ba2);
      margin: 0;
      padding: 0;
    }.container {
  max-width: 900px;
  margin: 40px auto;
  background: white;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.2);
}

h1 {
  text-align: center;
  color: #333;
}

.image-box {
  text-align: center;
  margin-bottom: 20px;
}

.image-box img {
  width: 200px;
  border-radius: 10px;
}

.form-group {
  margin-bottom: 15px;
}

label {
  display: block;
  font-weight: bold;
  margin-bottom: 5px;
}

input, select, textarea {
  width: 100%;
  padding: 10px;
  border-radius: 6px;
  border: 1px solid #ccc;
}

textarea {
  resize: none;
  height: 80px;
}

.btn {
  background: #667eea;
  color: white;
  border: none;
  padding: 12px;
  width: 100%;
  border-radius: 8px;
  font-size: 16px;
  cursor: pointer;
}

.btn:hover {
  background: #5a67d8;
}

.output {
  margin-top: 20px;
  padding: 15px;
  background: #f3f3f3;
  border-radius: 8px;
  display: none;
}

  </style>
</head>
<body>  <div class="container">
    <h1>College Lost & Found System</h1><div class="image-box">
  <!-- Mock Picture -->
  <img src="https://via.placeholder.com/200?text=Lost+Item" alt="Lost Item">
</div>

<form id="lostForm">

  <div class="form-group">
    <label>Name</label>
    <input type="text" id="name" required>
  </div>

  <div class="form-group">
    <label>URN</label>
    <input type="text" id="urn" required>
  </div>

  <div class="form-group">
    <label>Section</label>
    <input type="text" id="section" required>
  </div>

  <div class="form-group">
    <label>Course</label>
    <input type="text" id="course" required>
  </div>

  <div class="form-group">
    <label>Select Lost Item</label>
    <select id="itemType">
      <option>Headphones</option>
      <option>Phone</option>
      <option>Charger</option>
      <option>Wallet</option>
      <option>Other</option>
    </select>
  </div>

  <div class="form-group">
    <label>Describe Appearance</label>
    <textarea id="appearance" placeholder="Color, brand, scratches, stickers..."></textarea>
  </div>

  <button type="submit" class="btn">Submit Report</button>
</form>

<div class="output" id="output"></div>

  </div>  <script>
    document.getElementById("lostForm").addEventListener("submit", function(e) {
      e.preventDefault();

      const name = document.getElementById("name").value;
      const urn = document.getElementById("urn").value;
      const section = document.getElementById("section").value;
      const course = document.getElementById("course").value;
      const item = document.getElementById("itemType").value;
      const appearance = document.getElementById("appearance").value;

      const outputBox = document.getElementById("output");
      outputBox.style.display = "block";

      outputBox.innerHTML = `
        <h3>Report Submitted ✅</h3>
        <p><b>Name:</b> ${name}</p>
        <p><b>URN:</b> ${urn}</p>
        <p><b>Section:</b> ${section}</p>
        <p><b>Course:</b> ${course}</p>
        <p><b>Item:</b> ${item}</p>
        <p><b>Appearance:</b> ${appearance}</p>
      `;
    });
  </script></body>
</html>

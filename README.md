# Prototype-GDG
Implementing to check AI is unbiased or NOT
<!DOCTYPE html>
<html>
<head>
  <title>Unbiased AI Decision</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <style>
    body { font-family: Arial; margin: 40px; background:#f4f6f8; }
    .box { background:white; padding:20px; border-radius:10px; box-shadow:0 0 10px #ccc; }
    button { padding:10px 15px; margin-top:10px; cursor:pointer; }
  </style>
</head>
<body>

<h1>🤖 Unbiased AI Decision Platform</h1>

<div class="box">
  <h3>Upload Dataset (CSV)</h3>
  <input type="file" id="fileInput">
  <br>
  <button onclick="analyze()">Analyze Bias</button>
</div>

<br>

<div class="box">
  <h3>📊 Results</h3>
  <p id="resultText">No data yet</p>
  <canvas id="chart" width="400" height="200"></canvas>
</div>

<br>

<div class="box">
  <h3>💡 Recommendation</h3>
  <p id="recommendation">-</p>
</div>

<script>
function analyze() {
  const file = document.getElementById("fileInput").files[0];
  if (!file) {
    alert("Upload CSV first");
    return;
  }

  const reader = new FileReader();
  reader.onload = function(e) {
    const text = e.target.result;
    const rows = text.split("\n").slice(1);

    let male = [], female = [];

    rows.forEach(r => {
      const [gender, selected] = r.split(",");
      if (gender === "Male") male.push(Number(selected));
      if (gender === "Female") female.push(Number(selected));
    });

    const avg = arr => arr.reduce((a,b)=>a+b,0)/arr.length || 0;

    const maleRate = avg(male);
    const femaleRate = avg(female);
    const bias = Math.abs(maleRate - femaleRate);

    document.getElementById("resultText").innerText =
      `Male Rate: ${maleRate.toFixed(2)} | Female Rate: ${femaleRate.toFixed(2)} | Bias: ${bias.toFixed(2)}`;

    document.getElementById("recommendation").innerText =
      bias > 0.1
      ? "⚠️ Bias detected. Consider rebalancing dataset or retraining model."
      : "✅ System is fair.";

    drawChart(maleRate, femaleRate);
  };
  reader.readAsText(file);
}

function drawChart(male, female) {
  const ctx = document.getElementById('chart').getContext('2d');

  new Chart(ctx, {
    type: 'bar',
    data: {
      labels: ['Male', 'Female'],
      datasets: [{
        label: 'Selection Rate',
        data: [male, female]
      }]
    }
  });
}
</script>

</body>
</html>

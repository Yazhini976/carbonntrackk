<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Carbon Emission Dashboard | CarbonTrack</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <style>
    :root {
      --bg-dark: #16232e;
      --green: #6ee7b7;
      --text: #e6f1ef;
      --text-muted: #b2c2c2;
      --border: #233447;
    }
    body {
      background: var(--bg-dark);
      color: var(--text);
      font-family: 'Segoe UI', Arial, sans-serif;
      margin: 0;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 2rem;
      padding-bottom: 2rem;
    }
    .heading {
      color: var(--green);
      text-align: center;
      font-size: 2rem;
      font-weight: 700;
      margin-top: 2rem;
    }
    .chart-container {
      background: #1e2d3a;
      border-radius: 18px;
      box-shadow: 0 4px 24px rgba(34, 197, 94, 0.07);
      padding: 2rem 2.5rem;
      margin: 0 auto;
      max-width: 900px;
      width: 95vw;
      display: flex;
      flex-direction: column;
      align-items: center;
    }
    canvas {
      background: transparent;
      border-radius: 12px;
      max-width: 100%;
      height: 420px !important;
      box-shadow: 0 2px 12px rgba(110,231,183,0.04);
    }
    @media (max-width: 700px) {
      .chart-container {
        padding: 1rem 0.5rem;
      }
      .heading {
        font-size: 1.3rem;
      }
    }
  </style>
</head>
<body>
  <h1 class="heading">📊 Carbon Emission Dashboard (Region & Company Wise)</h1>

  <!-- Predicted Growth Chart -->
  <div class="chart-container">
    <h2 class="heading" style="font-size:1.4rem; color:#ffd369;">Predicted Growth (Business as Usual)</h2>
    <canvas id="predictedChart"></canvas>
  </div>

  <!-- Controlled Scenario Chart -->
  <div class="chart-container">
    <h2 class="heading" style="font-size:1.4rem; color:#6ee7b7;">Controlled Scenario (With Actions)</h2>
    <canvas id="controlledChart"></canvas>
  </div>

  <script>
    // Labels: Region → Company → Year
    const regions = ['North', 'South', 'East', 'West'];
    const companies = ['Company A', 'Company B', 'Company C'];
    const years = [2026, 2027, 2028, 2029, 2030];

    // Helper to flatten Region → Company → Year data
    function generateLabels() {
      let labels = [];
      regions.forEach(region => {
        companies.forEach(company => {
          years.forEach(year => {
            labels.push(`${region} - ${company} - ${year}`);
          });
        });
      });
      return labels;
    }

    // Example Predicted Growth Data (Business as Usual)
    const predictedData = [];
    regions.forEach(() => {
      companies.forEach(() => {
        years.forEach(year => {
          predictedData.push(Math.floor(Math.random() * 3000) + 4000); // Random example values
        });
      });
    });

    // Example Controlled Scenario Data (With Actions)
    const controlledData = [];
    regions.forEach(() => {
      companies.forEach(() => {
        years.forEach(year => {
          controlledData.push(Math.floor(Math.random() * 3000) + 3500); // Random lower values
        });
      });
    });

    // Predicted Chart
    new Chart(document.getElementById('predictedChart').getContext('2d'), {
      type: 'line',
      data: {
        labels: generateLabels(),
        datasets: [{
          label: 'Predicted Carbon Emissions',
          data: predictedData,
          borderColor: 'rgba(110,231,183,0.95)',
          backgroundColor: 'rgba(110,231,183,0.13)',
          borderWidth: 3,
          pointRadius: 3,
          pointBackgroundColor: 'rgba(110,231,183,0.95)',
          tension: 0.3
        }]
      },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        plugins: {
          legend: { labels: { color: '#b2c2c2' } },
          title: {
            display: true,
            text: 'Predicted Carbon Emissions (No Action)',
            color: '#ffd369',
            font: { size: 16, weight: 'bold' }
          }
        },
        scales: {
          x: { ticks: { color: '#e6f1ef', autoSkip: true, maxTicksLimit: 15 }, grid: { color: '#233447' } },
          y: { ticks: { color: '#e6f1ef' }, grid: { color: '#233447' }, suggestedMin: 3000, suggestedMax: 7500 }
        }
      }
    });

    // Controlled Chart
    new Chart(document.getElementById('controlledChart').getContext('2d'), {
      type: 'line',
      data: {
        labels: generateLabels(),
        datasets: [{
          label: 'Controlled Carbon Emissions',
          data: controlledData,
          borderColor: 'rgba(110,231,183,0.85)',
          backgroundColor: 'rgba(110,231,183,0.1)',
          borderWidth: 3,
          pointRadius: 3,
          pointBackgroundColor: 'rgba(110,231,183,0.85)',
          tension: 0.3
        }]
      },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        plugins: {
          legend: { labels: { color: '#b2c2c2' } },
          title: {
            display: true,
            text: 'Controlled Carbon Emissions (With Actions)',
            color: '#6ee7b7',
            font: { size: 16, weight: 'bold' }
          }
        },
        scales: {
          x: { ticks: { color: '#e6f1ef', autoSkip: true, maxTicksLimit: 15 }, grid: { color: '#233447' } },
          y: { ticks: { color: '#e6f1ef' }, grid: { color: '#233447' }, suggestedMin: 3000, suggestedMax: 7500 }
        }
      }
    });
  </script>
</body>
</html>

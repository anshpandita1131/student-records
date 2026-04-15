<!DOCTYPE html>
<html lang="en" data-theme="light">

<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Student Report Dashboard</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        :root {
            --bg: #f7f6f2;
            --surface: #ffffff;
            --surface2: #f1efea;
            --border: #ddd7cc;
            --text: #1f2937;
            --muted: #6b7280;
            --primary: #0f766e;
            --primary2: #115e59;
            --accent: #e6fffb;
            --success: #2e7d32;
            --warn: #c97a10;
            --radius: 16px;
            --radius2: 12px;
        }

        [data-theme="dark"] {
            --bg: #111827;
            --surface: #1f2937;
            --surface2: #273244;
            --border: #374151;
            --text: #f9fafb;
            --muted: #9ca3af;
            --primary: #2dd4bf;
            --primary2: #14b8a6;
            --accent: #153a38;
            --success: #4ade80;
            --warn: #f59e0b;
        }

        * {
            box-sizing: border-box
        }

        body {
            margin: 0;
            font-family: 'Inter', sans-serif;
            background: var(--bg);
            color: var(--text);
        }

        .wrap {
            display: grid;
            grid-template-columns: 260px 1fr;
            min-height: 100vh;
        }

        .sidebar {
            background: var(--surface);
            border-right: 1px solid var(--border);
            padding: 24px;
        }

        .brand {
            font-size: 24px;
            font-weight: 800;
            margin-bottom: 24px;
            color: var(--primary);
        }

        .nav a {
            display: block;
            text-decoration: none;
            color: var(--text);
            padding: 12px 14px;
            border-radius: 12px;
            margin-bottom: 8px;
        }

        .nav a:hover {
            background: var(--accent);
            color: var(--primary)
        }

        .main {
            padding: 24px
        }

        .topbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 16px;
            flex-wrap: wrap;
            margin-bottom: 24px;
        }

        .title h1 {
            margin: 0;
            font-size: 32px
        }

        .title p {
            margin: 6px 0 0;
            color: var(--muted)
        }

        .btn {
            border: none;
            border-radius: 12px;
            padding: 12px 16px;
            cursor: pointer;
            font-weight: 700;
        }

        .btn-primary {
            background: var(--primary);
            color: #fff
        }

        .btn-secondary {
            background: var(--surface2);
            color: var(--text)
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(12, 1fr);
            gap: 20px;
        }

        .card {
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: var(--radius);
            padding: 20px;
        }

        .kpi {
            grid-column: span 3
        }

        .chart-card {
            grid-column: span 8
        }

        .profile-card {
            grid-column: span 4
        }

        .skills-card,
        .editor-card {
            grid-column: span 6
        }

        .muted {
            color: var(--muted)
        }

        .kpi-value {
            font-size: 34px;
            font-weight: 800;
            margin-top: 8px
        }

        .pill {
            display: inline-block;
            margin-top: 10px;
            background: var(--accent);
            color: var(--primary);
            padding: 8px 12px;
            border-radius: 999px;
            font-size: 14px;
            font-weight: 700;
        }

        .row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 16px;
            flex-wrap: wrap
        }

        .tabs {
            display: flex;
            gap: 10px;
            flex-wrap: wrap
        }

        .tab {
            border: 1px solid var(--border);
            background: transparent;
            color: var(--text);
            padding: 10px 14px;
            border-radius: 999px;
            cursor: pointer;
        }

        .tab.active {
            background: var(--primary);
            color: #fff;
            border-color: var(--primary)
        }

        .profile-item {
            background: var(--surface2);
            padding: 12px 14px;
            border-radius: 12px;
            margin-top: 12px;
        }

        .skill-item {
            margin-top: 16px
        }

        .skill-top {
            display: flex;
            justify-content: space-between;
            margin-bottom: 6px
        }

        .bar {
            height: 10px;
            background: var(--surface2);
            border-radius: 999px;
            overflow: hidden
        }

        .bar span {
            display: block;
            height: 100%;
            background: linear-gradient(90deg, var(--primary), #60a5fa)
        }

        .form-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 16px
        }

        .form-group {
            display: flex;
            flex-direction: column;
            gap: 8px;
            margin-top: 16px
        }

        label {
            font-weight: 700;
            font-size: 14px
        }

        input,
        textarea {
            border: 1px solid var(--border);
            background: var(--surface);
            color: var(--text);
            border-radius: 12px;
            padding: 12px 14px;
        }

        textarea {
            min-height: 110px;
            resize: vertical
        }

        .status {
            margin-top: 12px;
            font-weight: 700
        }

        .good {
            color: var(--success)
        }

        .warn {
            color: var(--warn)
        }

        @media (max-width:1024px) {
            .wrap {
                grid-template-columns: 1fr
            }

            .sidebar {
                border-right: none;
                border-bottom: 1px solid var(--border)
            }

            .kpi {
                grid-column: span 6
            }

            .chart-card,
            .profile-card,
            .skills-card,
            .editor-card {
                grid-column: span 12
            }
        }

        @media (max-width:720px) {

            .grid,
            .form-grid {
                grid-template-columns: 1fr
            }

            .kpi,
            .chart-card,
            .profile-card,
            .skills-card,
            .editor-card {
                grid-column: auto
            }

            .title h1 {
                font-size: 26px
            }
        }
    </style>
</head>

<body>
    <div class="wrap">
        <aside class="sidebar">
            <div class="brand">Student Report</div>
            <nav class="nav">
                <a href="#overview">Overview</a>
                <a href="#analytics">Analytics</a>
                <a href="#skills">Skills</a>
                <a href="#editor">Edit Report</a>
            </nav>
        </aside>

        <main class="main">
            <div class="topbar">
                <div class="title">
                    <h1>Student Performance Dashboard</h1>
                    <p>Day, month, year report with editable student details</p>
                </div>
                <div>
                    <button class="btn btn-secondary" id="themeToggle">Theme</button>
                </div>
            </div>

            <section class="grid" id="overview">
                <div class="card kpi">
                    <div class="muted">Attendance</div>
                    <div class="kpi-value" id="attendanceValue">--</div>
                    <div class="pill">Present status</div>
                </div>
                <div class="card kpi">
                    <div class="muted">Top Skill</div>
                    <div class="kpi-value" id="topSkill">--</div>
                    <div class="pill">Skill highlight</div>
                </div>
                <div class="card kpi">
                    <div class="muted">Average Score</div>
                    <div class="kpi-value" id="avgScore">--</div>
                    <div class="pill">Selected graph</div>
                </div>
                <div class="card kpi">
                    <div class="muted">Report Range</div>
                    <div class="kpi-value" id="rangeLabel">Day</div>
                    <div class="pill">Live selection</div>
                </div>

                <div class="card chart-card" id="analytics">
                    <div class="row">
                        <div>
                            <h2 style="margin:0">Performance Graph</h2>
                            <div class="muted">Track report by day, month, or year</div>
                        </div>
                        <div class="tabs">
                            <button class="tab active" data-range="day">Day</button>
                            <button class="tab" data-range="month">Month</button>
                            <button class="tab" data-range="year">Year</button>
                        </div>
                    </div>
                    <div style="margin-top:18px;height:360px">
                        <canvas id="reportChart"></canvas>
                    </div>
                </div>

                <div class="card profile-card">
                    <h2 style="margin:0">Student Details</h2>
                    <div id="studentInfo"></div>
                </div>

                <div class="card skills-card" id="skills">
                    <h2 style="margin:0">Skill Levels</h2>
                    <div class="muted">Editable skill bars</div>
                    <div id="skillsContainer"></div>
                </div>

                <div class="card editor-card" id="editor">
                    <h2 style="margin:0">Edit Student Report</h2>
                    <div class="muted">Update details, skills, and graph values</div>

                    <form id="editForm">
                        <div class="form-grid">
                            <div class="form-group">
                                <label for="name">Student Name</label>
                                <input id="name" required>
                            </div>
                            <div class="form-group">
                                <label for="className">Class</label>
                                <input id="className" required>
                            </div>
                            <div class="form-group">
                                <label for="rollNo">Roll Number</label>
                                <input id="rollNo" required>
                            </div>
                            <div class="form-group">
                                <label for="attendance">Attendance (%)</label>
                                <input id="attendance" type="number" min="0" max="100" required>
                            </div>
                        </div>

                        <div class="form-group">
                            <label for="notes">Teacher Notes</label>
                            <textarea id="notes"></textarea>
                        </div>

                        <div class="form-group">
                            <label for="skillsJson">Skills JSON</label>
                            <textarea id="skillsJson"></textarea>
                        </div>

                        <div class="form-group">
                            <label for="performanceJson">Performance JSON</label>
                            <textarea id="performanceJson"></textarea>
                        </div>

                        <button type="submit" class="btn btn-primary">Save Changes</button>
                        <div id="statusMessage" class="status"></div>
                    </form>
                </div>
            </section>
        </main>
    </div>

    <script>
        const state = {
            range: 'day',
            chart: null,
            theme: window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light',
            student: {
                name: 'Ansh Pandita',
                className: 'B.Tech CSE (AI/ML)',
                rollNo: 'GGSIPU-2026-101',
                attendance: 92,
                notes: 'Shows consistent progress in coding and frontend development.',
                performance: {
                    day: [72, 78, 80, 74, 85, 88, 91],
                    month: [68, 70, 74, 79, 81, 84, 86, 88, 85, 90, 92, 94],
                    year: [65, 69, 72, 74, 77]
                },
                skills: [
                    { name: 'C Programming', level: 85 },
                    { name: 'Python', level: 80 },
                    { name: 'JavaScript', level: 78 },
                    { name: 'HTML/CSS', level: 88 },
                    { name: 'Data Structures', level: 75 }
                ]
            }
        };

        const labelsMap = {
            day: ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun'],
            month: ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'],
            year: ['2022', '2023', '2024', '2025', '2026']
        };

        document.documentElement.setAttribute('data-theme', state.theme);

        function average(values) {
            return values.reduce((a, b) => a + b, 0) / values.length;
        }

        function topSkill(skills) {
            return [...skills].sort((a, b) => b.level - a.level)[0];
        }

        function renderStudentInfo() {
            document.getElementById('studentInfo').innerHTML = `
        <div class="profile-item"><strong>Name:</strong> ${state.student.name}</div>
        <div class="profile-item"><strong>Class:</strong> ${state.student.className}</div>
        <div class="profile-item"><strong>Roll No:</strong> ${state.student.rollNo}</div>
        <div class="profile-item"><strong>Notes:</strong> ${state.student.notes}</div>
      `;
        }

        function renderSkills() {
            document.getElementById('skillsContainer').innerHTML = state.student.skills.map(skill => `
        <div class="skill-item">
          <div class="skill-top">
            <span>${skill.name}</span>
            <strong>${skill.level}%</strong>
          </div>
          <div class="bar"><span style="width:${skill.level}%"></span></div>
        </div>
      `).join('');
        }

        function renderKpis() {
            const current = state.student.performance[state.range];
            document.getElementById('attendanceValue').textContent = state.student.attendance + '%';
            document.getElementById('topSkill').textContent = topSkill(state.student.skills).name;
            document.getElementById('avgScore').textContent = Math.round(average(current));
            document.getElementById('rangeLabel').textContent = state.range.charAt(0).toUpperCase() + state.range.slice(1);
        }

        function renderChart() {
            const ctx = document.getElementById('reportChart');
            const values = state.student.performance[state.range];
            const labels = labelsMap[state.range].slice(0, values.length);

            if (state.chart) state.chart.destroy();

            state.chart = new Chart(ctx, {
                type: 'line',
                data: {
                    labels,
                    datasets: [{
                        label: 'Performance Score',
                        data: values,
                        fill: true,
                        borderColor: getComputedStyle(document.documentElement).getPropertyValue('--primary').trim(),
                        backgroundColor: 'rgba(45,212,191,0.15)',
                        tension: 0.35,
                        pointRadius: 4,
                        pointHoverRadius: 6
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: { legend: { display: false } },
                    scales: {
                        y: { beginAtZero: true, max: 100 },
                        x: { grid: { display: false } }
                    }
                }
            });
        }

        function fillForm() {
            document.getElementById('name').value = state.student.name;
            document.getElementById('className').value = state.student.className;
            document.getElementById('rollNo').value = state.student.rollNo;
            document.getElementById('attendance').value = state.student.attendance;
            document.getElementById('notes').value = state.student.notes;
            document.getElementById('skillsJson').value = JSON.stringify(state.student.skills, null, 2);
            document.getElementById('performanceJson').value = JSON.stringify(state.student.performance, null, 2);
        }

        function renderAll() {
            renderStudentInfo();
            renderSkills();
            renderKpis();
            renderChart();
            fillForm();
        }

        document.querySelectorAll('.tab').forEach(tab => {
            tab.addEventListener('click', () => {
                document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
                tab.classList.add('active');
                state.range = tab.dataset.range;
                renderKpis();
                renderChart();
            });
        });

        document.getElementById('themeToggle').addEventListener('click', () => {
            state.theme = state.theme === 'dark' ? 'light' : 'dark';
            document.documentElement.setAttribute('data-theme', state.theme);
            renderChart();
        });

        document.getElementById('editForm').addEventListener('submit', (e) => {
            e.preventDefault();
            const status = document.getElementById('statusMessage');

            try {
                state.student.name = document.getElementById('name').value.trim();
                state.student.className = document.getElementById('className').value.trim();
                state.student.rollNo = document.getElementById('rollNo').value.trim();
                state.student.attendance = Number(document.getElementById('attendance').value);
                state.student.notes = document.getElementById('notes').value.trim();
                state.student.skills = JSON.parse(document.getElementById('skillsJson').value);
                state.student.performance = JSON.parse(document.getElementById('performanceJson').value);

                status.textContent = 'Student report updated successfully.';
                status.className = 'status good';
                renderAll();
            } catch (err) {
                status.textContent = 'Invalid JSON. Check skills and performance format.';
                status.className = 'status warn';
            }
        });

        renderAll();
    </script>
</body>

</html>

# Ex08 CAMU Schedule using Bootstrap
## Date:21/12/26

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>CAMU Schedule</title>
  <link rel="stylesheet" href="css/bootstrap.min.css">
  <link rel="stylesheet" href="css/style.css">
</head>
<body>

  <nav class="navbar camu-nav">
    <div class="container">
      <span class="navbar-brand mb-0 h1">CAMU</span>
      <span class="text-white-50 small">Student Schedule</span>
    </div>
  </nav>

  <main class="container py-4">

    <div class="d-flex flex-wrap justify-content-between align-items-end mb-3 gap-2">
      <div>
        <h1 class="h4 mb-1">My Class Schedule</h1>
        <p class="text-secondary mb-0" id="dateLine"></p>
      </div>
      <span class="badge text-bg-light border" id="nowBadge"></span>
    </div>

    <!-- Day selector -->
    <ul class="nav nav-pills camu-days mb-3" id="dayTabs" role="tablist"></ul>

    <!-- Timetable -->
    <div class="card shadow-sm">
      <div class="card-header bg-white fw-semibold" id="dayTitle"></div>
      <div class="table-responsive">
        <table class="table table-bordered align-middle mb-0 camu-table">
          <thead class="table-light">
            <tr>
              <th scope="col" style="width:12%">Period</th>
              <th scope="col" style="width:22%">Time</th>
              <th scope="col">Subject</th>
              <th scope="col" style="width:14%">Type</th>
              <th scope="col" style="width:14%">Venue</th>
            </tr>
          </thead>
          <tbody id="scheduleBody"></tbody>
        </table>
      </div>
    </div>

    <p class="text-secondary small mt-3 mb-0">
      Edit <code>js/schedule.js</code> to change subjects, timings and venues.
    </p>
  </main>

  <script src="js/schedule.js"></script>
  <script src="js/app.js"></script>
</body>
</html>


:root {
  --camu-blue: #1b4f8f;
  --camu-blue-dark: #123a6b;
  --camu-soft: #e8f0fa;
  --camu-now: #fff4cc;
}
body { background: #f3f6fa; }
.camu-nav { background: var(--camu-blue-dark); }
.camu-nav .navbar-brand { color: #fff; letter-spacing: .08em; font-weight: 700; }

.camu-days .nav-link { color: var(--camu-blue); background: #fff; border: 1px solid #cdd9e8; margin: 0 .35rem .35rem 0; }
.camu-days .nav-link.active { background: var(--camu-blue); border-color: var(--camu-blue); color: #fff; }
.camu-days .nav-link.today::after { content: " •"; }

.camu-table th { font-weight: 600; color: #34495e; }
.camu-table td.period { font-weight: 600; color: var(--camu-blue); }
.camu-table tr.break-row td { background: #f1f1f1; color: #6c757d; text-align: center; font-style: italic; }
.camu-table tr.now-row td { background: var(--camu-now); }
.camu-table tr.now-row td.period { box-shadow: inset 4px 0 0 #e0a800; }

.holiday { padding: 3rem 1rem; text-align: center; color: #6c757d; }
.holiday strong { display: block; font-size: 1.25rem; color: var(--camu-blue); margin-bottom: .25rem; }

@media (max-width: 576px) {
  .camu-table { font-size: .875rem; }
}

```


## OUTPUT:
![alt text](<Screenshot 2026-12-21 132522.png>)
![alt text](<Screenshot 2026-12-21 132539.png>)


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.

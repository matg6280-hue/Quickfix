<!DOCTYPE html>
<html lang="en">
<head>
  <title>LifeSolve - Problem Solver</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link rel="stylesheet" href="style.css">
</head>
<body>

<div class="app">
  <h1>LifeSolve</h1>
  <p>Solve Everyday Problems Instantly</p>

  <textarea id="problem" placeholder="Type your problem..."></textarea>
  <button onclick="solveProblem()">Solve</button>

  <div id="solution"></div>

  <h3>Saved Problems</h3>
  <ul id="savedList"></ul>

  <button onclick="logout()">Logout</button>
</div>

<script src="script.js"></script>
</body>
</html>body {
  font-family: Arial, sans-serif;
  background: linear-gradient(to right, #2c5364, #203a43, #0f2027);
  margin: 0;
  padding: 0;
  color: white;
}

.app {
  max-width: 400px;
  margin: auto;
  padding: 20px;
  margin-top: 60px;
  background: rgba(0,0,0,0.6);
  border-radius: 10px;
  text-align: center;
}

textarea {
  width: 100%;
  height: 80px;
  border-radius: 6px;
  padding: 10px;
  border: none;
}

button {
  width: 100%;
  padding: 12px;
  margin-top: 10px;
  background: #00c6ff;
  border: none;
  border-radius: 6px;
  font-size: 16px;
  cursor: pointer;
}

ul {
  list-style: none;
  padding: 0;
}

li {
  background: #111;
  margin: 6px 0;
  padding: 10px;
  border-radius: 6px;
}function solveProblem() {
  let problem = document.getElementById("problem").value;
  let solutionBox = document.getElementById("solution");

  if (problem.trim() === "") {
    solutionBox.innerHTML = "Please enter a problem.";
    return;
  }

  let solution = generateSolution(problem);

  solutionBox.innerHTML = `<strong>Solution:</strong> ${solution}`;
  saveProblem(problem);
}

function generateSolution(problem) {
  if (problem.includes("money")) return "Create a budget and track expenses.";
  if (problem.includes("stress")) return "Try exercise, breathing, and better sleep.";
  if (problem.includes("relationship")) return "Have honest communication.";
  if (problem.includes("school")) return "Use a study schedule and limit distractions.";
  return "Break your problem into smaller steps and take action.";
}

function saveProblem(problem) {
  let saved = JSON.parse(localStorage.getItem("problems")) || [];
  saved.push(problem);
  localStorage.setItem("problems", JSON.stringify(saved));
  loadSaved();
}

function loadSaved() {
  let list = JSON.parse(localStorage.getItem("problems")) || [];
  let ul = document.getElementById("savedList");
  ul.innerHTML = "";

  list.forEach(p => {
    let li = document.createElement("li");
    li.textContent = p;
    ul.appendChild(li);
  });
}

function logout() {
  window.location.href = "login.html";
}

loadSaved();<!DOCTYPE html>
<html>
<head>
  <title>Login - LifeSolve</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

<div class="app">
  <h2>Login / Sign Up</h2>

  <input id="email" type="email" placeholder="Email">
  <input id="password" type="password" placeholder="Password">

  <button onclick="login()">Login</button>
</div>

<script>
function login() {
  window.location.href = "index.html";
}
</script>

</body>
</html>
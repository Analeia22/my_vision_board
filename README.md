# my_vision_board
my first project 
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Vision Board 2028</title>
<style>
  body { font-family: Arial; background: #fff5f5; text-align: center; padding: 15px; }
  h1 { color: #b3122f; }
  .card { background: white; border-radius: 15px; padding: 15px; margin: 12px 0; box-shadow: 0 3px 10px #ddd; }
  .goal { font-size: 20px; font-weight: bold; margin: 8px; }
  button { background: #b3122f; color: white; border: none; padding: 10px 18px; border-radius: 20px; font-size: 16px; }
  input { padding: 10px; width: 70%; border-radius: 10px; border: 1px solid #ccc; }
  li { list-style: none; text-align: left; background: #ffeef0; padding: 10px; margin: 5px 0; border-radius: 10px; }
</style>
</head>
<body>

<h1>✨ My Vision Board ✨</h1>
<p>By 2028-NOV | I can and I will</p>

<div class="card">
  <div class="goal">🇰🇷 GKS - Korea Scholarship</div>
  <div class="goal">🎓 9.8 GPA</div>
  <div class="goal">🤖 AI Mastery</div>
  <div class="goal">💰 Financially Independent</div>
  <div class="goal">🎬 Content Creator</div>
</div>

<div class="card">
  <h2>Today's Habits</h2>
  <p><input type="checkbox" id="h1"> Study 2 hours</p>
  <p><input type="checkbox" id="h2"> Learn Korean 15 mins</p>
  <p><input type="checkbox" id="h3"> Drink 2L Water</p>
  <p><input type="checkbox" id="h4"> No Sugar Today</p>
  <p><input type="checkbox" id="h5"> No Negativity</p>
  <button onclick="checkProgress()">Check My Progress</button>
  <p id="result"></p>
</div>

<div class="card">
  <h2>My To-Do List</h2>
  <input id="task" placeholder="Type your task...">
  <button onclick="addTask()">Add</button>
  <ul id="list"></ul>
</div>

<script>
function checkProgress(){
  let total = 5;
  let done = 0;
  for(let i=1; i<=5; i++){
    if(document.getElementById("h"+i).checked) done++;
  }
  document.getElementById("result").innerText = "You did " + done + " / " + total + " today. Keep going! 💪";
}

function addTask(){
  let t = document.getElementById("task").value;
  if(t == "") return;
  let li = document.createElement("li");
  li.innerText = "✅ " + t;
  li.onclick = function(){ this.remove(); };
  document.getElementById("list").appendChild(li);
  document.getElementById("task").value = "";
}
</script>

</body>
</html>
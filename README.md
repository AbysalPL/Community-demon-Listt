# Community-demon-Listt
Discord members Levels 

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CDL - Community Demon List</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#10131b;color:#f1f3f8;font-family:Arial,sans-serif}
header{background:#191e2a;padding:28px 15px;text-align:center;border-bottom:1px solid #30394b}
header h1{margin:0;font-size:42px;letter-spacing:7px;color:#f0c75e}
header p{color:#aab4c8;letter-spacing:3px;font-size:12px}
nav{display:flex;justify-content:center;gap:25px;flex-wrap:wrap;padding:17px;background:#151a25}
nav a{color:white;text-decoration:none;font-weight:bold}
nav a:hover{color:#f0c75e}
.container{max-width:900px;margin:35px auto;padding:15px}
h2{color:#f0c75e}
.subtitle{color:#9da9bd;font-size:14px;line-height:1.6}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin:25px 0}
.stat{background:#1b2230;border:1px solid #30394b;padding:17px;border-radius:9px;text-align:center}
.stat strong{display:block;color:#f0c75e;font-size:25px}
.stat span{font-size:12px;color:#aab4c8}
.search{width:100%;padding:14px;margin:20px 0;background:#1c2331;border:1px solid #39445a;border-radius:8px;color:white;font-size:15px}
.level{display:flex;align-items:center;gap:15px;background:#1b2230;border:1px solid #30394b;padding:16px;margin-bottom:9px;border-radius:9px;cursor:pointer}
.level:hover{border-color:#e8bd54;background:#242d3e}
.rank{color:#e8bd54;font-size:22px;font-weight:bold;min-width:52px}
.level-info{flex:1}
.level-info strong{font-size:16px}
.level-info small{display:block;color:#9da9bd;margin-top:5px}
.difficulty{font-size:11px;padding:6px 9px;border-radius:5px;background:#49304c;color:#e5a5ff}
button{background:#e8bd54;color:#171717;border:0;border-radius:7px;padding:12px 18px;font-weight:bold;cursor:pointer}
button:hover{background:#ffd879}
form{display:grid;gap:12px;margin-top:20px}
input,select,textarea{width:100%;padding:13px;border-radius:7px;border:1px solid #39445a;background:#1c2331;color:white}
.panel{background:#1b2230;padding:20px;border-radius:10px;border:1px solid #30394b;margin-top:20px}
#details{display:none}
#message{color:#f0c75e}
footer{text-align:center;color:#68758a;padding:30px;border-top:1px solid #30394b;margin-top:50px}
.tabs{display:flex;gap:10px;flex-wrap:wrap}
.tabs button{background:#30394b;color:white}
.tabs button.active{background:#e8bd54;color:#171717}
@media(max-width:550px){
header h1{font-size:32px}
.difficulty{display:none}
.stats{grid-template-columns:1fr 1fr}
}
</style>
</head>
<body>

<header>
<h1>CDL</h1>
<p>COMMUNITY DEMON LIST</p>
</header>

<nav>
<a href="#ranking">Ranking</a>
<a href="#submit">Submit Level</a>
<a href="#unrated">Unrated</a>
<a href="#rules">Rules</a>
</nav>

<main class="container">

<section>
<h2>Welcome to CDL</h2>
<p class="subtitle">A community-driven Geometry Dash Demon List. Discover levels, compete for placements and submit your creations.</p>

<div class="stats">
<div class="stat"><strong>500</strong><span>Ranking slots</span></div>
<div class="stat"><strong id="levelCount">0</strong><span>Listed levels</span></div>
<div class="stat"><strong id="unratedCount">0</strong><span>Unrated submissions</span></div>
</div>
</section>

<section id="ranking">
<h2>Top 500</h2>
<p class="subtitle">One ranking. All Demon difficulties.</p>

<div class="tabs">
<button class="active" onclick="setTab('ranking',this)">Top 500</button>
<button onclick="setTab('unrated',this)">Unrated</button>
</div>

<input class="search" id="search" placeholder="Search levels or creators..." oninput="renderLevels()">

<div id="levels"></div>
<p id="empty" class="subtitle"></p>

<div id="details" class="panel">
<button onclick="closeDetails()">← Back</button>
<h2 id="detailName"></h2>
<p id="detailCreator"></p>
<p id="detailDifficulty"></p>
<p id="detailId"></p>
</div>
</section>

<section id="submit" style="margin-top:55px">
<h2>Submit a Level</h2>
<p class="subtitle">Send your creation to the CDL staff for review.</p>

<form id="submitForm">
<input id="levelName" placeholder="Level name" required>
<input id="creator" placeholder="Creator name" required>
<input id="levelId" placeholder="Geometry Dash level ID" required>
<select id="difficulty">
<option>Hard Demon</option>
<option>Insane Demon</option>
<option>Extreme Demon</option>
</select>
<input id="video" placeholder="Verification video URL">
<textarea id="description" placeholder="Additional information..." rows="4"></textarea>
<button type="submit">Submit Level</button>
</form>
<p id="message"></p>
</section>

<section id="unrated" style="margin-top:55px">
<h2>Unrated Submissions</h2>
<p class="subtitle">Levels waiting for staff review.</p>
<div id="unratedLevels"></div>
</section>

<section id="rules" style="margin-top:55px">
<h2>Rules</h2>
<div class="panel subtitle">
1. Only playable levels can be submitted.<br><br>
2. Levels must be verified.<br><br>
3. Staff reviews submissions.<br><br>
4. Every level competes in one ranking.<br><br>
5. Placements are decided by difficulty.<br><br>
6. Fake records and fraudulent submissions are forbidden.
</div>
</section>

</main>

<footer>
CDL — Community Demon List<br>
<small>Community project • 2026</small>
</footer>

<script>
const levels = [
{name:"Example Level",creator:"CDL Team",id:"123456",difficulty:"Extreme Demon"},
{name:"Example II",creator:"Player2",id:"123457",difficulty:"Insane Demon"},
{name:"Example III",creator:"Player3",id:"123458",difficulty:"Hard Demon"}
];

const submissions = [];
let currentTab = "ranking";

function setTab(tab,button){
currentTab=tab;
document.querySelectorAll(".tabs button").forEach(b=>b.classList.remove("active"));
button.classList.add("active");
renderLevels();
}

function renderLevels(){
const query=document.getElementById("search").value.toLowerCase();
const container=document.getElementById("levels");
container.innerHTML="";

const source=currentTab==="ranking"?levels:submissions;
const filtered=source.filter(l=>
l.name.toLowerCase().includes(query)||
l.creator.toLowerCase().includes(query)
);

document.getElementById("empty").textContent=filtered.length?"":"No levels found.";

filtered.forEach(level=>{
const rank=levels.indexOf(level)+1;
const div=document.createElement("div");
div.className="level";
div.innerHTML=`
<span class="rank">${currentTab==="ranking"?"#"+rank:"NEW"}</span>
<div class="level-info"><strong></strong><small></small></div>
<span class="difficulty"></span>`;
div.querySelector("strong").textContent=level.name;
div.querySelector("small").textContent="by "+level.creator;
div.querySelector(".difficulty").textContent=level.difficulty;
div.onclick=()=>showDetails(level,rank);
container.appendChild(div);
});

document.getElementById("levelCount").textContent=levels.length;
document.getElementById("unratedCount").textContent=submissions.length;
renderUnrated();
}

function renderUnrated(){
const box=document.getElementById("unratedLevels");
box.innerHTML="";
submissions.forEach(l=>{
const div=document.createElement("div");
div.className="level";
div.innerHTML="<div class='level-info'><strong></strong><small>Waiting for review</small></div>";
div.querySelector("strong").textContent=l.name+" — "+l.creator;
box.appendChild(div);
});
if(!submissions.length)box.textContent="No pending submissions.";
}

function showDetails(level,rank){
document.getElementById("details").style.display="block";
document.getElementById("detailName").textContent="#"+rank+" — "+level.name;
document.getElementById("detailCreator").textContent="Creator: "+level.creator;
document.getElementById("detailDifficulty").textContent="Difficulty: "+level.difficulty;
document.getElementById("detailId").textContent="Level ID: "+level.id;
document.getElementById("details").scrollIntoView({behavior:"smooth"});
}

function closeDetails(){
document.getElementById("details").style.display="none";
}

document.getElementById("submitForm").addEventListener("submit",function(e){
e.preventDefault();
const level={
name:document.getElementById("levelName").value.trim(),
creator:document.getElementById("creator").value.trim(),
id:document.getElementById("levelId").value.trim(),
difficulty:document.getElementById("difficulty").value,
video:document.getElementById("video").value.trim(),
description:document.getElementById("description").value.trim()
};
submissions.push(level);
document.getElementById("message").textContent="Submission added to this browser's demo Unrated list!";
this.reset();
renderLevels();
});

renderLevels();
</script>

</body>
</html>

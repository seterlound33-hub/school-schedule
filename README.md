# school-schedule

<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Моё расписание</title>
<style>
* { box-sizing: border-box; }
body {
  margin: 0; padding: 22px;
  background: #101116; color: white;
  font-family: Arial, sans-serif;
}
h1 { font-size: 25px; }
.card {
  background: #1d202a; border-radius: 20px;
  padding: 20px; margin: 15px 0;
}
.muted { color: #a5a9b8; }
.time { font-size: 38px; font-weight: bold; }
.subject { font-size: 25px; font-weight: bold; }
.next { padding: 12px 0; border-top: 1px solid #353946; }
</style>
</head>
<body>
<h1>Моё расписание 📚</h1>
<div class="muted" id="date"></div>

<div class="card">
  <div class="muted">ТЕКУЩЕЕ ВРЕМЯ</div>
  <div class="time" id="clock">--:--:--</div>
  <div class="muted" id="status">Загрузка...</div>
  <div class="subject" id="current">—</div>
  <div id="remaining" class="muted"></div>
</div>

<div class="card">
  <h3>Следующие уроки</h3>
  <div id="upcoming"></div>
</div>

<div class="card">
  <h3>Расписание на сегодня</h3>
  <div id="all"></div>
</div>

<script>
const schedule = {
1:["Алгебра","Разговоры о важном","Русский язык","Литература","История","Труд","Информатика"],
2:["Алгебра","Английский язык","Музыка","Химия","Русский язык","Литература","Геометрия"],
3:["Русский язык","Физкультура","История","Геометрия","Физика","Вероятность и статистика","Химия"],
4:["","Физика","Биология","Родной язык","География","История","Биология"],
5:["Английский язык","География","ОБЗР","Английский язык","Родной язык","Алгебра","Физкультура"]
};

const times = [
["13:50","14:25"],["14:30","15:05"],
["15:10","15:45"],["15:50","16:25"],
["16:30","17:05"],["17:10","17:45"],
["17:50","18:25"]
];

function update() {
 const now = new Date();
 const day = now.getDay();
 const lessons = schedule[day] || [];
 const mins = now.getHours()*60+now.getMinutes();
 document.getElementById("clock").textContent =
 now.toLocaleTimeString("ru-RU");
 document.getElementById("date").textContent =
 now.toLocaleDateString("ru-RU",{weekday:"long",day:"numeric",month:"long"});

 let current = -1, next = [];
 times.forEach((t,i)=>{
  const start=+t[0].slice(0,2)*60 + +t[0].slice(3);
  const end=+t[1].slice(0,2)*60 + +t[1].slice(3);
  if(mins>=start && mins<end) current=i;
  if(start>mins) next.push(i);
 });

 const name=i=>lessons[i] || "Урок не указан";
 document.getElementById("current").textContent =
 current>=0 ? name(current) : "Сейчас нет урока";
 document.getElementById("status").textContent =
 current>=0 ? "СЕЙЧАС ИДЁТ УРОК №"+(current+1) :
 mins<830 ? "Уроки ещё не начались" : "Уроки закончились";
 document.getElementById("remaining").textContent =
 current>=0 ? "До конца: "+(times[current][1].slice(0,2)*60+ +times[current][1].slice(3)-mins)+" мин." : "";

 document.getElementById("upcoming").innerHTML =
 next.slice(0,2).map(i=>`<div class="next">${name(i)} <span class="muted">${times[i][0]}</span></div>`).join("") || "Больше уроков нет";

 document.getElementById("all").innerHTML =
 lessons.map((s,i)=>`<div class="next">${i+1}. ${s || "Не указан"} <span class="muted">${times[i][0]}–${times[i][1]}</span></div>`).join("");
}
update();
setInterval(update,1000);
</script>
</body>
</html>

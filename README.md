<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<title>مغامرة الليل</title>

<style>
body{
    background:#111;
    color:white;
    text-align:center;
    font-family:Arial;
    padding:30px;
}

.box{
    max-width:600px;
    margin:auto;
    background:#222;
    padding:25px;
    border-radius:15px;
}

button{
    padding:15px 25px;
    margin:10px;
    font-size:18px;
    cursor:pointer;
    border-radius:10px;
}
</style>
</head>

<body>

<div class="box">
<h1>🌙 مغامرة الليل</h1>

<p id="story"></p>
<div id="buttons"></div>

</div>


<script>

let story=document.getElementById("story");
let buttons=document.getElementById("buttons");


function show(text, options){

story.innerHTML=text;
buttons.innerHTML="";

options.forEach(o=>{
let b=document.createElement("button");
b.innerHTML=o.text;
b.onclick=o.action;
buttons.appendChild(b);
});

}


function end(text){

story.innerHTML=text;
buttons.innerHTML="";

let b=document.createElement("button");
b.innerHTML="🔄 إعادة اللعب";
b.onclick=start;
buttons.appendChild(b);

}


function start(){

show("كنت تمشي في الليل، رأيت رجلاً يتجه نحوك",[
{
text:"🏃 أسرع",
action:()=>show("بدأ الرجل بأسرع نحوك",[
{
text:"اهرب",
action:()=>end("🏠 وصلت إلى منزلك. نهاية آمنة")
},
{
text:"قاتله",
action:()=>show("قاتلته ووقع على الأرض",[
{
text:"اضربه في فكه",
action:()=>show("وجدت سكيناً معه",[
{
text:"خذ السكين",
action:()=>end("🔪 أخذت السكين ونجوت. نهاية غامضة")
},
{
text:"اتركه",
action:()=>end("🚶 تركته وذهبت بعيداً")
}
])
}
])
}
])
},

{
text:"🗣 تحدث معه",
action:()=>end("قال لك: كان يجب أن تهرب... نهاية سيئة")
}

]);

}


start();

</script>

</body>
</html>

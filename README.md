<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MINU COMPUTER CENTRE</title>

<style>
body{font-family:Arial;margin:0;background:#eef2f7;}
header{background:#111;color:#fff;text-align:center;padding:20px;}
.container{padding:20px;}

.card{
background:#fff;
padding:15px;
margin:10px 0;
border-radius:10px;
box-shadow:0 2px 5px rgba(0,0,0,0.1);
}

input,select,button{
width:100%;
padding:10px;
margin:5px 0;
border-radius:5px;
border:1px solid #ccc;
}

button{
background:#007bff;
color:#fff;
border:none;
cursor:pointer;
}

.whatsapp{
background:#25D366;
color:#fff;
padding:10px;
display:block;
text-align:center;
text-decoration:none;
border-radius:5px;
margin-top:10px;
}

.qr{
text-align:center;
}

.hidden{display:none;}
</style>
</head>

<body>

<header>
<h2>MINU COMPUTER CENTRE</h2>
<p>Admission Open 2026</p>
</header>

<div class="container">

<!-- LOGIN -->
<div id="login">
<h3>Admin Login</h3>
<input type="text" id="user" placeholder="Username">
<input type="password" id="pass" placeholder="Password">
<button onclick="login()">Login</button>
</div>

<!-- MAIN -->
<div id="main" class="hidden">

<h3>📚 Courses</h3>

<div class="card">
Basic Computer ₹1599
<a href="#" class="whatsapp" onclick="sendWA('Basic Computer')">Enroll</a>
</div>

<div class="card">
ADCA ₹3499
<a href="#" class="whatsapp" onclick="sendWA('ADCA')">Enroll</a>
</div>

<h3>💳 Payment</h3>

<div class="card qr">
<p>Scan & Pay</p>
<img src="https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=upi://pay?pa=YOURUPI@upi" alt="QR">
<p>UPI ID: minuonlinesevacentre-2@okaxis</p>
</div>

<h3>🧾 Registration</h3>

<form id="form">
<input type="text" id="name" placeholder="Name" required>
<input type="text" id="phone" placeholder="Phone" required>

<select id="course">
<option>Basic Computer</option>
<option>ADCA</option>
<option>Tally</option>
</select>

<input type="file" id="payment">

<button type="submit">Submit</button>
</form>

<button onclick="downloadCert()">🎓 Download Certificate</button>

<h3>📊 Students</h3>
<div id="list"></div>

</div>

</div>

<script type="module">
import { initializeApp } from "https://www.gstatic.com/firebasejs/12.11.0/firebase-app.js";
import { getFirestore, collection, addDoc, getDocs } from "https://www.gstatic.com/firebasejs/12.11.0/firebase-firestore.js";

const firebaseConfig = {
  apiKey: "AIzaSyA7jPIvmrEJZMZMF3ezkpC8KWeGFYTv6f8",
  authDomain: "minu-computer-centre.firebaseapp.com",
  projectId: "minu-computer-centre",
  storageBucket: "minu-computer-centre.firebasestorage.app",
  messagingSenderId: "192538059542",
  appId: "1:192538059542:web:bfa7538955e0816452e637"
};

const app = initializeApp(firebaseConfig);
const db = getFirestore(app);

// LOGIN
window.login = function(){
  let u = document.getElementById("user").value;
  let p = document.getElementById("pass").value;

  if(u==="admin" && p==="1234"){
    document.getElementById("login").style.display="none";
    document.getElementById("main").style.display="block";
    loadData();
  } else {
    alert("Wrong Login");
  }
}

// SAVE DATA
document.getElementById("form").addEventListener("submit", async (e)=>{
  e.preventDefault();

  let name = document.getElementById("name").value;
  let phone = document.getElementById("phone").value;
  let course = document.getElementById("course").value;

  await addDoc(collection(db,"students"),{
    name, phone, course
  });

  alert("Submitted ✅");
  document.getElementById("form").reset();
  loadData();
});

// LOAD DATA
async function loadData(){
  let list = document.getElementById("list");
  list.innerHTML="";

  const data = await getDocs(collection(db,"students"));
  data.forEach((doc)=>{
    let d = doc.data();

    list.innerHTML += `
    <div class="card">
    <b>${d.name}</b><br>
    ${d.phone}<br>
    ${d.course}
    </div>`;
  });
}

// WHATSAPP
window.sendWA = function(course){
  let url = "https://wa.me/917033351612?text=I want to join "+course;
  window.open(url);
}

// CERTIFICATE
window.downloadCert = function(){
  alert("Certificate Download Coming Soon 🎓");
}
</script>

</body>
</html>

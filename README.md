<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#08111f">
<title>SureBet Arena | Football Predictions</title>

<style>
*{
  box-sizing:border-box;
  margin:0;
  padding:0;
  font-family:Arial,sans-serif;
}

body{
  background:#08111f;
  color:#fff;
  min-height:100vh;
}

header{
  background:#101e31;
  padding:18px;
  display:flex;
  justify-content:space-between;
  align-items:center;
  border-bottom:1px solid #263750;
}

.logo{
  font-size:22px;
  font-weight:bold;
  color:#22d39a;
}

header button{
  padding:9px 14px;
  border:0;
  border-radius:7px;
  background:#e74c3c;
  color:white;
  cursor:pointer;
}

.container{
  width:94%;
  max-width:1050px;
  margin:25px auto;
}

.card{
  background:#122137;
  padding:20px;
  border-radius:12px;
  margin-bottom:20px;
  border:1px solid #263750;
}

h2,h3{
  margin-bottom:15px;
}

p{
  line-height:1.6;
  color:#c4d0df;
}

input,select{
  width:100%;
  padding:13px;
  margin:8px 0 14px;
  border:1px solid #344a65;
  border-radius:7px;
  background:#091526;
  color:white;
  outline:none;
}

button{
  cursor:pointer;
}

.primary{
  width:100%;
  padding:13px;
  border:0;
  border-radius:7px;
  background:#16b981;
  color:#fff;
  font-weight:bold;
  font-size:15px;
}

.secondary{
  padding:10px 15px;
  background:#263b56;
  border:0;
  border-radius:7px;
  color:white;
}

.danger{
  background:#e74c3c;
}

.hidden{
  display:none!important;
}

.tabs{
  display:flex;
  gap:10px;
  flex-wrap:wrap;
  margin-bottom:18px;
}

.tabs button{
  padding:11px 15px;
  background:#263b56;
  color:white;
  border:0;
  border-radius:7px;
}

.tabs button.active{
  background:#16b981;
}

.grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
  gap:15px;
}

.plan{
  background:#0a182a;
  border:1px solid #344a65;
  padding:18px;
  border-radius:10px;
}

.plan h3{
  color:#22d39a;
}

.price{
  font-size:25px;
  font-weight:bold;
  margin:12px 0;
}

.plan button{
  margin-top:15px;
}

.prediction{
  background:#0a182a;
  border-left:4px solid #16b981;
  padding:16px;
  border-radius:8px;
  margin-bottom:12px;
}

.prediction.vip{
  border-left-color:#e5b93f;
}

.badge{
  display:inline-block;
  background:#16b981;
  padding:5px 9px;
  border-radius:5px;
  font-size:12px;
  margin-bottom:10px;
}

.badge.vipbadge{
  background:#b88b18;
}

.status{
  padding:10px;
  background:#091526;
  border-radius:7px;
  margin-top:10px;
  color:#f5c542;
}

.small{
  font-size:13px;
  color:#9eafc4;
}

.message{
  padding:12px;
  border-radius:7px;
  margin:10px 0;
  display:none;
}

.success{
  background:#124d39;
  color:#a7f3d0;
}

.error{
  background:#542020;
  color:#ffc3c3;
}

footer{
  text-align:center;
  padding:25px;
  color:#8294aa;
  font-size:13px;
}
</style>
</head>

<body>

<header>
  <div class="logo">⚽ SUREBET ARENA</div>
  <button id="logoutBtn" class="hidden">Logout</button>
</header>

<!-- AUTHENTICATION -->
<div class="container" id="authSection">

  <div class="card">
    <h2>Welcome to SureBet Arena</h2>
    <p>Register or log in to access football predictions and subscription plans.</p>
  </div>

  <div class="tabs">
    <button id="loginTab" class="active">Login</button>
    <button id="registerTab">Create Account</button>
  </div>

  <div class="card" id="loginForm">
    <h2>Login</h2>

    <div id="loginMessage" class="message error"></div>

    <label>Email Address</label>
    <input type="email" id="loginEmail" placeholder="Enter your email">

    <label>Password</label>
    <input type="password" id="loginPassword" placeholder="Enter your password">

    <button class="primary" id="loginBtn">Login</button>
  </div>

  <div class="card hidden" id="registerForm">
    <h2>Create Your Account</h2>

    <div id="registerMessage" class="message error"></div>

    <label>Full Name</label>
    <input type="text" id="fullName" placeholder="Enter your full name">

    <label>Phone Number</label>
    <input type="tel" id="phone" placeholder="Enter your phone number">

    <label>Email Address</label>
    <input type="email" id="registerEmail" placeholder="Enter your email">

    <label>Password</label>
    <input type="password" id="registerPassword" placeholder="Create password">

    <label>Confirm Password</label>
    <input type="password" id="confirmPassword" placeholder="Confirm password">

    <button class="primary" id="registerBtn">Create Account</button>
  </div>

</div>


<!-- USER DASHBOARD -->
<div class="container hidden" id="dashboard">

  <div class="card">
    <h2>Welcome, <span id="userName">User</span> 👋</h2>
    <p>Welcome to your SureBet Arena dashboard.</p>

    <div class="status" id="subscriptionInfo">
      Checking subscription...
    </div>
  </div>

  <div class="tabs">
    <button class="active" data-page="homePage">Dashboard</button>
    <button data-page="plansPage">Subscription</button>
    <button data-page="paymentPage">Make Payment</button>
    <button data-page="standardPage">Standard Predictions</button>
    <button data-page="vipPage">VIP Predictions</button>
    <button data-page="profilePage">My Account</button>
  </div>


  <!-- HOME -->
  <section id="homePage">

    <div class="card">
      <h2>My Dashboard</h2>
      <p>Manage your subscription and view your available predictions.</p>

      <div class="grid" style="margin-top:18px">
        <div class="plan">
          <h3>Subscription</h3>
          <p id="homeSubscription">Inactive</p>
        </div>

        <div class="plan">
          <h3>Account</h3>
          <p id="homeEmail">Loading...</p>
        </div>
      </div>
    </div>

    <div class="card">
      <h2>How SureBet Arena Works</h2>
      <p>1. Choose your subscription.</p>
      <p>2. Make payment using the displayed bank details.</p>
      <p>3. Upload your payment receipt.</p>
      <p>4. Wait for administrator verification.</p>
      <p>5. Once approved, access your eligible predictions.</p>
    </div>

  </section>


  <!-- SUBSCRIPTION PLANS -->
  <section id="plansPage" class="hidden">

    <div class="card">
      <h2>Choose Your Subscription</h2>
      <p>Select a plan to request access to SureBet Arena predictions.</p>
    </div>

    <div class="grid">

      <div class="plan">
        <h3>Daily Plan</h3>
        <div class="price">₦1,000</div>
        <p>Access duration: 1 day</p>
        <button class="primary choosePlan" data-plan="Daily" data-amount="1000">
          Select Daily
        </button>
      </div>

      <div class="plan">
        <h3>Weekly Plan</h3>
        <div class="price">₦3,000</div>
        <p>Access duration: 7 days</p>
        <button class="primary choosePlan" data-plan="Weekly" data-amount="3000">
          Select Weekly
        </button>
      </div>

      <div class="plan">
        <h3>Monthly Plan</h3>
        <div class="price">₦10,000</div>
        <p>Access duration: 30 days</p>
        <button class="primary choosePlan" data-plan="Monthly" data-amount="10000">
          Select Monthly
        </button>
      </div>

      <div class="plan">
        <h3>VIP Plan ⭐</h3>
        <div class="price">₦20,000</div>
        <p>Access duration: 30 days</p>
        <p>Eligible for VIP predictions.</p>
        <button class="primary choosePlan" data-plan="VIP" data-amount="20000">
          Select VIP
        </button>
      </div>

    </div>

  </section>


  <!-- PAYMENT -->
  <section id="paymentPage" class="hidden">

    <div class="card">
      <h2>Make Payment</h2>

      <p>Selected Plan:</p>
      <h3 id="selectedPlan">Not selected</h3>

      <p>Payment Amount:</p>
      <h2 id="selectedAmount" style="color:#22d39a">₦0</h2>
    </div>

    <div class="card">
      <h2>Bank Transfer Details</h2>

      <p>Bank Name: <strong>OPay</strong></p>
      <p>Account Number: <strong id="accountNumber">6587578800</strong></p>
      <p>Account Name: <strong>Anslem Chukwuebuka Agbom</strong></p>

      <button class="secondary" id="copyAccount">Copy Account Number</button>

      <p class="small" style="margin-top:15px">
        Transfer the exact amount for your selected subscription.
        Upload your payment receipt after making payment.
      </p>
    </div>

    <div class="card">
      <h2>Upload Payment Receipt</h2>

      <div id="paymentMessage" class="message error"></div>

      <label>Upload receipt image</label>
      <input type="file" id="receiptFile" accept="image/*">

      <button class="primary" id="submitPayment">
        Submit Payment for Verification
      </button>

      <p class="small" style="margin-top:12px">
        Your payment will remain pending until an administrator verifies it.
      </p>
    </div>

  </section>


  <!-- STANDARD PREDICTIONS -->
  <section id="standardPage" class="hidden">

    <div class="card">
      <h2>Standard Predictions ⚽</h2>
      <p>Predictions approved and published by the SureBet Arena administrator.</p>
    </div>

    <div id="standardPredictions">
      <p>Loading predictions...</p>
    </div>

  </section>


  <!-- VIP PREDICTIONS -->
  <section id="vipPage" class="hidden">

    <div class="card">
      <h2>VIP Predictions ⭐</h2>
      <p>Exclusive predictions for active VIP subscribers.</p>
    </div>

    <div id="vipPredictions">
      <p>Checking VIP access...</p>
    </div>

  </section>


  <!-- PROFILE -->
  <section id="profilePage" class="hidden">

    <div class="card">
      <h2>My Account</h2>

      <p>Full Name</p>
      <h3 id="profileName">Loading...</h3>

      <p>Phone Number</p>
      <h3 id="profilePhone">Loading...</h3>

      <p>Email Address</p>
      <h3 id="profileEmail">Loading...</h3>

      <p>Subscription</p>
      <h3 id="profilePlan">Inactive</h3>

      <p>Subscription Expiry</p>
      <h3 id="profileExpiry">Not active</h3>
    </div>

    <div class="card">
      <h2>Payment History</h2>
      <div id="paymentHistory">Loading...</div>
    </div>

  </section>

</div>


<footer>
  <p>© 2026 SureBet Arena. All rights reserved.</p>
  <p>Football predictions are estimates, not guaranteed results. Bet responsibly.</p>
</footer>


<script type="module">

import { initializeApp }
from "https://www.gstatic.com/firebasejs/12.6.0/firebase-app.js";

import {
  getAuth,
  createUserWithEmailAndPassword,
  signInWithEmailAndPassword,
  signOut,
  onAuthStateChanged
}
from "https://www.gstatic.com/firebasejs/12.6.0/firebase-auth.js";

import {
  getFirestore,
  doc,
  setDoc,
  getDoc,
  collection,
  addDoc,
  getDocs,
  query,
  where,
  serverTimestamp
}
from "https://www.gstatic.com/firebasejs/12.6.0/firebase-firestore.js";

import {
  getStorage,
  ref,
  uploadBytes
}
from "https://www.gstatic.com/firebasejs/12.6.0/firebase-storage.js";


const firebaseConfig = {
  apiKey: "AIzaSyAZI3slfdnh_5h_Bl4IvnBQWq2KMaOPPec",
  authDomain: "storyverse-sure-prediction.firebaseapp.com",
  projectId: "storyverse-sure-prediction",
  storageBucket: "storyverse-sure-prediction.firebasestorage.app",
  messagingSenderId: "277810608816",
  appId: "1:277810608816:web:48a27a911f3da4a4181975",
  measurementId: "G-7Q6EP35FV3"
};

const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const storage = getStorage(app);


let currentUser = null;
let currentProfile = null;
let selectedPlan = "";
let selectedAmount = 0;


const $ = id => document.getElementById(id);


function showMessage(id,message,type="error"){
  const box = $(id);
  box.textContent = message;
  box.className = "message " + (type === "success" ? "success" : "error");
  box.style.display = "block";
}


function hideMessage(id){
  $(id).style.display = "none";
}


function money(amount){
  return "₦" + Number(amount || 0).toLocaleString("en-NG");
}


function activeSubscription(profile){
  if(!profile || profile.subscriptionStatus !== "active") return false;

  let expiry = profile.expiresAt;

  if(expiry && typeof expiry.toDate === "function"){
    expiry = expiry.toDate();
  }else if(expiry){
    expiry = new Date(expiry);
  }

  return expiry instanceof Date &&
         !isNaN(expiry.getTime()) &&
         expiry.getTime() > Date.now();
}


function isVip(){
  return activeSubscription(currentProfile) &&
         currentProfile.plan === "VIP";
}


// AUTH TABS

$("loginTab").onclick = () => {
  $("loginForm").classList.remove("hidden");
  $("registerForm").classList.add("hidden");
  $("loginTab").classList.add("active");
  $("registerTab").classList.remove("active");
};

$("registerTab").onclick = () => {
  $("registerForm").classList.remove("hidden");
  $("loginForm").classList.add("hidden");
  $("registerTab").classList.add("active");
  $("loginTab").classList.remove("active");
};


// REGISTER

$("registerBtn").onclick = async () => {

  hideMessage("registerMessage");

  const fullName = $("fullName").value.trim();
  const phone = $("phone").value.trim();
  const email = $("registerEmail").value.trim();
  const password = $("registerPassword").value;
  const confirm = $("confirmPassword").value;

  if(!fullName || !phone || !email || !password || !confirm){
    return showMessage("registerMessage","Please fill in all fields.");
  }

  if(password.length < 6){
    return showMessage("registerMessage","Password must contain at least 6 characters.");
  }

  if(password !== confirm){
    return showMessage("registerMessage","Passwords do not match.");
  }

  $("registerBtn").disabled = true;
  $("registerBtn").textContent = "Creating account...";

  try{

    const credential = await createUserWithEmailAndPassword(
      auth,email,password
    );

    await setDoc(doc(db,"users",credential.user.uid),{
      uid:credential.user.uid,
      fullName,
      phone,
      email,
      subscriptionStatus:"inactive",
      plan:"",
      createdAt:serverTimestamp()
    });

    alert("Account created successfully!");

  }catch(error){
    showMessage("registerMessage",error.message);
  }

  $("registerBtn").disabled = false;
  $("registerBtn").textContent = "Create Account";
};


// LOGIN

$("loginBtn").onclick = async () => {

  hideMessage("loginMessage");

  const email = $("loginEmail").value.trim();
  const password = $("loginPassword").value;

  if(!email || !password){
    return showMessage("loginMessage","Enter your email and password.");
  }

  $("loginBtn").disabled = true;
  $("loginBtn").textContent = "Logging in...";

  try{

    await signInWithEmailAndPassword(auth,email,password);

  }catch(error){
    showMessage("loginMessage",error.message);
  }

  $("loginBtn").disabled = false;
  $("loginBtn").textContent = "Login";
};


// LOGOUT

$("logoutBtn").onclick = async () => {
  await signOut(auth);
};


// NAVIGATION

document.querySelectorAll("[data-page]").forEach(button => {

  button.onclick = () => {

    document.querySelectorAll("[data-page]").forEach(b=>{
      b.classList.remove("active");
    });

    button.classList.add("active");

    document.querySelectorAll("#dashboard section").forEach(section=>{
      section.classList.add("hidden");
    });

    $(button.dataset.page).classList.remove("hidden");

    if(button.dataset.page === "standardPage"){
      loadPredictions("standard");
    }

    if(button.dataset.page === "vipPage"){
      loadPredictions("vip");
    }

    if(button.dataset.page === "profilePage"){
      loadPaymentHistory();
    }

  };

});


// SELECT SUBSCRIPTION

document.querySelectorAll(".choosePlan").forEach(button=>{

  button.onclick = () => {

    selectedPlan = button.dataset.plan;
    selectedAmount = Number(button.dataset.amount);

    $("selectedPlan").textContent = selectedPlan;
    $("selectedAmount").textContent = money(selectedAmount);

    openPage("paymentPage");
  };

});


function openPage(page){

  document.querySelectorAll("#dashboard section").forEach(section=>{
    section.classList.add("hidden");
  });

  $(page).classList.remove("hidden");

  document.querySelectorAll("[data-page]").forEach(button=>{
    button.classList.toggle("active",button.dataset.page === page);
  });

}


// COPY ACCOUNT

$("copyAccount").onclick = async () => {

  try{
    await navigator.clipboard.writeText("6587578800");
    alert("Account number copied!");
  }catch(error){
    alert("Account number: 6587578800");
  }

};


// SUBMIT PAYMENT

$("submitPayment").onclick = async () => {

  hideMessage("paymentMessage");

  if(!currentUser){
    return showMessage("paymentMessage","Please log in first.");
  }

  if(!selectedPlan || !selectedAmount){
    return showMessage("paymentMessage","Please select a subscription plan first.");
  }

  const file = $("receiptFile").files[0];

  if(!file){
    return showMessage("paymentMessage","Please upload your payment receipt.");
  }

  if(!file.type.startsWith("image/")){
    return showMessage("paymentMessage","Please upload an image file.");
  }

  if(file.size > 5 * 1024 * 1024){
    return showMessage("paymentMessage","Receipt must not exceed 5MB.");
  }

  $("submitPayment").disabled = true;
  $("submitPayment").textContent = "Submitting...";

  try{

    const paymentRef = doc(collection(db,"payments"));
    const filePath = "paymentProofs/" +
                     currentUser.uid + "/" +
                     paymentRef.id;

    await uploadBytes(ref(storage,filePath),file);

    await setDoc(paymentRef,{
      paymentId:paymentRef.id,
      uid:currentUser.uid,
      fullName:currentProfile.fullName || "",
      email:currentUser.email,
      plan:selectedPlan,
      amount:selectedAmount,
      proofPath:filePath,
      status:"pending",
      createdAt:serverTimestamp()
    });

    showMessage(
      "paymentMessage",
      "Payment submitted successfully. Please wait for administrator verification.",
      "success"
    );

    $("receiptFile").value = "";

    await loadPaymentHistory();

  }catch(error){

    showMessage("paymentMessage","Payment submission failed: " + error.message);

  }

  $("submitPayment").disabled = false;
  $("submitPayment").textContent = "Submit Payment for Verification";

};


// LOAD USER PROFILE

async function loadProfile(user){

  const profileRef = doc(db,"users",user.uid);
  const snapshot = await getDoc(profileRef);

  if(!snapshot.exists()){
    throw new Error("Your account profile was not found. Contact the administrator.");
  }

  currentProfile = snapshot.data();

  $("userName").textContent = currentProfile.fullName || "User";

  $("homeEmail").textContent = user.email || "";
  $("profileName").textContent = currentProfile.fullName || "";
  $("profilePhone").textContent = currentProfile.phone || "";
  $("profileEmail").textContent = user.email || "";

  const active = activeSubscription(currentProfile);

  const status = active ? "ACTIVE" : "INACTIVE";

  $("subscriptionInfo").textContent =
    "Subscription: " + status +
    (currentProfile.plan ? " | Plan: " + currentProfile.plan : "");

  $("homeSubscription").textContent =
    active ? currentProfile.plan + " - Active" : "Inactive";

  $("profilePlan").textContent =
    active ? currentProfile.plan : "Inactive";

  let expiry = currentProfile.expiresAt;

  if(expiry && typeof expiry.toDate === "function"){
    expiry = expiry.toDate();
  }else if(expiry){
    expiry = new Date(expiry);
  }

  $("profileExpiry").textContent =
    active && expiry ? expiry.toLocaleString() : "Not active";

  if(!active){
    $("vipPredictions").innerHTML =
      '<div class="card"><h3>VIP Access Locked 🔒</h3>' +
      '<p>You need an active VIP subscription to access VIP predictions.</p></div>';
  }

}


// LOAD PREDICTIONS

async function loadPredictions(type){

  const container = type === "vip"
    ? $("vipPredictions")
    : $("standardPredictions");

  if(type === "vip" && !isVip()){
    container.innerHTML =
      '<div class="card"><h3>VIP Access Locked 🔒</h3>' +
      '<p>Subscribe to the VIP plan to unlock VIP predictions.</p></div>';
    return;
  }

  container.innerHTML = "<p>Loading predictions...</p>";

  try{

    const predictionQuery = query(
      collection(db,"predictions"),
      where("published","==",true),
      where("type","==",type)
    );

    const snapshot = await getDocs(predictionQuery);

    if(snapshot.empty){
      container.innerHTML = "<div class='card'>No published predictions available yet.</div>";
      return;
    }

    const predictions = [];

    snapshot.forEach(documentSnapshot=>{
      predictions.push(documentSnapshot.data());
    });

    predictions.sort((a,b)=>{
      const dateA = a.matchDate?.toDate
        ? a.matchDate.toDate().getTime()
        : new Date(a.matchDate || 0).getTime();

      const dateB = b.matchDate?.toDate
        ? b.matchDate.toDate().getTime()
        : new Date(b.matchDate || 0).getTime();

      return dateA-dateB;
    });

    container.innerHTML = "";

    predictions.forEach(match=>{

      const date = match.matchDate?.toDate
        ? match.matchDate.toDate().toLocaleString()
        : match.matchDate
          ? new Date(match.matchDate).toLocaleString()
          : "Date not available";

      const card = document.createElement("div");

      card.className = "prediction" +
        (type === "vip" ? " vip" : "");

      const badge = document.createElement("span");
      badge.className = "badge" +
        (type === "vip" ? " vipbadge" : "");

      badge.textContent = type === "vip"
        ? "VIP PREDICTION ⭐"
        : "STANDARD PREDICTION";

      const title = document.createElement("h3");
      title.textContent =
        (match.homeTeam || "Home Team") +
        " vs " +
        (match.awayTeam || "Away Team");

      const details = document.createElement("p");
      details.textContent =
        "League: " + (match.league || "Not specified") +
        " | Match Date: " + date;

      const prediction = document.createElement("p");
      prediction.textContent =
        "Prediction: " + (match.prediction || "Not available");

      const odds = document.createElement("p");
      odds.textContent =
        "Odds: " + (match.odds || "Not specified");

      const confidence = document.createElement("p");
      confidence.textContent =
        "AI Confidence Estimate: " +
        (match.confidence || "Not specified");

      card.append(
        badge,title,details,prediction,odds,confidence
      );

      container.appendChild(card);

    });

  }catch(error){

    container.innerHTML =
      "<div class='card'>Unable to load predictions. Please try again later.<br>" +
      error.message + "</div>";

  }

}


// PAYMENT HISTORY

async function loadPaymentHistory(){

  if(!currentUser) return;

  const container = $("paymentHistory");

  container.innerHTML = "Loading...";

  try{

    const paymentQuery = query(
      collection(db,"payments"),
      where("uid","==",currentUser.uid)
    );

    const snapshot = await getDocs(paymentQuery);

    if(snapshot.empty){
      container.textContent = "No payment records yet.";
      return;
    }

    container.innerHTML = "";

    snapshot.forEach(paymentDocument=>{

      const payment = paymentDocument.data();

      const item = document.createElement("div");
      item.className = "prediction";

      const title = document.createElement("h3");
      title.textContent = payment.plan + " Plan";

      const amount = document.createElement("p");
      amount.textContent = "Amount: " + money(payment.amount);

      const status = document.createElement("p");
      status.textContent =
        "Payment Status: " + String(payment.status || "pending").toUpperCase();

      item.append(title,amount,status);
      container.appendChild(item);

    });

  }catch(error){

    container.textContent = "Unable to load payment history.";

  }

}


// AUTH STATE

onAuthStateChanged(auth,async user=>{

  currentUser = user;

  if(user){

    try{

      await loadProfile(user);

      $("authSection").classList.add("hidden");
      $("dashboard").classList.remove("hidden");
      $("logoutBtn").classList.remove("hidden");

      await loadPaymentHistory();

    }catch(error){

      alert(error.message);
      await signOut(auth);

    }

  }else{

    currentProfile = null;

    $("authSection").classList.remove("hidden");
    $("dashboard").classList.add("hidden");
    $("logoutBtn").classList.add("hidden");

  }

});

</script>

</body>
</html>

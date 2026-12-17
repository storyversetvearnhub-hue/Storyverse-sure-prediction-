<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#071b16">
<title>SureBet Arena</title>

<style>
:root {
    --bg: #071b16;
    --card: #102820;
    --card2: #16372b;
    --green: #20d47b;
    --green2: #0eaa60;
    --white: #ffffff;
    --muted: #a8c2b5;
    --border: rgba(255,255,255,.09);
    --red: #ff6565;
}

* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    font-family: Arial, sans-serif;
}

body {
    background:
        radial-gradient(circle at top right, #164b35 0, transparent 35%),
        linear-gradient(145deg, #061610, #0b251b 55%, #071b16);
    color: var(--white);
    min-height: 100vh;
    font-size: 15px;
}

button, input, select {
    font: inherit;
}

button {
    cursor: pointer;
    border: none;
}

header {
    background: rgba(5,20,15,.96);
    border-bottom: 1px solid var(--border);
    padding: 16px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    position: sticky;
    top: 0;
    z-index: 10;
}

.logo {
    color: var(--green);
    font-size: 19px;
    font-weight: 900;
}

.logo span {
    color: white;
}

.logout {
    background: #642626;
    color: white;
    padding: 10px 14px;
    border-radius: 9px;
}

.container {
    width: 100%;
    max-width: 650px;
    margin: auto;
    padding: 15px;
}

.card {
    background: linear-gradient(145deg, #123326, #0d241c);
    border: 1px solid var(--border);
    border-radius: 17px;
    padding: 18px;
    margin-bottom: 15px;
    box-shadow: 0 8px 25px rgba(0,0,0,.16);
}

.hero {
    background:
        linear-gradient(120deg, rgba(12,70,43,.95), rgba(9,31,23,.95));
    border: 1px solid rgba(32,212,123,.2);
    padding: 23px 18px;
    border-radius: 18px;
    margin-bottom: 16px;
}

.hero h1 {
    font-size: 23px;
    margin-bottom: 8px;
}

.hero p {
    color: #c1d9cb;
    line-height: 1.5;
}

h2 {
    font-size: 19px;
    margin-bottom: 13px;
}

h3 {
    font-size: 16px;
    margin-bottom: 9px;
}

p {
    line-height: 1.6;
}

.muted {
    color: var(--muted);
    font-size: 13px;
}

.green {
    color: var(--green);
    font-weight: bold;
}

.red {
    color: var(--red);
    font-weight: bold;
}

.status-box {
    display: flex;
    justify-content: space-between;
    gap: 10px;
    background: rgba(255,255,255,.045);
    padding: 13px;
    border-radius: 11px;
    margin-top: 13px;
}

.tabs {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 8px;
    margin-bottom: 16px;
}

.tabs button {
    background: #16372b;
    color: #d5e9dc;
    padding: 12px 5px;
    border-radius: 10px;
    font-size: 12px;
    font-weight: bold;
    border: 1px solid var(--border);
}

.tabs button.active {
    background: var(--green);
    color: #052115;
}

.page {
    display: none;
}

.page.active {
    display: block;
}

.hidden {
    display: none !important;
}

label {
    display: block;
    font-size: 13px;
    color: #d5e9dc;
    margin: 13px 0 6px;
    font-weight: bold;
}

input, select {
    width: 100%;
    padding: 14px;
    background: #081d15;
    color: white;
    border: 1px solid #315342;
    border-radius: 10px;
    outline: none;
    margin-bottom: 5px;
}

input:focus, select:focus {
    border-color: var(--green);
}

input::placeholder {
    color: #779285;
}

.primary {
    background: linear-gradient(135deg, #20d47b, #0eaa60);
    color: #042014;
    font-weight: 900;
    width: 100%;
    padding: 14px;
    border-radius: 10px;
    margin-top: 12px;
}

.secondary {
    background: #214a36;
    color: white;
    padding: 12px;
    border-radius: 9px;
    width: 100%;
    margin-top: 10px;
}

.plan {
    background: #0b2118;
    border: 1px solid #315342;
    padding: 16px;
    border-radius: 13px;
    margin-bottom: 12px;
}

.plan-price {
    color: var(--green);
    font-size: 21px;
    font-weight: 900;
    margin: 8px 0;
}

.bank {
    background: #071b13;
    padding: 15px;
    border-radius: 12px;
    border: 1px dashed #39875e;
    margin: 14px 0;
}

.bank p {
    margin: 6px 0;
}

.notice {
    background: rgba(255,180,60,.1);
    color: #ffd28b;
    padding: 12px;
    border-radius: 10px;
    font-size: 13px;
    margin: 12px 0;
    line-height: 1.5;
}

.prediction {
    background: #0a2118;
    border-left: 4px solid var(--green);
    padding: 15px;
    border-radius: 10px;
    margin: 12px 0;
}

.badge {
    display: inline-block;
    background: rgba(32,212,123,.13);
    color: var(--green);
    border: 1px solid rgba(32,212,123,.3);
    border-radius: 30px;
    padding: 5px 10px;
    font-size: 11px;
    font-weight: bold;
    margin: 7px 0;
}

hr {
    border: 0;
    border-top: 1px solid var(--border);
    margin: 16px 0;
}

.auth-title {
    text-align: center;
    padding: 22px 5px;
}

.auth-title .ball {
    font-size: 45px;
    margin-bottom: 10px;
}

.auth-title h1 {
    color: var(--green);
    font-size: 27px;
}

.auth-title p {
    color: var(--muted);
    margin-top: 7px;
}

.message {
    font-size: 13px;
    margin-top: 12px;
    line-height: 1.5;
}

footer {
    text-align: center;
    color: #779285;
    padding: 25px 15px;
    font-size: 12px;
    line-height: 1.7;
}

@media (min-width: 600px) {
    .container {
        padding: 22px;
    }

    .tabs {
        grid-template-columns: repeat(3, 1fr);
    }

    .hero h1 {
        font-size: 27px;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">⚽ SUREBET <span>ARENA</span></div>
    <button id="logoutBtn" class="logout hidden">Logout</button>
</header>

<div class="container">

<!-- AUTHENTICATION -->

<section id="authSection">

    <div class="auth-title">
        <div class="ball">⚽</div>
        <h1>SUREBET ARENA</h1>
        <p>Your football prediction destination</p>
    </div>

    <div class="card">
        <h2>Create Account</h2>

        <form id="registerForm">

            <label>Full Name</label>
            <input id="registerName" type="text" placeholder="Enter your full name" required>

            <label>Phone Number</label>
            <input id="registerPhone" type="tel" placeholder="Enter phone number" required>

            <label>Email Address</label>
            <input id="registerEmail" type="email" placeholder="Enter email address" required>

            <label>Password</label>
            <input id="registerPassword" type="password" minlength="6" placeholder="Minimum 6 characters" required>

            <button class="primary" type="submit" id="registerBtn">CREATE ACCOUNT</button>

        </form>
    </div>

    <div class="card">
        <h2>Welcome Back</h2>

        <form id="loginForm">

            <label>Email Address</label>
            <input id="loginEmail" type="email" required>

            <label>Password</label>
            <input id="loginPassword" type="password" required>

            <button class="primary" type="submit" id="loginBtn">LOGIN</button>

        </form>
    </div>

</section>


<!-- USER DASHBOARD -->

<section id="dashboardSection" class="hidden">

    <div class="hero">
        <h1>Welcome, <span id="welcomeName">User</span> 👋</h1>
        <p>Welcome to your SureBet Arena dashboard.</p>

        <div class="status-box">
            <span>Subscription</span>
            <strong id="subscriptionStatus" class="red">INACTIVE</strong>
        </div>

        <div class="status-box">
            <span>Plan</span>
            <strong id="currentPlan">None</strong>
        </div>

        <div class="status-box">
            <span>Expiry</span>
            <strong id="expiryDate">Not active</strong>
        </div>
    </div>

    <nav class="tabs">
        <button class="active" data-page="dashboardPage">🏠 Home</button>
        <button data-page="subscriptionPage">💳 Plans</button>
        <button data-page="paymentPage">💰 Payment</button>
        <button data-page="standardPage">⚽ Standard</button>
        <button data-page="vipPage">👑 VIP</button>
        <button data-page="accountPage">👤 Account</button>
    </nav>


    <!-- HOME -->

    <div id="dashboardPage" class="page active">

        <div class="card">
            <h2>Dashboard Overview</h2>
            <p>Welcome to SureBet Arena.</p>
            <p class="muted">Choose a subscription plan to access our football predictions.</p>
        </div>

        <div class="card">
            <h3>Our Services</h3>
            <p>⚽ Standard football predictions</p>
            <p>👑 VIP football predictions</p>
            <p>💳 Subscription plans</p>
            <p>📋 Payment history</p>
        </div>

    </div>


    <!-- SUBSCRIPTIONS -->

    <div id="subscriptionPage" class="page">

        <div class="card">
            <h2>Choose Your Subscription</h2>

            <div class="plan">
                <h3>Daily Plan</h3>
                <div class="plan-price">₦1,000</div>
                <p class="muted">Access for 1 day</p>
                <button class="primary choosePlan" data-plan="Daily">SELECT DAILY</button>
            </div>

            <div class="plan">
                <h3>Weekly Plan</h3>
                <div class="plan-price">₦3,000</div>
                <p class="muted">Access for 7 days</p>
                <button class="primary choosePlan" data-plan="Weekly">SELECT WEEKLY</button>
            </div>

            <div class="plan">
                <h3>Monthly Plan</h3>
                <div class="plan-price">₦10,000</div>
                <p class="muted">Access for 30 days</p>
                <button class="primary choosePlan" data-plan="Monthly">SELECT MONTHLY</button>
            </div>

            <div class="plan">
                <h3>👑 VIP Plan</h3>
                <div class="plan-price">₦20,000</div>
                <p class="muted">VIP access for 30 days</p>
                <button class="primary choosePlan" data-plan="VIP">SELECT VIP</button>
            </div>

        </div>

    </div>


    <!-- PAYMENT -->

    <div id="paymentPage" class="page">

        <div class="card">

            <h2>Make Payment</h2>

            <label>Selected Plan</label>

            <select id="paymentPlan">
                <option value="Daily">Daily</option>
                <option value="Weekly">Weekly</option>
                <option value="Monthly">Monthly</option>
                <option value="VIP">VIP</option>
            </select>

            <label>Payment Amount</label>

            <input id="paymentAmount" type="text" readonly value="₦1,000">

            <hr>

            <h3>Bank Transfer Details</h3>

            <div class="bank">
                <p>Bank Name: <strong>OPay</strong></p>
                <p>Account Number: <strong>6587578800</strong></p>
                <p>Account Name: <strong>Anslem Chukwuebuka Agbom</strong></p>

                <button type="button" class="secondary" id="copyAccountBtn">
                    COPY ACCOUNT NUMBER
                </button>
            </div>

            <div class="notice">
                Transfer the exact amount for your selected subscription.
                Enter your correct OPay transaction reference after making payment.
            </div>

            <form id="paymentForm">

                <label>OPay Transaction Reference</label>
                <input
                    type="text"
                    id="transactionReference"
                    placeholder="Enter transaction reference"
                    maxlength="100"
                    required
                >

                <label>Payment Date</label>
                <input type="date" id="paymentDate" required>

                <label>Payment Description (Optional)</label>
                <input
                    type="text"
                    id="paymentDescription"
                    maxlength="200"
                    placeholder="Enter payment details"
                >

                <button type="submit" class="primary" id="submitPaymentBtn">
                    SUBMIT PAYMENT
                </button>

            </form>

            <p id="paymentMessage" class="message"></p>

            <p class="muted">
                Your payment will remain pending until an administrator verifies it.
            </p>

        </div>

    </div>


    <!-- STANDARD PREDICTIONS -->

    <div id="standardPage" class="page">

        <div class="card">
            <h2>⚽ Standard Predictions</h2>
            <p class="muted">Available published predictions.</p>

            <div id="standardPredictions">
                Loading predictions...
            </div>
        </div>

    </div>


    <!-- VIP PREDICTIONS -->

    <div id="vipPage" class="page">

        <div class="card">
            <h2>👑 VIP Predictions</h2>

            <div id="vipPredictions">
                Loading predictions...
            </div>
        </div>

    </div>


    <!-- ACCOUNT -->

    <div id="accountPage" class="page">

        <div class="card">
            <h2>My Account</h2>

            <form id="accountForm">

                <label>Full Name</label>
                <input id="accountName" type="text" required>

                <label>Phone Number</label>
                <input id="accountPhone" type="tel" required>

                <label>Email Address</label>
                <input id="accountEmail" type="email" readonly>

                <button class="primary" type="submit">UPDATE ACCOUNT</button>

            </form>

            <p id="accountMessage" class="message"></p>
        </div>

        <div class="card">
            <h2>My Payment History</h2>
            <div id="paymentHistory">Loading...</div>
        </div>

    </div>

</section>

</div>

<footer>
    © 2026 SureBet Arena. All rights reserved.
    <br>
    Football predictions are estimates, not guaranteed results.
    <br>
    Bet responsibly.
</footer>


<script type="module">

import { initializeApp } from
"https://www.gstatic.com/firebasejs/12.6.0/firebase-app.js";

import {
    getAuth,
    createUserWithEmailAndPassword,
    signInWithEmailAndPassword,
    signOut,
    onAuthStateChanged
} from
"https://www.gstatic.com/firebasejs/12.6.0/firebase-auth.js";

import {
    getFirestore,
    doc,
    setDoc,
    getDoc,
    collection,
    getDocs,
    query,
    where,
    serverTimestamp
} from
"https://www.gstatic.com/firebasejs/12.6.0/firebase-firestore.js";


// FIREBASE CONFIGURATION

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


// VARIABLES

let currentUser = null;
let currentUserData = null;

const planPrices = {
    Daily: 1000,
    Weekly: 3000,
    Monthly: 10000,
    VIP: 20000
};


// ELEMENTS

const authSection = document.getElementById("authSection");
const dashboardSection = document.getElementById("dashboardSection");
const logoutBtn = document.getElementById("logoutBtn");


// PAGE NAVIGATION

document.querySelectorAll(".tabs button").forEach(button => {

    button.addEventListener("click", () => {

        document.querySelectorAll(".tabs button")
            .forEach(btn => btn.classList.remove("active"));

        document.querySelectorAll(".page")
            .forEach(page => page.classList.remove("active"));

        button.classList.add("active");

        document.getElementById(button.dataset.page)
            .classList.add("active");

        if (button.dataset.page === "standardPage") {
            loadPredictions("standard");
        }

        if (button.dataset.page === "vipPage") {
            loadPredictions("vip");
        }

        if (button.dataset.page === "accountPage") {
            loadPaymentHistory();
        }

    });

});


// OPEN PAGE

function showPage(pageId) {

    document.querySelectorAll(".tabs button")
        .forEach(btn => btn.classList.remove("active"));

    document.querySelectorAll(".page")
        .forEach(page => page.classList.remove("active"));

    document.getElementById(pageId).classList.add("active");

    const button = document.querySelector(
        `.tabs button[data-page="${pageId}"]`
    );

    if (button) button.classList.add("active");

}


// CHOOSE PLAN

document.querySelectorAll(".choosePlan").forEach(button => {

    button.addEventListener("click", () => {

        document.getElementById("paymentPlan").value =
            button.dataset.plan;

        updatePaymentAmount();

        showPage("paymentPage");

    });

});


// PAYMENT AMOUNT

function updatePaymentAmount() {

    const plan = document.getElementById("paymentPlan").value;

    document.getElementById("paymentAmount").value =
        "₦" + planPrices[plan].toLocaleString("en-NG");

}

document.getElementById("paymentPlan")
.addEventListener("change", updatePaymentAmount);


// COPY ACCOUNT NUMBER

document.getElementById("copyAccountBtn")
.addEventListener("click", async () => {

    try {

        await navigator.clipboard.writeText("6587578800");

        alert("Account number copied successfully.");

    } catch {

        alert("Copy this account number: 6587578800");

    }

});


// REGISTER

document.getElementById("registerForm")
.addEventListener("submit", async event => {

    event.preventDefault();

    const button = document.getElementById("registerBtn");

    const name = document.getElementById("registerName").value.trim();
    const phone = document.getElementById("registerPhone").value.trim();
    const email = document.getElementById("registerEmail").value.trim();
    const password = document.getElementById("registerPassword").value;

    button.disabled = true;
    button.textContent = "CREATING ACCOUNT...";

    try {

        const result = await createUserWithEmailAndPassword(
            auth,
            email,
            password
        );

        await setDoc(doc(db, "users", result.user.uid), {

            uid: result.user.uid,
            fullName: name,
            phone: phone,
            email: email,
            subscriptionStatus: "inactive",
            plan: "",
            createdAt: serverTimestamp()

        });

        alert("Account created successfully.");

    } catch (error) {

        alert("Registration failed: " + error.message);

    } finally {

        button.disabled = false;
        button.textContent = "CREATE ACCOUNT";

    }

});


// LOGIN

document.getElementById("loginForm")
.addEventListener("submit", async event => {

    event.preventDefault();

    const button = document.getElementById("loginBtn");

    button.disabled = true;
    button.textContent = "LOGGING IN...";

    try {

        await signInWithEmailAndPassword(
            auth,
            document.getElementById("loginEmail").value.trim(),
            document.getElementById("loginPassword").value
        );

    } catch (error) {

        alert("Login failed: " + error.message);

    } finally {

        button.disabled = false;
        button.textContent = "LOGIN";

    }

});


// LOGOUT

logoutBtn.addEventListener("click", async () => {

    await signOut(auth);

});


// AUTHENTICATION LISTENER

onAuthStateChanged(auth, async user => {

    currentUser = user;

    if (user) {

        authSection.classList.add("hidden");
        dashboardSection.classList.remove("hidden");
        logoutBtn.classList.remove("hidden");

        await loadProfile();
        await loadPaymentHistory();

    } else {

        currentUserData = null;

        authSection.classList.remove("hidden");
        dashboardSection.classList.add("hidden");
        logoutBtn.classList.add("hidden");

    }

});


// LOAD PROFILE

async function loadProfile() {

    if (!currentUser) return;

    try {

        const userRef = doc(db, "users", currentUser.uid);
        const snapshot = await getDoc(userRef);

        if (!snapshot.exists()) {

            alert("Your user profile was not found. Please contact support.");
            return;

        }

        currentUserData = snapshot.data();

        document.getElementById("welcomeName").textContent =
            currentUserData.fullName || "User";

        document.getElementById("accountName").value =
            currentUserData.fullName || "";

        document.getElementById("accountPhone").value =
            currentUserData.phone || "";

        document.getElementById("accountEmail").value =
            currentUser.email || "";

        updateSubscriptionDisplay();

    } catch (error) {

        alert("Profile error: " + error.message);

    }

}


// SUBSCRIPTION DISPLAY

function updateSubscriptionDisplay() {

    if (!currentUserData) return;

    let active = currentUserData.subscriptionStatus === "active";

    let expiry = null;

    if (currentUserData.expiresAt) {

        expiry = currentUserData.expiresAt.toDate
            ? currentUserData.expiresAt.toDate()
            : new Date(currentUserData.expiresAt);

        if (expiry <= new Date()) active = false;

    }

    const status = document.getElementById("subscriptionStatus");

    status.textContent = active ? "ACTIVE" : "INACTIVE";
    status.className = active ? "green" : "red";

    document.getElementById("currentPlan").textContent =
        currentUserData.plan || "None";

    document.getElementById("expiryDate").textContent =
        expiry ? expiry.toLocaleString() : "Not active";

}


// UPDATE ACCOUNT

document.getElementById("accountForm")
.addEventListener("submit", async event => {

    event.preventDefault();

    if (!currentUser) return;

    const name = document.getElementById("accountName").value.trim();
    const phone = document.getElementById("accountPhone").value.trim();

    try {

        await setDoc(
            doc(db, "users", currentUser.uid),
            {
                fullName: name,
                phone: phone
            },
            { merge: true }
        );

        currentUserData.fullName = name;
        currentUserData.phone = phone;

        document.getElementById("welcomeName").textContent = name;

        document.getElementById("accountMessage").textContent =
            "Account updated successfully.";

    } catch (error) {

        document.getElementById("accountMessage").textContent =
            "Update failed: " + error.message;

    }

});


// SUBMIT PAYMENT

document.getElementById("paymentForm")
.addEventListener("submit", async event => {

    event.preventDefault();

    if (!currentUser || !currentUserData) {

        alert("Please login first.");
        return;

    }

    const plan = document.getElementById("paymentPlan").value;
    const reference = document.getElementById("transactionReference").value.trim();
    const date = document.getElementById("paymentDate").value;
    const description = document.getElementById("paymentDescription").value.trim();

    const button = document.getElementById("submitPaymentBtn");
    const message = document.getElementById("paymentMessage");

    if (!reference || !date) {

        alert("Enter your transaction reference and payment date.");
        return;

    }

    if (!planPrices[plan]) {

        alert("Invalid subscription plan.");
        return;

    }

    button.disabled = true;
    button.textContent = "SUBMITTING...";

    try {

        const paymentRef = doc(collection(db, "payments"));

        await setDoc(paymentRef, {

            paymentId: paymentRef.id,
            uid: currentUser.uid,
            fullName: currentUserData.fullName || "",
            email: currentUser.email || "",
            plan: plan,
            amount: planPrices[plan],
            transactionReference: reference,
            paymentDate: date,
            description: description,
            status: "pending",
            createdAt: serverTimestamp()

        });

        message.textContent =
            "Payment submitted successfully. Awaiting admin verification.";

        message.className = "message green";

        document.getElementById("paymentForm").reset();

        updatePaymentAmount();

        await loadPaymentHistory();

    } catch (error) {

        message.textContent =
            "Payment submission failed: " + error.message;

        message.className = "message red";

    } finally {

        button.disabled = false;
        button.textContent = "SUBMIT PAYMENT";

    }

});


// LOAD PAYMENT HISTORY

async function loadPaymentHistory() {

    if (!currentUser) return;

    const container = document.getElementById("paymentHistory");

    container.textContent = "Loading payment history...";

    try {

        const paymentQuery = query(
            collection(db, "payments"),
            where("uid", "==", currentUser.uid)
        );

        const snapshot = await getDocs(paymentQuery);

        if (snapshot.empty) {

            container.textContent = "No payment records found.";
            return;

        }

        const payments = [];

        snapshot.forEach(item => payments.push(item.data()));

        payments.sort((a, b) => {

            const timeA = a.createdAt?.toMillis?.() || 0;
            const timeB = b.createdAt?.toMillis?.() || 0;

            return timeB - timeA;

        });

        container.innerHTML = "";

        payments.forEach(payment => {

            const item = document.createElement("div");
            item.className = "prediction";

            const title = document.createElement("h3");
            title.textContent = payment.plan + " Plan";

            const amount = document.createElement("p");
            amount.textContent =
                "Amount: ₦" + Number(payment.amount).toLocaleString("en-NG");

            const status = document.createElement("p");
            status.textContent =
                "Status: " + String(payment.status || "pending").toUpperCase();

            const reference = document.createElement("p");
            reference.textContent =
                "Reference: " + payment.transactionReference;

            item.append(title, amount, status, reference);

            container.appendChild(item);

        });

    } catch (error) {

        container.textContent =
            "Payment history error: " + error.message;

    }

}


// CHECK VIP ACCESS

function isVipActive() {

    if (!currentUserData) return false;

    if (
        currentUserData.subscriptionStatus !== "active" ||
        currentUserData.plan !== "VIP" ||
        !currentUserData.expiresAt
    ) {

        return false;

    }

    const expiry = currentUserData.expiresAt.toDate
        ? currentUserData.expiresAt.toDate()
        : new Date(currentUserData.expiresAt);

    return expiry > new Date();

}


// LOAD PREDICTIONS

async function loadPredictions(type) {

    const container = document.getElementById(
        type === "standard"
            ? "standardPredictions"
            : "vipPredictions"
    );

    if (!currentUser) return;

    if (type === "vip" && !isVipActive()) {

        container.innerHTML = `
            <div class="notice">
                VIP access requires an active VIP subscription.
                Subscribe to the VIP plan to unlock these predictions.
            </div>
        `;

        return;

    }

    container.textContent = "Loading predictions...";

    try {

        const predictionQuery = query(
            collection(db, "predictions"),
            where("published", "==", true),
            where("type", "==", type)
        );

        const snapshot = await getDocs(predictionQuery);

        if (snapshot.empty) {

            container.textContent =
                "No published predictions available yet.";

            return;

        }

        container.innerHTML = "";

        snapshot.forEach(item => {

            const data = item.data();

            const card = document.createElement("div");
            card.className = "prediction";

            const title = document.createElement("h3");
            title.textContent = data.title || "Football Prediction";

            const badge = document.createElement("span");
            badge.className = "badge";
            badge.textContent = type.toUpperCase();

            const match = document.createElement("p");
            match.textContent = "Match: " + (data.match || "Not specified");

            const prediction = document.createElement("p");
            prediction.textContent =
                "Prediction: " + (data.prediction || "Not specified");

            const odds = document.createElement("p");
            odds.textContent = "Odds: " + (data.odds || "Not specified");

            const date = document.createElement("p");
            date.className = "muted";
            date.textContent = data.date || "";

            card.append(title, badge, match, prediction, odds, date);

            container.appendChild(card);

        });

    } catch (error) {

        container.textContent =
            "Prediction loading failed: " + error.message;

    }

}


updatePaymentAmount();

</script>

</body>
</html>

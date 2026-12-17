<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101827">
<title>SureBet Arena</title>

<style>
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    font-family: Arial, sans-serif;
}

body {
    background: #f2f5fa;
    color: #182235;
}

header {
    background: #101827;
    color: white;
    padding: 18px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 12px;
}

header h2 {
    color: #22c55e;
}

button {
    border: none;
    padding: 12px 16px;
    border-radius: 7px;
    cursor: pointer;
    font-weight: bold;
}

button:disabled {
    opacity: .6;
    cursor: not-allowed;
}

.primary {
    background: #16a34a;
    color: white;
}

.secondary {
    background: #1e293b;
    color: white;
}

.danger {
    background: #dc2626;
    color: white;
}

.container {
    max-width: 1100px;
    margin: auto;
    padding: 20px;
}

.card {
    background: white;
    padding: 20px;
    border-radius: 12px;
    margin-bottom: 18px;
    box-shadow: 0 3px 12px rgba(0,0,0,.06);
}

input, select {
    width: 100%;
    padding: 13px;
    border: 1px solid #d1d5db;
    border-radius: 7px;
    margin: 8px 0 15px;
    font-size: 15px;
}

label {
    font-weight: bold;
}

.tabs {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-bottom: 20px;
}

.tabs button {
    background: #e2e8f0;
    color: #172033;
}

.tabs button.active {
    background: #16a34a;
    color: white;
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

.green {
    color: #16a34a;
    font-weight: bold;
}

.red {
    color: #dc2626;
    font-weight: bold;
}

.muted {
    color: #64748b;
    font-size: 14px;
}

.plan {
    border: 1px solid #dbe2ea;
    padding: 15px;
    border-radius: 9px;
    margin: 10px 0;
}

.plan h3 {
    margin-bottom: 8px;
}

.prediction {
    border-left: 4px solid #16a34a;
    background: #f8fafc;
    padding: 15px;
    border-radius: 7px;
    margin: 12px 0;
}

.badge {
    display: inline-block;
    padding: 5px 9px;
    background: #dcfce7;
    color: #166534;
    border-radius: 20px;
    font-size: 12px;
    font-weight: bold;
}

hr {
    border: 0;
    border-top: 1px solid #e5e7eb;
    margin: 15px 0;
}

img.preview {
    max-width: 100%;
    max-height: 250px;
    display: block;
    margin: 10px 0;
    border-radius: 8px;
}

footer {
    text-align: center;
    padding: 25px;
    color: #64748b;
    font-size: 13px;
}

.notice {
    background: #fff7ed;
    color: #9a3412;
    padding: 12px;
    border-radius: 8px;
    margin: 12px 0;
}

@media(max-width:600px) {
    header {
        align-items: flex-start;
    }

    .container {
        padding: 12px;
    }

    .card {
        padding: 15px;
    }
}
</style>
</head>

<body>

<header>
    <h2>⚽ SUREBET ARENA</h2>
    <button id="logoutBtn" class="danger hidden">Logout</button>
</header>

<div class="container">

<!-- AUTHENTICATION -->

<section id="authSection">

    <div class="card">
        <h2>Welcome to SureBet Arena</h2>
        <p class="muted">Register or login to access your football predictions.</p>
    </div>

    <div class="card">
        <h3>Create Account</h3>

        <form id="registerForm">
            <label>Full Name</label>
            <input id="registerName" type="text" required placeholder="Enter your full name">

            <label>Phone Number</label>
            <input id="registerPhone" type="tel" required placeholder="Enter phone number">

            <label>Email Address</label>
            <input id="registerEmail" type="email" required placeholder="Enter email">

            <label>Password</label>
            <input id="registerPassword" type="password" minlength="6" required placeholder="Minimum 6 characters">

            <button class="primary" type="submit" id="registerBtn">Create Account</button>
        </form>
    </div>

    <div class="card">
        <h3>Login</h3>

        <form id="loginForm">
            <label>Email Address</label>
            <input id="loginEmail" type="email" required>

            <label>Password</label>
            <input id="loginPassword" type="password" required>

            <button class="secondary" type="submit" id="loginBtn">Login</button>
        </form>
    </div>

</section>


<!-- USER DASHBOARD -->

<section id="dashboardSection" class="hidden">

    <div class="card">
        <h2>Welcome, <span id="welcomeName">User</span> 👋</h2>
        <p>Welcome to your SureBet Arena dashboard.</p>
        <hr>
        <p>Subscription:
            <span id="subscriptionStatus" class="red">INACTIVE</span>
        </p>
        <p>Plan: <strong id="currentPlan">None</strong></p>
        <p>Expiry: <strong id="expiryDate">Not active</strong></p>
    </div>

    <nav class="tabs">
        <button class="active" data-page="dashboardPage">Dashboard</button>
        <button data-page="subscriptionPage">Subscription</button>
        <button data-page="paymentPage">Make Payment</button>
        <button data-page="standardPage">Standard Predictions</button>
        <button data-page="vipPage">VIP Predictions</button>
        <button data-page="accountPage">My Account</button>
    </nav>


    <!-- DASHBOARD PAGE -->

    <div id="dashboardPage" class="page active">

        <div class="card">
            <h2>Dashboard</h2>
            <p>Welcome to your SureBet Arena account.</p>
            <p class="muted">Subscribe to access available predictions.</p>
        </div>

        <div class="card">
            <h3>Available Services</h3>
            <p>✓ Daily subscription</p>
            <p>✓ Weekly subscription</p>
            <p>✓ Monthly subscription</p>
            <p>✓ VIP subscription</p>
            <p>✓ Standard football predictions</p>
            <p>✓ VIP football predictions</p>
        </div>

    </div>


    <!-- SUBSCRIPTION PAGE -->

    <div id="subscriptionPage" class="page">

        <div class="card">
            <h2>Subscription Plans</h2>

            <div class="plan">
                <h3>Daily Plan</h3>
                <p>₦1,000 / 1 day</p>
                <button class="primary choosePlan" data-plan="Daily">Choose Daily</button>
            </div>

            <div class="plan">
                <h3>Weekly Plan</h3>
                <p>₦3,000 / 7 days</p>
                <button class="primary choosePlan" data-plan="Weekly">Choose Weekly</button>
            </div>

            <div class="plan">
                <h3>Monthly Plan</h3>
                <p>₦10,000 / 30 days</p>
                <button class="primary choosePlan" data-plan="Monthly">Choose Monthly</button>
            </div>

            <div class="plan">
                <h3>VIP Plan</h3>
                <p>₦20,000 / 30 days</p>
                <button class="primary choosePlan" data-plan="VIP">Choose VIP</button>
            </div>
        </div>

    </div>


    <!-- PAYMENT PAGE -->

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
            <p>Bank Name: <strong>OPay</strong></p>
            <p>Account Number: <strong id="bankAccount">6587578800</strong></p>
            <p>Account Name: <strong>Anslem Chukwuebuka Agbom</strong></p>

            <button type="button" class="secondary" id="copyAccountBtn">Copy Account Number</button>

            <div class="notice">
                Transfer the exact amount for your selected subscription.
                Upload your payment proof image after making payment.
            </div>

            <form id="paymentForm">

                <label>Upload Payment Proof Image</label>
                <input
                    type="file"
                    id="paymentProof"
                    accept="image/jpeg,image/png,image/webp"
                    required
                >

                <img id="proofPreview" class="preview hidden" alt="Payment proof preview">

                <p class="muted">
                    Accepted formats: JPG, PNG and WEBP. Maximum size: 5MB.
                </p>

                <button class="primary" type="submit" id="submitPaymentBtn">
                    Submit Payment for Verification
                </button>

            </form>

            <p id="paymentMessage" class="muted"></p>

            <p class="muted">
                Your payment will remain pending until an administrator verifies it.
            </p>
        </div>

    </div>


    <!-- STANDARD PREDICTIONS -->

    <div id="standardPage" class="page">

        <div class="card">
            <h2>Standard Predictions</h2>
            <p class="muted">Published standard predictions.</p>
            <div id="standardPredictions">
                Loading predictions...
            </div>
        </div>

    </div>


    <!-- VIP PREDICTIONS -->

    <div id="vipPage" class="page">

        <div class="card">
            <h2>VIP Predictions</h2>

            <div id="vipPredictions">
                Loading predictions...
            </div>
        </div>

    </div>


    <!-- ACCOUNT PAGE -->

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

                <button type="submit" class="primary">Update Account</button>

            </form>

            <p id="accountMessage" class="muted"></p>
        </div>

        <div class="card">
            <h3>My Payment History</h3>
            <div id="paymentHistory">Loading payment history...</div>
        </div>

    </div>

</section>

</div>

<footer>
    © 2026 SureBet Arena. All rights reserved.
    <br><br>
    Football predictions are estimates, not guaranteed results.
    Bet responsibly.
</footer>


<!-- FIREBASE AND CLOUDINARY -->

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
    addDoc,
    getDocs,
    query,
    where,
    orderBy,
    serverTimestamp,
    Timestamp
} from
"https://www.gstatic.com/firebasejs/12.6.0/firebase-firestore.js";


// ========================================
// FIREBASE CONFIGURATION
// ========================================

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


// ========================================
// CLOUDINARY CONFIGURATION
// ========================================

// REPLACE THESE TWO VALUES WITH YOUR OWN.

const CLOUDINARY_CLOUD_NAME = "YOUR_CLOUD_NAME";
const CLOUDINARY_UPLOAD_PRESET = "YOUR_UNSIGNED_UPLOAD_PRESET";


// ========================================
// APPLICATION VARIABLES
// ========================================

let currentUser = null;
let currentUserData = null;

const planPrices = {
    Daily: 1000,
    Weekly: 3000,
    Monthly: 10000,
    VIP: 20000
};


// ========================================
// ELEMENTS
// ========================================

const authSection = document.getElementById("authSection");
const dashboardSection = document.getElementById("dashboardSection");
const logoutBtn = document.getElementById("logoutBtn");


// ========================================
// PAGE NAVIGATION
// ========================================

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


// ========================================
// SELECT SUBSCRIPTION PLAN
// ========================================

document.querySelectorAll(".choosePlan").forEach(button => {

    button.addEventListener("click", () => {

        const selectedPlan = button.dataset.plan;

        document.getElementById("paymentPlan").value = selectedPlan;

        updatePaymentAmount();

        showPage("paymentPage");

    });

});

function showPage(pageId) {

    document.querySelectorAll(".tabs button")
        .forEach(btn => btn.classList.remove("active"));

    document.querySelectorAll(".page")
        .forEach(page => page.classList.remove("active"));

    document.getElementById(pageId).classList.add("active");

    const matchingButton = document.querySelector(
        `.tabs button[data-page="${pageId}"]`
    );

    if (matchingButton) {
        matchingButton.classList.add("active");
    }

}


// ========================================
// UPDATE PAYMENT AMOUNT
// ========================================

function updatePaymentAmount() {

    const plan = document.getElementById("paymentPlan").value;

    const amount = planPrices[plan];

    document.getElementById("paymentAmount").value =
        "₦" + amount.toLocaleString("en-NG");

}

document.getElementById("paymentPlan")
    .addEventListener("change", updatePaymentAmount);


// ========================================
// COPY BANK ACCOUNT
// ========================================

document.getElementById("copyAccountBtn")
    .addEventListener("click", async () => {

        try {

            await navigator.clipboard.writeText("6587578800");

            alert("OPay account number copied.");

        } catch (error) {

            alert("Please copy the account number manually: 6587578800");

        }

    });


// ========================================
// REGISTER
// ========================================

document.getElementById("registerForm")
    .addEventListener("submit", async event => {

        event.preventDefault();

        const name = document.getElementById("registerName").value.trim();
        const phone = document.getElementById("registerPhone").value.trim();
        const email = document.getElementById("registerEmail").value.trim();
        const password = document.getElementById("registerPassword").value;

        const button = document.getElementById("registerBtn");

        button.disabled = true;
        button.textContent = "Creating account...";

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
            button.textContent = "Create Account";

        }

    });


// ========================================
// LOGIN
// ========================================

document.getElementById("loginForm")
    .addEventListener("submit", async event => {

        event.preventDefault();

        const email = document.getElementById("loginEmail").value.trim();
        const password = document.getElementById("loginPassword").value;

        const button = document.getElementById("loginBtn");

        button.disabled = true;
        button.textContent = "Logging in...";

        try {

            await signInWithEmailAndPassword(auth, email, password);

        } catch (error) {

            alert("Login failed: " + error.message);

        } finally {

            button.disabled = false;
            button.textContent = "Login";

        }

    });


// ========================================
// LOGOUT
// ========================================

logoutBtn.addEventListener("click", async () => {

    try {

        await signOut(auth);

    } catch (error) {

        alert(error.message);

    }

});


// ========================================
// AUTHENTICATION LISTENER
// ========================================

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


// ========================================
// LOAD USER PROFILE
// ========================================

async function loadProfile() {

    if (!currentUser) return;

    try {

        const userRef = doc(db, "users", currentUser.uid);
        const snapshot = await getDoc(userRef);

        if (!snapshot.exists()) {

            currentUserData = {

                uid: currentUser.uid,
                fullName: currentUser.displayName || "User",
                phone: "",
                email: currentUser.email,
                subscriptionStatus: "inactive",
                plan: ""

            };

            await setDoc(userRef, {
                ...currentUserData,
                createdAt: serverTimestamp()
            });

        } else {

            currentUserData = snapshot.data();

        }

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

        console.error("Profile error:", error);

        alert("Could not load your profile: " + error.message);

    }

}


// ========================================
// SUBSCRIPTION DISPLAY
// ========================================

function updateSubscriptionDisplay() {

    if (!currentUserData) return;

    const statusElement = document.getElementById("subscriptionStatus");

    let active = currentUserData.subscriptionStatus === "active";

    if (active && currentUserData.expiresAt) {

        const expiry = currentUserData.expiresAt.toDate
            ? currentUserData.expiresAt.toDate()
            : new Date(currentUserData.expiresAt);

        if (expiry <= new Date()) {
            active = false;
        }

        document.getElementById("expiryDate").textContent =
            expiry.toLocaleString();

    } else {

        document.getElementById("expiryDate").textContent = "Not active";

    }

    if (active) {

        statusElement.textContent = "ACTIVE";
        statusElement.className = "green";

    } else {

        statusElement.textContent = "INACTIVE";
        statusElement.className = "red";

    }

    document.getElementById("currentPlan").textContent =
        currentUserData.plan || "None";

}


// ========================================
// UPDATE ACCOUNT
// ========================================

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


// ========================================
// PAYMENT IMAGE PREVIEW
// ========================================

const paymentProofInput = document.getElementById("paymentProof");
const proofPreview = document.getElementById("proofPreview");

paymentProofInput.addEventListener("change", () => {

    const file = paymentProofInput.files[0];

    proofPreview.classList.add("hidden");
    proofPreview.removeAttribute("src");

    if (!file) return;

    const allowedTypes = [
        "image/jpeg",
        "image/png",
        "image/webp"
    ];

    if (!allowedTypes.includes(file.type)) {

        alert("Only JPG, PNG and WEBP images are accepted.");

        paymentProofInput.value = "";
        return;

    }

    if (file.size > 5 * 1024 * 1024) {

        alert("Image must not be larger than 5MB.");

        paymentProofInput.value = "";
        return;

    }

    proofPreview.src = URL.createObjectURL(file);
    proofPreview.classList.remove("hidden");

});


// ========================================
// CLOUDINARY IMAGE UPLOAD
// NO FIREBASE STORAGE USED
// ========================================

async function uploadPaymentProof(file, userId, paymentId) {

    if (
        CLOUDINARY_CLOUD_NAME === "YOUR_CLOUD_NAME" ||
        CLOUDINARY_UPLOAD_PRESET === "YOUR_UNSIGNED_UPLOAD_PRESET"
    ) {

        throw new Error(
            "Please enter your Cloudinary Cloud Name and Upload Preset in the HTML."
        );

    }

    if (!file) {
        throw new Error("Please select your payment proof image.");
    }

    const allowedTypes = [
        "image/jpeg",
        "image/png",
        "image/webp"
    ];

    if (!allowedTypes.includes(file.type)) {
        throw new Error("Only JPG, PNG and WEBP images are accepted.");
    }

    if (file.size > 5 * 1024 * 1024) {
        throw new Error("Image must not be larger than 5MB.");
    }

    const formData = new FormData();

    formData.append("file", file);
    formData.append("upload_preset", CLOUDINARY_UPLOAD_PRESET);
    formData.append("folder", "surebet-arena/payment-proofs");
    formData.append("public_id", userId + "_" + paymentId);

    const response = await fetch(
        `https://api.cloudinary.com/v1_1/${CLOUDINARY_CLOUD_NAME}/image/upload`,
        {
            method: "POST",
            body: formData
        }
    );

    const result = await response.json();

    if (!response.ok) {

        throw new Error(
            result.error?.message || "Cloudinary image upload failed."
        );

    }

    return result.secure_url;

}


// ========================================
// SUBMIT PAYMENT
// ========================================

document.getElementById("paymentForm")
    .addEventListener("submit", async event => {

        event.preventDefault();

        if (!currentUser || !currentUserData) {

            alert("Please login first.");
            return;

        }

        const file = paymentProofInput.files[0];

        const plan = document.getElementById("paymentPlan").value;
        const amount = planPrices[plan];

        const button = document.getElementById("submitPaymentBtn");
        const message = document.getElementById("paymentMessage");

        if (!file) {

            alert("Please select your payment proof image.");
            return;

        }

        button.disabled = true;
        button.textContent = "Uploading payment proof...";
        message.textContent = "Please wait. Your image is uploading.";

        try {

            // Create a payment ID first.
            const paymentRef = doc(collection(db, "payments"));

            // Upload image to Cloudinary.
            const imageUrl = await uploadPaymentProof(
                file,
                currentUser.uid,
                paymentRef.id
            );

            // Save payment information and Cloudinary URL in Firestore.
            await setDoc(paymentRef, {

                paymentId: paymentRef.id,
                uid: currentUser.uid,
                fullName: currentUserData.fullName || "",
                email: currentUser.email || "",
                plan: plan,
                amount: amount,
                proofUrl: imageUrl,
                status: "pending",
                createdAt: serverTimestamp()

            });

            message.textContent =
                "Payment submitted successfully. Awaiting administrator verification.";

            message.className = "green";

            paymentProofInput.value = "";

            proofPreview.classList.add("hidden");
            proofPreview.removeAttribute("src");

            alert("Payment proof submitted successfully.");

            await loadPaymentHistory();

        } catch (error) {

            console.error("Payment error:", error);

            message.textContent =
                "Payment submission failed: " + error.message;

            message.className = "red";

        } finally {

            button.disabled = false;
            button.textContent = "Submit Payment for Verification";

        }

    });


// ========================================
// LOAD PAYMENT HISTORY
// ========================================

async function loadPaymentHistory() {

    if (!currentUser) return;

    const container = document.getElementById("paymentHistory");

    container.innerHTML = "Loading payment history...";

    try {

        const paymentQuery = query(
            collection(db, "payments"),
            where("uid", "==", currentUser.uid)
        );

        const snapshot = await getDocs(paymentQuery);

        if (snapshot.empty) {

            container.innerHTML = "<p>No payment records found.</p>";
            return;

        }

        const payments = [];

        snapshot.forEach(paymentDoc => {

            payments.push(paymentDoc.data());

        });

        payments.sort((a, b) => {

            const dateA = a.createdAt?.toMillis?.() || 0;
            const dateB = b.createdAt?.toMillis?.() || 0;

            return dateB - dateA;

        });

        container.innerHTML = "";

        payments.forEach(payment => {

            const item = document.createElement("div");

            item.className = "prediction";

            const date = payment.createdAt?.toDate
                ? payment.createdAt.toDate().toLocaleString()
                : "Date pending";

            item.innerHTML = `
                <h3>${escapeHTML(payment.plan || "Subscription")}</h3>
                <p>Amount: ₦${Number(payment.amount || 0).toLocaleString("en-NG")}</p>
                <p>Status: <strong>${escapeHTML(payment.status || "pending").toUpperCase()}</strong></p>
                <p class="muted">${escapeHTML(date)}</p>
            `;

            if (payment.proofUrl) {

                const link = document.createElement("a");

                link.href = payment.proofUrl;
                link.target = "_blank";
                link.rel = "noopener noreferrer";
                link.textContent = "View payment proof";

                item.appendChild(link);

            }

            container.appendChild(item);

        });

    } catch (error) {

        console.error(error);

        container.textContent =
            "Could not load payment history: " + error.message;

    }

}


// ========================================
// LOAD PREDICTIONS
// ========================================

async function loadPredictions(type) {

    const container = document.getElementById(
        type === "standard" ? "standardPredictions" : "vipPredictions"
    );

    if (!currentUser) return;

    container.innerHTML = "Loading predictions...";

    if (type === "vip" && !isVipActive()) {

        container.innerHTML = `
            <div class="notice">
                VIP access is available to users with an active VIP subscription.
                Please subscribe to the VIP plan to access VIP predictions.
            </div>
        `;

        return;

    }

    try {

        const predictionQuery = query(
            collection(db, "predictions"),
            where("published", "==", true),
            where("type", "==", type)
        );

        const snapshot = await getDocs(predictionQuery);

        if (snapshot.empty) {

            container.innerHTML =
                "<p>No published predictions available yet.</p>";

            return;

        }

        container.innerHTML = "";

        snapshot.forEach(predictionDoc => {

            const prediction = predictionDoc.data();

            const card = document.createElement("div");

            card.className = "prediction";

            const title = document.createElement("h3");
            title.textContent = prediction.title || "Football Prediction";

            const match = document.createElement("p");
            match.textContent = "Match: " + (prediction.match || "Not specified");

            const selection = document.createElement("p");
            selection.textContent = "Prediction: " + (prediction.prediction || "Not specified");

            const odds = document.createElement("p");
            odds.textContent = "Odds: " + (prediction.odds || "Not specified");

            const date = document.createElement("p");
            date.className = "muted";
            date.textContent = prediction.date || "";

            const badge = document.createElement("span");
            badge.className = "badge";
            badge.textContent = type.toUpperCase();

            card.append(title, badge, match, selection, odds, date);

            container.appendChild(card);

        });

    } catch (error) {

        console.error(error);

        container.textContent =
            "Could not load predictions: " + error.message;

    }

}


// ========================================
// CHECK VIP SUBSCRIPTION
// ========================================

function isVipActive() {

    if (!currentUserData) return false;

    if (currentUserData.subscriptionStatus !== "active") {
        return false;
    }

    if (currentUserData.plan !== "VIP") {
        return false;
    }

    if (!currentUserData.expiresAt) {
        return false;
    }

    const expiry = currentUserData.expiresAt.toDate
        ? currentUserData.expiresAt.toDate()
        : new Date(currentUserData.expiresAt);

    return expiry > new Date();

}


// ========================================
// SAFE TEXT DISPLAY
// ========================================

function escapeHTML(value) {

    return String(value).replace(/[&<>"']/g, character => {

        const entities = {
            "&": "&amp;",
            "<": "&lt;",
            ">": "&gt;",
            '"': "&quot;",
            "'": "&#039;"
        };

        return entities[character];

    });

}

updatePaymentAmount();

</script>

</body>
</html>

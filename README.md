!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Chatly.exe ♡</title>

<script src="https://www.gstatic.com/firebasejs/10.12.5/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.5/firebase-auth-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.5/firebase-firestore-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.5/firebase-database-compat.js"></script>

<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800;900&family=VT323&display=swap" rel="stylesheet">

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: 'Nunito', sans-serif;
    background: #fff7fb;
    background-image: radial-gradient(#f2cde0 1px, transparent 1px);
    background-size: 20px 20px;
    color: #82677c;
}

button, input {
    font-family: inherit;
}

button {
    cursor: pointer;
}

.hidden {
    display: none !important;
}

/* DECORATIONS */

.decoration {
    position: fixed;
    color: #e5a9c9;
    font-size: 24px;
    pointer-events: none;
}

.star1 {
    top: 8%;
    left: 7%;
}

.star2 {
    bottom: 9%;
    right: 7%;
}

/* LOGIN */

.auth-page {
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
}

.auth-card {
    width: 100%;
    max-width: 370px;
    padding: 30px;
    background: white;
    border: 2px solid #f4d9e8;
    border-radius: 24px;
    text-align: center;
    box-shadow: 6px 7px 0 #efd5e4;
}

.logo {
    font-size: 43px;
    font-weight: 900;
    letter-spacing: -3px;
    color: #dc91ba;
}

.logo span {
    color: #a7c4e9;
}

.pixel {
    font-family: 'VT323', monospace;
    font-size: 20px;
    color: #b99ac0;
}

.subtitle {
    font-size: 12px;
    color: #b49eaf;
    margin: 10px 0 25px;
}

.auth-card input {
    width: 100%;
    padding: 13px;
    margin-bottom: 11px;
    border: 1px solid #f0dce8;
    border-radius: 12px;
    outline: none;
    background: #fffbfd;
    color: #82677c;
}

.auth-card input:focus {
    border-color: #dfa6c6;
}

.primary {
    width: 100%;
    padding: 13px;
    border: 1px solid #e5a9c9;
    border-radius: 12px;
    background: linear-gradient(#f9d9e9, #efb8d3);
    color: #986783;
    font-weight: 900;
    box-shadow: 0 3px 0 #df9cbe;
}

.primary:active {
    transform: translateY(2px);
    box-shadow: none;
}

.switch {
    font-size: 12px;
    margin-top: 20px;
    color: #b49eaf;
}

.switch a {
    color: #d487b1;
    font-weight: 900;
    cursor: pointer;
}

#notice {
    font-size: 12px;
    color: #c47da5;
    margin-top: 12px;
    overflow-wrap: anywhere;
}

/* MAIN APP */

.app {
    width: 95%;
    max-width: 1050px;
    height: 88vh;
    min-height: 480px;
    margin: 5vh auto;
    display: flex;
    background: white;
    border: 2px solid #f2dce8;
    border-radius: 20px;
    overflow: hidden;
    box-shadow: 7px 8px 0 #efd5e4;
}

/* SIDEBAR */

.sidebar {
    width: 300px;
    min-width: 0;
    background: #fffafd;
    border-right: 2px solid #f6e6ef;
    display: flex;
    flex-direction: column;
}

.side-header {
    padding: 19px;
    border-bottom: 1px dashed #efdce8;
}

.side-header .logo {
    font-size: 34px;
}

.profile {
    font-size: 11px;
    color: #b49eaf;
    margin-top: 5px;
    overflow-wrap: anywhere;
}

.logout {
    border: none;
    background: none;
    color: #d487b1;
    font-size: 11px;
    padding: 0;
    margin-top: 10px;
}

.search {
    padding: 12px;
    border-bottom: 1px dashed #efdce8;
}

.search input {
    width: 100%;
    padding: 11px;
    border: 1px solid #f0dce8;
    border-radius: 11px;
    outline: none;
    font-size: 12px;
}

.search button {
    width: 100%;
    margin-top: 8px;
    padding: 9px;
    background: #e8ddf5;
    color: #8874a5;
    border: none;
    border-radius: 10px;
    font-size: 11px;
    font-weight: 900;
}

.section-title {
    padding: 13px;
    font-family: 'VT323', monospace;
    font-size: 21px;
    color: #c58cab;
}

.user-list {
    flex: 1;
    overflow-y: auto;
}

.user-item {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 11px;
    margin: 3px 7px;
    border-radius: 12px;
    cursor: pointer;
}

.user-item:hover,
.user-item.active {
    background: #fceaf3;
}

.avatar {
    width: 40px;
    height: 40px;
    min-width: 40px;
    border-radius: 13px;
    background: linear-gradient(140deg, #f7d6e8, #d8e5f8);
    color: #a678a0;
    display: grid;
    place-items: center;
    font-weight: 900;
}

.user-info {
    min-width: 0;
    flex: 1;
}

.user-info strong {
    display: block;
    font-size: 12px;
    overflow-wrap: anywhere;
}

.user-info small {
    font-size: 10px;
    color: #b49eaf;
}

/* CHAT */

.chat-panel {
    flex: 1;
    min-width: 0;
    display: flex;
    flex-direction: column;
}

.chat-header {
    min-height: 75px;
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 14px;
    border-bottom: 1px dashed #efdce8;
}

.chat-header strong {
    font-size: 14px;
}

.chat-header small {
    display: block;
    font-size: 11px;
    color: #b49eaf;
    margin-top: 4px;
}

.messages {
    flex: 1;
    overflow-y: auto;
    padding: 17px;
    display: flex;
    flex-direction: column;
    gap: 12px;
    background: #fff;
}

.empty {
    margin: auto;
    text-align: center;
    color: #c5aabc;
    font-size: 13px;
    line-height: 1.8;
}

.bubble {
    max-width: 78%;
    padding: 11px 14px;
    border-radius: 16px;
    font-size: 13px;
    overflow-wrap: anywhere;
}

.my-message {
    align-self: flex-end;
    background: #f7d7e8;
    color: #916b82;
    border-bottom-right-radius: 4px;
}

.their-message {
    align-self: flex-start;
    background: #e4edfa;
    color: #7184a5;
    border-bottom-left-radius: 4px;
}

.message-time {
    display: block;
    font-size: 9px;
    opacity: .7;
    margin-top: 5px;
}

.message-input {
    display: flex;
    gap: 8px;
    padding: 13px;
    border-top: 1px solid #f5e5ee;
}

.message-input input {
    min-width: 0;
    flex: 1;
    padding: 12px;
    border: 1px solid #f0dce8;
    border-radius: 25px;
    outline: none;
}

.message-input button {
    padding: 0 17px;
    border: none;
    border-radius: 25px;
    background: #f2c8de;
    color: #946a84;
    font-weight: 900;
}

.footer {
    text-align: center;
    font-family: 'VT323', monospace;
    font-size: 17px;
    padding: 9px;
    color: #c49ab5;
    border-top: 1px dashed #efdce8;
}

@media(max-width:600px) {
    .app {
        width: 96%;
        height: 88vh;
        margin: 4vh auto;
    }

    .sidebar {
        width: 112px;
    }

    .side-header {
        padding: 12px 7px;
    }

    .side-header .logo {
        font-size: 23px;
    }

    .profile {
        font-size: 9px;
    }

    .search {
        padding: 6px;
    }

    .search input {
        font-size: 10px;
        padding: 9px 4px;
    }

    .search button {
        font-size: 9px;
        padding: 8px 2px;
    }

    .user-item {
        flex-direction: column;
        text-align: center;
        gap: 4px;
        padding: 9px 3px;
    }

    .user-info strong {
        font-size: 10px;
    }

    .user-info small {
        font-size: 9px;
    }

    .section-title {
        font-size: 18px;
        padding: 10px 5px;
    }

    .logout {
        font-size: 9px;
    }

    .chat-header {
        padding: 10px 7px;
    }

    .messages {
        padding: 10px 7px;
    }

    .bubble {
        max-width: 92%;
    }

    .message-input {
        padding: 8px;
    }

    .message-input button {
        padding: 0 12px;
        font-size: 11px;
    }

    .footer {
        font-size: 14px;
    }
}
</style>
</head>

<body>

<div class="decoration star1">✧ ♡</div>
<div class="decoration star2">☆ ✧</div>

<!-- LOGIN -->

<div class="auth-page" id="authPage">

    <div class="auth-card">

        <div class="logo">chat<span>ly.</span></div>
        <div class="pixel">WELCOME TO MY LITTLE WORLD!</div>

        <div class="subtitle">
            a little space to connect ♡
        </div>

        <div id="signupFields">
            <input id="username" placeholder="Choose a username">
        </div>

        <input id="email" type="email" placeholder="Email address">
        <input id="password" type="password" placeholder="Password">

        <button class="primary" id="authButton" onclick="authenticate()">
            Create account ♡
        </button>

        <div class="switch">
            <span id="switchText">Already a member?</span>
            <a onclick="toggleAuth()" id="switchLink">Log in</a>
        </div>

        <div id="notice"></div>

    </div>
</div>

<!-- MAIN WEBSITE -->

<div class="app hidden" id="mainApp">

    <div class="sidebar">

        <div class="side-header">
            <div class="logo">chat<span>ly.</span></div>
            <div class="pixel">ONLINE WORLD ♡</div>
            <div class="profile" id="myProfile"></div>
            <button class="logout" onclick="logout()">Log out ↗</button>
        </div>

        <div class="search">
            <input id="userSearch" placeholder="Find a friend...">
            <button onclick="searchUser()">SEARCH ♡</button>
        </div>

        <div class="section-title">MY CHATS ✧</div>

        <div class="user-list" id="conversationList"></div>

    </div>

    <div class="chat-panel">

        <div class="chat-header" id="chatHeader">
            <div class="empty">
                ✧ Welcome to Chatly! ✧<br>
                Select a friend to begin.
            </div>
        </div>

        <div class="messages" id="messages">
            <div class="empty">
                ♡<br>
                your messages will live here
            </div>
        </div>

        <div class="message-input">
            <input id="messageText" placeholder="Write something sweet..." disabled>
            <button id="sendButton" onclick="sendMessage()" disabled>SEND</button>
        </div>

        <div class="footer">
            made with ♡ just for you
        </div>

    </div>
</div>

<script>

// =================================
// FIREBASE CONFIGURATION
// =================================

// Replace with YOUR Firebase configuration!

const firebaseConfig = {
  apiKey: "AIzaSyBGUYNp6hczw6_YKLzc90pEjjAGYtueuEE",
  authDomain: "chatly-e5472.firebaseapp.com",
  databaseURL: "https://chatly-e5472-default-rtdb.asia-southeast1.firebasedatabase.app",
  projectId: "chatly-e5472",
  storageBucket: "chatly-e5472.firebasestorage.app",
  messagingSenderId: "560735622766",
  appId: "1:560735622766:web:46ce87e49205c78f62f87f",
  measurementId: "G-5FZ3TRJ897"
};

firebase.initializeApp(firebaseConfig);

const auth = firebase.auth();
const db = firebase.firestore();
const rtdb = firebase.database();

let currentUser = null;
let currentConversation = null;
let currentPartner = null;
let isSignup = true;

let conversationListener = null;
let messageListener = null;
let presenceListener = null;

let presenceData = {};
let userCache = {};
let conversationData = [];

const $ = id => document.getElementById(id);


// =================================
// LOGIN AND SIGNUP
// =================================

function toggleAuth() {

    isSignup = !isSignup;

    $("signupFields").classList.toggle(
        "hidden", !isSignup
    );

    $("authButton").textContent =
        isSignup ? "Create account ♡" : "Log in ♡";

    $("switchText").textContent =
        isSignup ? "Already a member?" : "New to Chatly?";

    $("switchLink").textContent =
        isSignup ? "Log in" : "Sign up";

    $("notice").textContent = "";
}

async function authenticate() {

    const email = $("email").value.trim();
    const password = $("password").value;
    const username = $("username").value.trim();

    $("notice").textContent = "";

    if (!email || !password) {
        $("notice").textContent = "Fill in all fields!";
        return;
    }

    if (password.length < 6) {
        $("notice").textContent =
            "Password must have at least 6 characters.";
        return;
    }

    if (isSignup && !/^[a-zA-Z0-9_]{3,20}$/.test(username)) {
        $("notice").textContent =
            "Username: 3-20 letters, numbers or underscores.";
        return;
    }

    try {

        if (isSignup) {

            const result =
                await auth.createUserWithEmailAndPassword(
                    email, password
                );

            await db.collection("users")
                .doc(result.user.uid)
                .set({
                    username: username,
                    usernameLower: username.toLowerCase(),
                    createdAt:
                        firebase.firestore.FieldValue.serverTimestamp()
                });

        } else {

            await auth.signInWithEmailAndPassword(
                email, password
            );

        }

    } catch (error) {

        $("notice").textContent = error.message;

    }
}


// =================================
// AUTH STATE
// =================================

auth.onAuthStateChanged(async user => {

    if (!user) {

        currentUser = null;

        stopListeners();

        $("authPage").classList.remove("hidden");
        $("mainApp").classList.add("hidden");

        return;
    }

    try {

        const profile = await db.collection("users")
            .doc(user.uid).get();

        if (!profile.exists) {
            throw new Error("User profile not found.");
        }

        currentUser = user;

        $("myProfile").textContent =
            "logged in as @" + profile.data().username;

        $("authPage").classList.add("hidden");
        $("mainApp").classList.remove("hidden");

        startPresence();
        listenForPresence();
        listenForConversations();

    } catch (error) {

        $("notice").textContent = error.message;

        await auth.signOut();

    }
});


// =================================
// ONLINE STATUS
// =================================

function startPresence() {

    const myStatus = rtdb.ref(
        "status/" + currentUser.uid
    );

    const connection = rtdb.ref(".info/connected");

    connection.on("value", async snapshot => {

        if (snapshot.val() === true) {

            await myStatus.onDisconnect().set({
                state: "offline",
                lastChanged:
                    firebase.database.ServerValue.TIMESTAMP
            });

            await myStatus.set({
                state: "online",
                lastChanged:
                    firebase.database.ServerValue.TIMESTAMP
            });

        }
    });
}

function listenForPresence() {

    presenceListener = rtdb.ref("status");

    presenceListener.on("value", snapshot => {

        presenceData = snapshot.val() || {};

        renderConversations();
        updatePartnerStatus();

    });
}

function updatePartnerStatus() {

    if (!currentPartner) return;

    const online =
        presenceData[currentPartner.uid]?.state === "online";

    const status = $("partnerStatus");

    if (status) {
        status.textContent = online
            ? "● online now"
            : "○ offline";
    }
}


// =================================
// USER SEARCH
// =================================

async function searchUser() {

    const term = $("userSearch").value.trim().toLowerCase();

    if (!term) {
        alert("Enter a username!");
        return;
    }

    try {

        const result = await db.collection("users")
            .where("usernameLower", "==", term)
            .limit(1)
            .get();

        const list = $("conversationList");
        list.innerHTML = "";

        if (result.empty) {
            list.textContent = "No user found ♡";
            return;
        }

        result.forEach(doc => {

            if (doc.id === currentUser.uid) {
                list.textContent = "That's your account!";
                return;
            }

            const data = doc.data();

            list.appendChild(
                createUserItem(doc.id, data.username)
            );

        });

    } catch (error) {
        alert(error.message);
    }
}


// =================================
// USER ITEM
// =================================

function createUserItem(uid, username) {

    const item = document.createElement("div");

    item.className = "user-item";

    const avatar = document.createElement("div");
    avatar.className = "avatar";
    avatar.textContent = username[0].toUpperCase();

    const info = document.createElement("div");
    info.className = "user-info";

    const name = document.createElement("strong");
    name.textContent = username;

    const status = document.createElement("small");

    const online =
        presenceData[uid]?.state === "online";

    status.innerHTML = online
        ? '<span class="online-dot">●</span> online'
        : '<span class="offline-dot">●</span> offline';

    info.append(name, status);
    item.append(avatar, info);

    item.onclick = () => openConversation(uid, username);

    return item;
}


// =================================
// CONVERSATION LIST
// =================================

function listenForConversations() {

    if (conversationListener) {
        conversationListener();
    }

    conversationListener = db.collection("conversations")
        .where("participants", "array-contains", currentUser.uid)
        .onSnapshot(snapshot => {

            conversationData = snapshot.docs.map(doc => ({
                id: doc.id,
                ...doc.data()
            }));

            renderConversations();

        }, error => console.error(error));
}

async function renderConversations() {

    if (!currentUser) return;

    const list = $("conversationList");

    const chats = [...conversationData].sort((a, b) => {
        const aTime = a.lastMessageAt?.toMillis?.() || 0;
        const bTime = b.lastMessageAt?.toMillis?.() || 0;
        return bTime - aTime;
    });

    const items = [];

    for (const chat of chats) {

        const uid = chat.participants.find(
            id => id !== currentUser.uid
        );

        if (!uid) continue;

        try {

            if (!userCache[uid]) {

                const result = await db.collection("users")
                    .doc(uid).get();

                if (!result.exists) continue;

                userCache[uid] = result.data();

            }

            items.push(createUserItem(
                uid,
                userCache[uid].username
            ));

        } catch (error) {
            console.error(error);
        }
    }

    if (!currentUser) return;

    list.innerHTML = "";

    if (!items.length) {
        list.innerHTML =
            '<div class="empty">No chats yet ♡<br>Find a friend!</div>';
        return;
    }

    items.forEach(item => list.appendChild(item));
}


// =================================
// OPEN PRIVATE CHAT
// =================================

async function openConversation(uid, username) {

    try {

        const result = await db.collection("conversations")
            .where("participants", "array-contains", currentUser.uid)
            .get();

        let found = null;

        result.forEach(doc => {

            const participants = doc.data().participants;

            if (
                participants.length === 2 &&
                participants.includes(uid)
            ) {
                found = doc;
            }
        });

        if (!found) {

            const created = await db.collection("conversations")
                .add({
                    participants: [currentUser.uid, uid],
                    createdAt:
                        firebase.firestore.FieldValue.serverTimestamp(),
                    lastMessage: "",
                    lastMessageAt:
                        firebase.firestore.FieldValue.serve

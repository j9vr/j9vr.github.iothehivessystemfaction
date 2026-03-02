<!DOCTYPE html>
<html>
<head>
<title>The Hive System</title>
<style>
    body { background:#000; color:white; font-family:Arial; padding:20px; }
    h1 { text-align:center; color:#4da3ff; text-shadow:0 0 10px #0088ff; }

    .panel {
        background:#0a1a26;
        padding:20px;
        margin-top:20px;
        border-radius:10px;
        border:1px solid #1e3a5f;
        box-shadow:0 0 15px #0044ff55;
    }

    .member {
        background:#0f2438;
        padding:10px;
        margin-top:10px;
        border-radius:8px;
        border:1px solid #1c4b7f;
        font-size:18px;
    }

    button {
        background:#4da3ff;
        border:none;
        padding:10px 20px;
        font-size:16px;
        border-radius:5px;
        cursor:pointer;
        margin-top:10px;
    }
    button:hover { background:#6db3ff; }

    .remove-btn {
        float:right;
        background:red;
        color:white;
        border:none;
        padding:5px 10px;
        border-radius:4px;
        cursor:pointer;
    }
    .remove-btn:hover { background:#ff4f4f; }

    input {
        padding:10px;
        width:80%;
        border-radius:5px;
        border:none;
        font-size:16px;
    }
</style>
</head>
<body>

<h1>🐝 The Hive System</h1>

<!-- LOGIN PANEL -->
<div id="loginPanel" class="panel">
    <h2>Login</h2>
    <input id="username" placeholder="Username"><br><br>
    <input id="password" placeholder="Password" type="password"><br><br>
    <button onclick="login()">Login</button>
    <p style="color:#6db3ff; margin-top:10px;">Owner password: dxhive</p>
</div>

<!-- OWNER PANEL -->
<div id="ownerPanel" class="panel" style="display:none;">
    <h2>Owner Panel</h2>

    <h3>Add Member</h3>
    <input id="memberName" placeholder="Enter member name"><br><br>
    <button onclick="addMember()">Add Member</button>

    <h3 style="margin-top:30px;">Members</h3>
    <div id="memberList"></div>

    <br><br>
    <button onclick="logout()" style="background:#ff3333; color:white;">Logout</button>
</div>

<script>
/* --------------------------
   LOGIN SYSTEM
--------------------------- */

const CORRECT_PASSWORD = "dxhive";

function login() {
    let user = document.getElementById("username").value.trim();
    let pass = document.getElementById("password").value.trim();

    if (user === "" || pass === "") {
        alert("Enter username and password.");
        return;
    }

    if (pass !== CORRECT_PASSWORD) {
        alert("Incorrect password.");
        return;
    }

    localStorage.setItem("loggedIn", "yes");

    document.getElementById("loginPanel").style.display = "none";
    document.getElementById("ownerPanel").style.display = "block";

    showMembers();
}

function logout() {
    localStorage.removeItem("loggedIn");
    location.reload();
}

/* Auto-login if previously logged in */
if (localStorage.getItem("loggedIn") === "yes") {
    document.getElementById("loginPanel").style.display = "none";
    document.getElementById("ownerPanel").style.display = "block";
}


/* --------------------------
   MEMBER SYSTEM
--------------------------- */

let members = JSON.parse(localStorage.getItem("members")) || [];

function showMembers() {
    let list = document.getElementById("memberList");
    list.innerHTML = "";
    members.forEach((name, i) => {
        list.innerHTML += `
            <div class="member">
                ${name}
                <button class="remove-btn" onclick="removeMember(${i})">Remove</button>
            </div>
        `;
    });
}

function addMember() {
    let name = document.getElementById("memberName").value.trim();

    if (name === "") {
        alert("Enter a name.");
        return;
    }

    members.push(name);
    localStorage.setItem("members", JSON.stringify(members));
    showMembers();

    document.getElementById("memberName").value = "";
}

function removeMember(i) {
    members.splice(i, 1);
    localStorage.setItem("members", JSON.stringify(members));
    showMembers();
}
</script>

</body>
</html>

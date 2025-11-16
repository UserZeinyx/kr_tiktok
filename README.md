<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Neyx TikTok</title>
<style>
    body {
        margin: 0;
        font-family: Arial;
        background: #000;
        height: 100vh;
        display: flex;
        justify-content: center;
        align-items: center;
        backdrop-filter: blur(5px);
        color: white;
    }

    .panel {
        width: 320px;
        padding: 25px;
        background: rgba(10, 10, 10, 0.8);
        border-radius: 15px;
        box-shadow: 0 0 20px #9400ff;
        text-align: center;
        border: 2px solid #9400ff;
    }

    h2 {
        margin-top: 0;
        color: #c77aff;
        text-shadow: 0 0 10px #9400ff;
    }

    .tiktok-btn {
        width: 100%;
        padding: 12px;
        background: #000;
        border: 2px solid #9400ff;
        color: #c77aff;
        border-radius: 10px;
        cursor: pointer;
        font-size: 16px;
        transition: 0.3s;
        margin-bottom: 20px;
    }

    .tiktok-btn:hover {
        background: #9400ff;
        color: white;
    }

    #copied {
        position: fixed;
        top: 20px;
        color: #00ff8c;
        font-size: 20px;
        display: none;
        text-shadow: 0 0 10px #00ff8c;
    }

    .loader {
        border: 4px solid #333;
        border-top: 4px solid #00ff87;
        border-radius: 50%;
        width: 45px;
        height: 45px;
        animation: spin 1s linear infinite;
        margin: 10px auto;
        display: none;
    }

    @keyframes spin {
        100% { transform: rotate(360deg); }
    }

    #verifyText {
        display: none;
        color: #00ff87;
        margin-bottom: 15px;
    }

    #unlockBtn {
        width: 100%;
        padding: 12px;
        background: red;
        border: none;
        border-radius: 10px;
        color: white;
        cursor: not-allowed;
        margin-top: 10px;
        font-size: 18px;
        transition: 0.3s;
    }

    #unlockBtn.active {
        background: #00ff87;
        cursor: pointer;
    }

    #keyBox {
        display: none;
        margin-top: 20px;
        font-size: 18px;
    }

    #copyKey {
        background: transparent;
        border: 1px solid #9400ff;
        padding: 8px 15px;
        border-radius: 10px;
        color: #c77aff;
        cursor: pointer;
        margin-top: 10px;
    }

    #followInfo {
        font-size: 14px;
        color: #888;
        margin-top: 10px;
    }
</style>
</head>
<body>

<div id="copied">Link copied ✔</div>

<div class="panel">
    <h2>TikTok: neyx_ms</h2>
    <p style="color:#666;">by Fr0st</p>

    <p id="followInfo">To get the key, you must follow my TikTok.</p>

    <button class="tiktok-btn" onclick="copyTikTok()">📲 Copy TikTok Link</button>

    <div id="verifyText">✔ Verification…</div>
    <div class="loader" id="loader"></div>

    <button id="unlockBtn" disabled>Unlocked</button>

    <div id="keyBox">
        key : <b>kr-neyx</b> <br><br>
        <button id="copyKey" onclick="copyKey()">Copy Key</button>
    </div>
</div>

<script>
function copyTikTok() {
    navigator.clipboard.writeText("https://www.tiktok.com/@neyx_ms?_r=1&_t=ZN-91QswGvGjFm");
    document.getElementById("copied").style.display = "block";

    setTimeout(() => {
        document.getElementById("copied").style.display = "none";
    }, 2000);

    // Start verification animation
    document.getElementById("loader").style.display = "block";
    document.getElementById("verifyText").style.display = "block";

    // After 40 seconds the unlock button becomes available
    setTimeout(() => {
        let btn = document.getElementById("unlockBtn");
        btn.classList.add("active");
        btn.disabled = false;

        btn.onclick = function () {
            document.getElementById("keyBox").style.display = "block";
        };

    }, 40000);
}

function copyKey() {
    navigator.clipboard.writeText("kr-neyx");
    alert("Key copied!");
}
</script>

</body>
</html>

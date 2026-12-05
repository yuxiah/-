# happybdaybusseng

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday, Baby!</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    min-height: 100vh;
    background: #071b15;
    color: #fff;
    font-family: Georgia, serif;
    display: flex;
    justify-content: center;
    overflow-x: hidden;
}

.container {
    width: 100%;
    max-width: 430px;
    min-height: 100vh;
    padding: 25px 18px 40px;
    text-align: center;
    background: radial-gradient(ellipse at center, #164b36 0%, #08281e 65%, #041710 100%);
    position: relative;
    overflow: hidden;
}

#page-header h1 {
    font-size: 34px;
    margin: 14px 0 8px;
    color: #f5e5bd;
    font-weight: normal;
}

.subtitle {
    font-family: Arial, sans-serif;
    font-size: 12px;
    color: #c2d4c9;
    letter-spacing: 1px;
    line-height: 1.6;
}

/* POOL TABLE */

.table {
    margin: 35px auto 25px;
    width: 100%;
    max-width: 340px;
    height: 390px;
    background: #17613f;
    border: 13px solid #61391e;
    border-radius: 15px;
    box-shadow:
        inset 0 0 20px #062719,
        0 12px 25px #0009,
        0 0 0 4px #9a6839;
    position: relative;
    display: flex;
    align-items: center;
    justify-content: center;
}

.pocket {
    position: absolute;
    width: 27px;
    height: 27px;
    background: #080b09;
    border-radius: 50%;
    box-shadow: inset 0 2px 5px #333;
}

.p1 { top: -8px; left: -8px; }
.p2 { top: -8px; right: -8px; }
.p3 { bottom: -8px; left: -8px; }
.p4 { bottom: -8px; right: -8px; }
.p5 { top: 50%; left: -8px; transform: translateY(-50%); }
.p6 { top: 50%; right: -8px; transform: translateY(-50%); }

.opening-content {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 25px;
    position: relative;
}

.white-ball {
    width: 48px;
    height: 48px;
    border-radius: 50%;
    background: radial-gradient(circle at 30% 25%, white, #d8d8d8 70%, #999);
    box-shadow: 3px 5px 9px #001a10;
    position: relative;
    z-index: 3;
}

.cue {
    width: 190px;
    height: 7px;
    background: linear-gradient(to bottom, #e5c28b, #8b552a, #d8a56a);
    border-radius: 10px;
    position: absolute;
    top: 20px;
    left: 50%;
    transform: translateX(30px) rotate(-12deg);
    opacity: 0;
    z-index: 4;
}

.enter-btn {
    padding: 13px 35px;
    border: 1px solid #d8c18c;
    background: transparent;
    color: #f5e5bd;
    letter-spacing: 3px;
    font-size: 12px;
    cursor: pointer;
    transition: .3s;
}

.enter-btn:active {
    background: #d8c18c;
    color: #092218;
}

/* ANIMATION */

.table.playing .cue {
    animation: cueStrike .65s ease-in forwards;
}

.table.playing .white-ball {
    animation: ballStrike .8s ease-in forwards;
}

@keyframes cueStrike {
    0% { opacity: 1; transform: translateX(30px) rotate(-12deg); }
    65% { opacity: 1; transform: translateX(-15px) rotate(-12deg); }
    100% { opacity: 0; transform: translateX(-35px) rotate(-12deg); }
}

@keyframes ballStrike {
    0% { transform: translate(0,0); }
    35% { transform: translate(0,0); }
    100% { transform: translate(0,150px); opacity: 0; }
}

/* MESSAGE SECTION */

#birthday-section {
    display: none;
    animation: fadeIn 1s ease;
}

@keyframes fadeIn {
    from { opacity: 0; transform: translateY(15px); }
    to { opacity: 1; transform: translateY(0); }
}

#birthday-section h2 {
    font-size: 27px;
    font-weight: normal;
    color: #f5e5bd;
    margin: 25px 0 8px;
}

.instruction {
    font-family: Arial, sans-serif;
    font-size: 11px;
    color: #c2d4c9;
    margin-bottom: 25px;
    line-height: 1.6;
}

/* BALL RACK */

.rack {
    width: 100%;
    max-width: 310px;
    margin: 0 auto 30px;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 7px;
}

.rack-row {
    display: flex;
    justify-content: center;
    gap: 7px;
}

.ball {
    width: 49px;
    height: 49px;
    border-radius: 50%;
    border: none;
    position: relative;
    cursor: pointer;
    box-shadow: inset -4px -5px 8px #0007, 2px 4px 7px #00170e;
    display: flex;
    justify-content: center;
    align-items: center;
    transition: transform .2s;
}

.ball:active {
    transform: scale(.88);
}

.ball span {
    width: 21px;
    height: 21px;
    border-radius: 50%;
    background: #fff;
    color: #111;
    font-family: Arial, sans-serif;
    font-size: 12px;
    font-weight: bold;
    display: flex;
    justify-content: center;
    align-items: center;
}

.ball::before {
    content: "";
    position: absolute;
    width: 12px;
    height: 5px;
    background: #fff8;
    border-radius: 50%;
    top: 7px;
    left: 10px;
    transform: rotate(-35deg);
}

.yellow { background: #f5ce20; }
.blue { background: #1766c2; }
.red { background: #d92725; }
.purple { background: #7736a7; }
.orange { background: #ed851e; }
.green { background: #14804a; }
.maroon { background: #7d182d; }
.black { background: #111; }

.balls-stripe {
    background: linear-gradient(to bottom, #ed851e 0 30%, white 30% 70%, #ed851e 70%);
}

.blue-stripe {
    background: linear-gradient(to bottom, #1766c2 0 30%, white 30% 70%, #1766c2 70%);
}

.red-stripe {
    background: linear-gradient(to bottom, #d92725 0 30%, white 30% 70%, #d92725 70%);
}

.green-stripe {
    background: linear-gradient(to bottom, #14804a 0 30%, white 30% 70%, #14804a 70%);
}

.purple-stripe {
    background: linear-gradient(to bottom, #7736a7 0 30%, white 30% 70%, #7736a7 70%);
}

.maroon-stripe {
    background: linear-gradient(to bottom, #7d182d 0 30%, white 30% 70%, #7d182d 70%);
}

.eight-ball {
    border: 2px solid #d7bd80;
    box-shadow: 0 0 15px #d7bd8055, inset -4px -5px 8px #0007;
}

/* POPUP */

.modal {
    display: none;
    position: fixed;
    inset: 0;
    background: #000b;
    z-index: 10;
    justify-content: center;
    align-items: center;
    padding: 22px;
}

.modal-content {
    background: #103b2b;
    border: 1px solid #bca36d;
    border-radius: 12px;
    width: 100%;
    max-width: 350px;
    max-height: 85vh;
    overflow-y: auto;
    padding: 30px 22px;
    position: relative;
    box-shadow: 0 10px 40px #0009;
    animation: fadeIn .35s ease;
}

.modal-content h3 {
    color: #f5e5bd;
    font-size: 24px;
    font-weight: normal;
    margin-bottom: 18px;
}

.modal-content p {
    color: #e1e9df;
    font-family: Arial, sans-serif;
    font-size: 14px;
    line-height: 1.8;
    white-space: pre-line;
}

.close-btn {
    margin-top: 25px;
    padding: 10px 25px;
    background: transparent;
    border: 1px solid #bca36d;
    color: #f5e5bd;
    letter-spacing: 2px;
    cursor: pointer;
}

/* RONLIN FARM / MEMORIES SECTION */

#farm-section {
    display: none;
    width: 100%;
    min-height: 100vh;
    padding: 35px 12px;
    text-align: center;
    background: #f5e6c8;
    color: #60452f;
    border-radius: 12px;
    animation: fadeIn 1s ease;
}

#farm-section h1 {
    font-size: 2.2rem;
    margin-bottom: 8px;
    color: #80552f;
    font-weight: normal;
}

.farm-subtitle {
    margin-bottom: 28px;
    font-size: 0.95rem;
    color: #806044;
    font-style: italic;
}

.farm-gallery {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 15px;
    max-width: 650px;
    margin: 25px auto;
    padding: 5px;
}

.farm-photo {
    background: #fffaf0;
    padding: 7px;
    border: 2px solid #c99b60;
    border-radius: 8px;
    box-shadow: 0 4px 10px #00000020;
}

.farm-photo img {
    width: 100%;
    height: 175px;
    display: block;
    object-fit: cover;
    border-radius: 4px;
}

.farm-photo:nth-child(odd) {
    transform: rotate(-1.5deg);
}

.farm-photo:nth-child(even) {
    transform: rotate(1.5deg);
}

.farm-photo p {
    margin: 9px 3px 5px;
    font-size: 0.8rem;
    line-height: 1.4;
    color: #60452f;
}

.farm-ending {
    margin: 35px auto 20px;
    max-width: 500px;
    line-height: 1.7;
    color: #60452f;
    padding: 0 5px;
}

#farm-section .farm-ending h2 {
    color: #80552f;
    font-size: 24px;
    font-weight: normal;
    margin: 25px 0 12px;
}

.farm-ending p {
    margin-bottom: 12px;
}

.farm-button {
    background: #8b633d;
    color: white;
    border: none;
    padding: 12px 22px;
    border-radius: 25px;
    font-size: 0.95rem;
    cursor: pointer;
    margin: 12px 5px;
    transition: .3s;
}

.farm-button:hover {
    background: #68472c;
}

@media (max-width: 360px) {
    .table { height: 350px; }
    .ball { width: 43px; height: 43px; }
    .ball span { width: 19px; height: 19px; font-size: 11px; }
    .rack { gap: 5px; }
    .rack-row { gap: 5px; }

    .farm-gallery {
        gap: 10px;
    }

    .farm-photo img {
        height: 145px;
    }

    .farm-photo p {
        font-size: 0.72rem;
    }
}
</style>
</head>

<body>

<div class="container">

    <!-- OPENING HEADER -->
    <div id="page-header">
        <h1>Happy Birthday, Baby!</h1>
        <p class="subtitle">Siyang tunay na adik sa bilyar :P</p>
    </div>

    <!-- FIRST SCREEN -->
    <div class="table" id="poolTable">
        <div class="pocket p1"></div>
        <div class="pocket p2"></div>
        <div class="pocket p3"></div>
        <div class="pocket p4"></div>
        <div class="pocket p5"></div>
        <div class="pocket p6"></div>

        <div class="opening-content" id="openingContent">
            <div class="cue"></div>
            <div class="white-ball"></div>
            <button class="enter-btn" id="enterBtn" onclick="startGame()">
                Clliiiiickkkkkkkk
            </button>
        </div>
    </div>

    <!-- SECOND SCREEN: BALL RACK -->
    <section id="birthday-section">
        <h2>For my pogi na boyfie :v</h2>
        <p class="instruction">
            Decided to make every ball have a message
        </p>

        <div class="rack">

            <div class="rack-row">
                <button class="ball yellow" onclick="showMessage(1)"><span>1</span></button>
            </div>

            <div class="rack-row">
                <button class="ball blue" onclick="showMessage(2)"><span>2</span></button>
                <button class="ball red" onclick="showMessage(3)"><span>3</span></button>
            </div>

            <div class="rack-row">
                <button class="ball purple" onclick="showMessage(4)"><span>4</span></button>
                <button class="ball orange" onclick="showMessage(5)"><span>5</span></button>
                <button class="ball green" onclick="showMessage(6)"><span>6</span></button>
            </div>

            <div class="rack-row">
                <button class="ball maroon" onclick="showMessage(7)"><span>7</span></button>
                <button class="ball black eight-ball" onclick="showMessage(8)"><span>8</span></button>
                <button class="ball balls-stripe" onclick="showMessage(9)"><span>9</span></button>
                <button class="ball blue-stripe" onclick="showMessage(10)"><span>10</span></button>
            </div>

            <div class="rack-row">
                <button class="ball red-stripe" onclick="showMessage(11)"><span>11</span></button>
                <button class="ball purple-stripe" onclick="showMessage(12)"><span>12</span></button>
                <button class="ball orange" onclick="showMessage(13)"><span>13</span></button>
                <button class="ball green-stripe" onclick="showMessage(14)"><span>14</span></button>
                <button class="ball maroon-stripe" onclick="showMessage(15)"><span>15</span></button>
            </div>

        </div>

        <button class="farm-button" onclick="openFarm()">
            Memories ♡
        </button>
    </section>

    
   
<!-- RONLIN FARM / OUR MEMORIES -->
<section id="farm-section">

    <h1>RonLin Farm</h1>
    <p class="farm-subtitle">
        A little collection of my favorite memories with you :VV
    </p>

    <div class="farm-gallery">

        <div class="farm-photo">
            <img src="https://i.ibb.co/x855y771/945685035-1460731568975919-2641223702887165346-n.jpg"  alt="Our memory 1">
            <p>One of my favorite moments with you ♡</p>
        </div>

        <div class="farm-photo">
            <img src="https://i.ibb.co/20d11xSs/943390923-1505711198158104-9095971200434397921-n.jpg" alt="Our memory 2">
            <p>Us being us HAHAHAHA</p>
        </div>

        <div class="farm-photo">
            <img src="https://i.ibb.co/TBDv6QrN/943458403-1149798464576413-4099240179409444222-n.jpg" alt="Our memory 3">
            <p>Another little piece of us :))</p>
        </div>

        <div class="farm-photo">
            <img src="https://i.ibb.co/Pv5GH7Sd/944826974-4875353866028133-1588714511651775841-n.jpg" alt="Our memory 4">
            <p>Keeping this one forever ♡</p>
        </div>

        <div class="farm-photo">
            <img src="https://i.ibb.co/wZx80w0x/943984675-2295966500977084-3487932433834809643-n.jpg" alt="Our memory 5">
            <p>Just happy moments with you</p>
        </div>

        <div class="farm-photo">
            <img src="https://i.ibb.co/qMh5H9NQ/943930615-1476040043856585-7674664364451547336-n.jpg" alt="Our memory 6">
            <p>My favorite person to make memories with</p>
        </div>

        <div class="farm-photo">
            <img src="https://i.ibb.co/ksn2VTD8/945522899-1703792234664440-625817256776717397-n.jpg" alt="Our memory 7">
            <p>More moments I'd love to keep</p>
        </div>

        <div class="farm-photo">
            <img src="https://i.ibb.co/RTzRTsst/944583746-1033872592320529-1323812643203391192-n.jpg" alt="Our memory 8">
            <p>It's always better when it's with you</p>
        </div>

        <div class="farm-photo">
            <img src="https://i.ibb.co/8Dp9f4c3/943548306-1178617318248932-7129455912760050251-n.jpg" alt="Our memory 9">
            <p>A little memory to look back on ♡</p>
        </div>

        <div class="farm-photo">
            <img src="https://i.ibb.co/wr66TzzS/945685035-1460731568975919-2641223702887165346-n.jpg" alt="Our memory 10">
            <p>And one more, because why not hehe</p>
        </div>

    </div>

    <div class="farm-ending">
        <h2>Our little world ♡</h2>
        <p>
            Here's to all the little moments we've shared,
            the memories we've made, and all the ones we
            haven't experienced yet.
        <p>
        Thank you for
            being my favorite person and my favorite co-op
            partner. :DDD
        </p>
    </div>

    <button class="farm-button" onclick="closeFarm()">
        Back to our billiards ♡
    </button>

</section>

<!-- MESSAGE POPUP -->
<div class="modal" id="messageModal" onclick="closeOutside(event)">
    <div class="modal-content">
        <h3 id="modalTitle">Only little messages</h3>
        <p id="modalMessage"></p>
        <button class="close-btn" onclick="closeModal()">CLOSE</button>
    </div>
</div>

<script>

// YOUR BIRTHDAY MESSAGES

const messages = {
    1: {
        title: "First of all...",
        text: "Thank you for making these past months so much better for the both of us. I may not say it every day (especially since inaaway kita lagi HAHAHAHA), but I'm genuinely happy and grateful to have you by my side. I hope you know how much I appreciate having you in my life, even in the simplest ways :))"
    },

    2: {
        title: "My 'Baby'",
        text: "It still feels a little weird calling you that, especially when I remember how distant I was the first time we talked. Who would've thought na I'd eventually be the one calling you baby? HAHAKDKSA. BUTTT I'm really lucky that I get to call you that now, and honestly, I wouldn't have it any other way."
    },

    3: {
        title: "'Always' in everything",
        text: "To my 'Always' — the person I aaway, inaaway, ginagalit, pinapagalitan, and takbuhan whenever I feel too tired with everything. I hope you know that you can always come to me too, okay? You don't have to figure everything out on your own and please, never let anyone take that kulit away from you."
    },

    4: {
        title: "I love u, always",
        text: "I may not say this every day, but I hope you never doubt how much I love you, kahit repetitive na minsan hehe. Even when we argue, when I get tampo, or when we don't understand each other right away, that doesn't change how I feel about you. I might get annoyed at you sometimes (a lot of times, actually uueueu), but I'll never stop loving you because of it."
    },

    5: {
        title: "Even when...",
        text: "Life may get tough sometimes, but please don't forget to smile, baby ha :DDD. I know you may not always be comfortable sharing what's bothering you, and I won't force you to tell me everything. But I hope you know that you can always talk to me whenever you're ready. I'll be here to listen, even if I don't always know what to say. And one more thing, you're so much more pogi when you smile, so smile more plz!"
    },

    6: {
        title: "My wish for you",
        text: "I wish you nothing but happiness, success, good health (limit your pag-vvape na plz, baby), peace of mind, and endless opportunities. I hope you get to achieve everything you've been working hard for, even the things you haven't told anyone about yet. I hope life becomes a little kinder to you, and that you never lose the motivation to keep going. You deserve all the good things coming your way."
    },

    7: {
        title: "Us",
        text: "I may not have everything figured out, especially when it comes to the two of us. We still have a lot to learn, understand, and work on, but I trust that whatever God has planned for us will be good. I don't know exactly what the future holds, but I do know that I really, really want us to work out. I hope we get to grow together and figure things out along the way. :(( "
    },

    8: {
        title: "Mi Bertdei Liter",
        text: "HAPPY BIRTHDAY, BABY KOOOOOO!\n\nI hope today reminds you of how special you are, not just to me, but to everyone lucky enough to know you.\n\nI really wish I could give you everything your heart desires, wag lang talaga pera HAHAHAH. For now, I hope this little surprise makes your day a bit better (kahit compared sa bigay ng iba ay maliit huhu). I hope you know that you deserve to feel happy, appreciated, and loved every single day.\n\nAgain, I can't thank you enough for always being here (not physically). Even with the distance, you've become such a big part of my everyday life, and I'm genuinely grateful for that. I hope this new chapter brings you closer to your dreams and gives you more reasons to live your life to the fullest.\n\nAnd no matter how many birthdays pass, I hope I get to celebrate many more of them with you, hopefully in person na talaga.\n\nI love you so much, baby. Happy birthdayyyy! ♡"
    },

    9: {
        title: "A promise",
        text: "Not just to you but also to myself, I promise to keep doing my best to be there for you. To comfort you, guide you, listen to you, and most importantly, pray for you. I may not always know what to say or do, but I'll always try to make you feel that you don't have to go through everything alone."
    },

    10: {
        title: "You deserve",
        text: "You deserve so much more than what you give yourself credit for, baby. I hope you never settle for less than what you deserve, especially when it comes to your happiness. Don't be too hard on yourself, okay? You're doing better than you think, and I'm always proud of you, always."
    },

    11: {
        title: "My comfort",
        text: "It's funny how someone can become such a big part of your everyday life without even realizing it. Somehow, talking to you makes my day a little better, even when we're just talking about the most random things. Thank you for being my pahinga, baby. I hope I can be that for you too."
    },

    12: {
        title: "More memories",
        text: "I still have so many things I want to do with you, so many places to go and memories to make. More dates, more kulitan, more co-op with miso, and more moments na tayo lang. I really hope we get to experience all those things together, preferably in person na talaga HAHAHAHA."
    },

    13: {
        title: "Always remember",
        text: "Please don't ever think na you have to be okay all the time. You can get tired, you can have bad days, and you can make mistakes. You don't have to prove anything to me just to be deserving of love. I love you as you are, baby, so please be kinder to yourself din, okay?"
    },

    14: {
        title: "My favorite notification",
        text: "As much as I like teasing and annoying you, I genuinely love hearing from you. Kahit simpleng update lang or random calls mo, I always look forward to it. You don't even have to do anything special, sometimes just knowing that you're there is already enough to make me smile hehe."
    },

    15: {
        title: "One last thing",
        text: "I know I don't always get things right, and there are times na im too stubborn or ang hirap kong intindihin HAHAHAHA. But please know that I never want you to question how much you mean to me. I'm really happy that it's you, baby. Thank you for being part of my life. I love you, always. Happy birthday ulit, my babyy! :DDD"
    }
};

// MOVE TO THE SECOND SCREEN

function startGame() {
    const table = document.getElementById("poolTable");
    const button = document.getElementById("enterBtn");

    button.disabled = true;
    button.style.opacity = "0";

    table.classList.add("playing");

    setTimeout(() => {
        table.style.display = "none";

        document.getElementById("page-header").style.display = "none";
        document.getElementById("birthday-section").style.display = "block";

        document.getElementById("birthday-section").scrollIntoView({
            behavior: "smooth",
            block: "start"
        });
    }, 1100);
}

// SHOW THE SELECTED BALL MESSAGE

function showMessage(number) {
    const message = messages[number];
    if (!message) return;

    document.getElementById("modalTitle").textContent = message.title;
    document.getElementById("modalMessage").textContent = message.text;

    document.getElementById("birthday-section").style.display = "none";
    document.getElementById("messageModal").style.display = "flex";
}

// CLOSE MESSAGE AND RETURN TO BALL RACK

function closeModal() {
    document.getElementById("messageModal").style.display = "none";
    document.getElementById("birthday-section").style.display = "block";
}

// CLOSE WHEN TAPPING OUTSIDE THE MESSAGE

function closeOutside(event) {
    if (event.target.id === "messageModal") {
        closeModal();
    }
}

// OPEN RONLIN FARM / MEMORIES

function openFarm() {
    document.getElementById("birthday-section").style.display = "none";
    document.getElementById("farm-section").style.display = "block";

    document.getElementById("farm-section").scrollIntoView({
        behavior: "smooth",
        block: "start"
    });
}

// RETURN TO BALL RACK

function closeFarm() {
    document.getElementById("farm-section").style.display = "none";
    document.getElementById("birthday-section").style.display = "block";

    document.getElementById("birthday-section").scrollIntoView({
        behavior: "smooth",
        block: "start"
    });
}

</script>

</body>
</html>

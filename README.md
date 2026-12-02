<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>VideoX</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    background:#000;
    font-family:sans-serif;
    overflow:hidden;
}

.video-area{
    height:100vh;
    width:100%;
    background:#444;
    color:white;
    display:flex;
    justify-content:center;
    align-items:center;
    font-size:40px;
    position:relative;
}

.popular-comment{
    position:absolute;
    bottom:90px;
    left:10px;
    right:10px;
    background:rgba(0,0,0,.8);
    color:white;
    padding:15px;
    border-radius:15px;
    cursor:pointer;
}

.comments{
    position:fixed;
    left:0;
    right:0;
    bottom:0;
    height:60vh;
    background:white;
    transform:translateY(100%);
    transition:0.3s;
    z-index:20;
    overflow:auto;
    border-radius:20px 20px 0 0;
}

.comments.open{
    transform:translateY(0);
}

.comment{
    padding:15px;
    border-bottom:1px solid #ddd;
}

.bottom-bar{
    position:fixed;
    bottom:0;
    width:100%;
    height:70px;
    background:black;
    display:flex;
    justify-content:center;
    align-items:center;
    z-index:30;
}

.plus-btn{
    width:60px;
    height:60px;
    border-radius:50%;
    border:none;
    font-size:40px;
    background:white;
}

.modal{
    position:fixed;
    inset:0;
    background:rgba(0,0,0,.8);
    display:none;
    justify-content:center;
    align-items:center;
    z-index:100;
}

.modal-content{
    width:90%;
    max-width:400px;
    background:white;
    padding:20px;
    border-radius:20px;
}
</style>

</head>
<body>

<div class="video-area">

VIDEO

<div class="popular-comment" onclick="toggleComments()">
🔥 人気コメント
<br><br>
文化祭楽しそう！
</div>

</div>

<div id="comments" class="comments">

<div class="comment">文化祭楽しそう！</div>
<div class="comment">編集いいね！</div>
<div class="comment">続き見たい！</div>

</div>

<div class="bottom-bar">
<button class="plus-btn" onclick="openModal()">+</button>
</div>

<div id="modal" class="modal">

<div class="modal-content">

<h2>動画投稿</h2>

<input type="file" accept="video/*">

<button onclick="aiEdit()">
AI編集
</button>

<button>
投稿する
</button>

<button onclick="closeModal()">
閉じる
</button>

</div>

</div>

<script>

function toggleComments(){
document.getElementById('comments')
.classList.toggle('open');
}

function openModal(){
document.getElementById('modal')
.style.display='flex';
}

function closeModal(){
document.getElementById('modal')
.style.display='none';
}

function aiEdit(){
alert('AI編集機能準備中');
}

</script>

</body>
</html>

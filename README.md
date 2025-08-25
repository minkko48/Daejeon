# Daejeon
숭의여중 대전
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <title>숭의여자중 대신전해드립니다</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #fff;
      color: #333;
      display: flex;
      justify-content: center;
      padding: 40px;
    }
    .container {
      width: 600px;
    }
    h2 {
      border-bottom: 2px solid #ddd;
      padding-bottom: 5px;
    }
    input, textarea, button {
      width: 100%;
      padding: 8px;
      margin: 6px 0;
      border: 1px solid #ccc;
      border-radius: 5px;
    }
    button {
      cursor: pointer;
      background: #333;
      color: #fff;
      border: none;
    }
    .post, .member {
      border: 1px solid #ddd;
      padding: 12px;
      margin: 12px 0;
      border-radius: 5px;
    }
    .small {
      font-size: 12px;
      color: gray;
    }
    .actions {
      display: flex;
      gap: 10px;
      margin-top: 8px;
    }
    .comment {
      margin-left: 15px;
      font-size: 14px;
      border-left: 2px solid #ddd;
      padding-left: 8px;
    }
  </style>
</head>
<body>
<div class="container">

  <h2>회원가입</h2>
  <input type="text" id="nickname" placeholder="닉네임 (대전아이디)">
  <input type="password" id="hostCode" placeholder="호스트 코드 (호스트만 입력)">
  <button onclick="register()">가입하기</button>

  <div id="memberArea" style="display:none;">
    <h2>게시판</h2>
    <textarea id="postContent" placeholder="전하고 싶은 말을 입력하세요"></textarea>
    <button onclick="addPost()">게시하기</button>
    <div id="posts"></div>
  </div>

  <div id="hostArea" style="display:none;">
    <h2>가입자 명단 (호스트 전용)</h2>
    <div id="memberList"></div>
  </div>

</div>

<script>
  let members = [];
  let posts = [];
  let currentUser = null;
  let isHost = false;

  function register() {
    const nickname = document.getElementById("nickname").value.trim();
    const hostCode = document.getElementById("hostCode").value.trim();

    if (!nickname) {
      alert("닉네임을 입력하세요.");
      return;
    }

    currentUser = nickname;
    members.push(nickname);

    if (hostCode === "mm@1234") {
      isHost = true;
      document.getElementById("hostArea").style.display = "block";
      updateMemberList();
    }

    document.getElementById("memberArea").style.display = "block";
    alert(nickname + "님 환영합니다!");
  }

  function updateMemberList() {
    const memberList = document.getElementById("memberList");
    memberList.innerHTML = "";
    members.forEach(m => {
      const div = document.createElement("div");
      div.className = "member";
      div.innerText = m;
      memberList.appendChild(div);
    });
  }

  function addPost() {
    const content = document.getElementById("postContent").value.trim();
    if (!content) return;

    const now = new Date();
    const post = {
      id: Date.now(),
      author: currentUser,
      content: content,
      date: now.toLocaleString(),
      likes: 0,
      comments: []
    };

    posts.unshift(post);
    document.getElementById("postContent").value = "";
    renderPosts();
  }

  function renderPosts() {
    const postContainer = document.getElementById("posts");
    postContainer.innerHTML = "";

    posts.forEach(p => {
      const div = document.createElement("div");
      div.className = "post";
      div.innerHTML = `
        <b>${p.author}</b> <span class="small">${p.date}</span><br>
        ${p.content}
        <div class="actions">
          <button onclick="likePost(${p.id})">좋아요 (${p.likes})</button>
          <button onclick="commentPrompt(${p.id})">댓글</button>
          ${isHost || p.author === currentUser ? `<button onclick="deletePost(${p.id})">삭제</button>` : ""}
        </div>
        <div>
          ${p.comments.map(c => `<div class="comment"><b>${c.author}</b>: ${c.text}</div>`).join("")}
        </div>
      `;
      postContainer.appendChild(div);
    });
  }

  function likePost(id) {
    const post = posts.find(p => p.id === id);
    if (post) {
      post.likes++;
      renderPosts();
    }
  }

  function commentPrompt(id) {
    const text = prompt("댓글을 입력하세요:");
    if (text) {
      const post = posts.find(p => p.id === id);
      post.comments.push({author: currentUser, text});
      renderPosts();
    }
  }

  function deletePost(id) {
    posts = posts.filter(p => p.id !== id);
    renderPosts();
  }
</script>
</body>
</html>
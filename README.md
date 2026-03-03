<!DOCTYPE html>
<html lang="zh">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>医疗知识平台 - 首页</title>
    <!-- Bootstrap 5 样式 -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <style>
        /* 自定义样式 */
        body {
            background-color: #f8f9fa;
        }
        .card {
            transition: transform 0.2s;
            border: none;
            box-shadow: 0 4px 8px rgba(0,0,0,0.05);
        }
        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 6px 12px rgba(0,0,0,0.1);
        }
        a {
            color: #0d6efd;
        }
        /* AI 聊天窗口样式 */
        .chat-container {
            position: fixed;
            bottom: 20px;
            right: 20px;
            width: 320px;
            border: 1px solid #ccc;
            border-radius: 10px;
            background-color: white;
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
            z-index: 1000;
            overflow: hidden;
        }
        .chat-header {
            background-color: #0d6efd;
            color: white;
            padding: 10px 15px;
            cursor: pointer;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .chat-body {
            max-height: 400px;
            overflow-y: auto;
            transition: max-height 0.3s ease;
        }
        .chat-body.collapsed {
            max-height: 0;
        }
        .chat-messages {
            padding: 15px;
            background-color: #f1f1f1;
            max-height: 300px;
            overflow-y: auto;
        }
        .message {
            margin-bottom: 10px;
            display: flex;
        }
        .message.user {
            justify-content: flex-end;
        }
        .message .content {
            max-width: 80%;
            padding: 8px 12px;
            border-radius: 18px;
            background-color: white;
            word-wrap: break-word;
        }
        .message.user .content {
            background-color: #0d6efd;
            color: white;
        }
        .message.bot .content {
            background-color: #e5e5ea;
        }
        .chat-input {
            display: flex;
            padding: 10px;
            border-top: 1px solid #ccc;
        }
        .chat-input input {
            flex: 1;
            padding: 8px;
            border: 1px solid #ccc;
            border-radius: 20px;
            outline: none;
        }
        .chat-input button {
            margin-left: 8px;
            padding: 8px 15px;
            border: none;
            border-radius: 20px;
            background-color: #0d6efd;
            color: white;
            cursor: pointer;
        }
        /* 模态框样式（文章详情） */
        .modal-dialog {
            max-width: 700px;
        }
        .modal-header {
            background-color: #0d6efd;
            color: white;
        }
        .modal-body {
            white-space: pre-line;
            line-height: 1.8;
        }
    </style>
</head>
<body>
    <!-- 导航栏 -->
    <nav class="navbar navbar-expand-lg navbar-light bg-light">
        <div class="container">
            <a class="navbar-brand" href="#">🏥 医疗知识库</a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item">
                        <a class="nav-link" href="#">首页</a>
                    </li>
                </ul>
            </div>
        </div>
    </nav>

    <!-- 主体内容 -->
    <div class="container mt-4">
        <!-- 搜索框 -->
        <form id="searchForm" class="row g-3 mb-4" onsubmit="event.preventDefault(); searchArticles();">
            <div class="col-auto flex-grow-1">
                <input type="text" class="form-control" id="searchInput" placeholder="搜索文章标题或内容...">
            </div>
            <div class="col-auto">
                <button type="submit" class="btn btn-primary">搜索</button>
            </div>
        </form>

        <!-- 文章列表区域 -->
        <h2>所有文章</h2>
        <div id="articleList" class="row row-cols-1 row-cols-md-2 g-4">
            <!-- 文章卡片会通过 JavaScript 动态渲染 -->
        </div>

        <!-- 免责声明 -->
        <footer class="mt-5 pt-3 text-muted border-top">
            <small>⚠️ 免责声明：本站内容仅供参考，不能替代专业医疗建议。如有不适，请及时就医。</small>
        </footer>
    </div>

    <!-- 文章详情模态框 -->
    <div class="modal fade" id="articleModal" tabindex="-1" aria-labelledby="articleModalLabel" aria-hidden="true">
        <div class="modal-dialog">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title" id="articleModalLabel">文章标题</h5>
                    <button type="button" class="btn-close btn-close-white" data-bs-dismiss="modal" aria-label="关闭"></button>
                </div>
                <div class="modal-body" id="articleModalBody">
                    文章内容...
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">关闭</button>
                </div>
            </div>
        </div>
    </div>

    <!-- AI 助手聊天窗口 -->
    <div class="chat-container" id="chatContainer">
        <div class="chat-header" onclick="toggleChat()">
            <span>🤖 AI 医疗助手</span>
            <span class="toggle-btn" id="toggleBtn">▼</span>
        </div>
        <div class="chat-body" id="chatBody">
            <div class="chat-messages" id="chatMessages">
                <div class="message bot">
                    <div class="content">您好，我是您的医疗知识助手。有什么健康问题我可以帮您解答吗？（注意：我的回答仅供参考，不能替代医生诊断）</div>
                </div>
            </div>
            <div class="chat-input">
                <input type="text" id="userInput" placeholder="输入您的问题..." onkeypress="if(event.key==='Enter') sendMessage()">
                <button onclick="sendMessage()">发送</button>
            </div>
        </div>
    </div>

    <!-- Bootstrap JS 依赖 (Popper + Bootstrap) -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>

    <script>
        // ---------- 文章数据 (硬编码) ----------
        const articles = [
            {
                id: 1,
                title: "感冒的预防与治疗",
                category: "常见疾病",
                content: "感冒通常由病毒引起，症状包括流鼻涕、咳嗽、喉咙痛。建议多喝水、休息，必要时服用对症药物。如症状持续加重，请及时就医。",
                author: "健康小编"
            },
            {
                id: 2,
                title: "高血压日常管理",
                category: "慢性病",
                content: "高血压患者应低盐饮食、定期监测血压、遵医嘱服药。保持适量运动，戒烟限酒。如果出现头晕、胸闷等不适，请立即就医。",
                author: "心血管科普组"
            },
            {
                id: 3,
                title: "儿童疫苗接种时间表",
                category: "预防保健",
                content: "出生时：卡介苗、乙肝疫苗；1月龄：乙肝疫苗；2月龄：脊灰疫苗；3月龄：百白破疫苗...（具体请咨询当地疾控中心或社区医院）",
                author: "公共卫生部"
            },
            {
                id: 4,
                title: "糖尿病饮食指南",
                category: "慢性病",
                content: "糖尿病患者应控制总热量摄入，选择低升糖指数食物，多吃蔬菜，适量水果，定时定量进餐。避免含糖饮料和高糖糕点。",
                author: "营养科"
            }
        ];

        // 引用元素
        const articleListEl = document.getElementById('articleList');
        const searchInput = document.getElementById('searchInput');
        const articleModal = new bootstrap.Modal(document.getElementById('articleModal'));
        const modalTitle = document.getElementById('articleModalLabel');
        const modalBody = document.getElementById('articleModalBody');

        // 渲染文章卡片
        function renderArticles(articlesToRender) {
            if (articlesToRender.length === 0) {
                articleListEl.innerHTML = '<div class="alert alert-info">没有找到相关文章。</div>';
                return;
            }
            let html = '';
            articlesToRender.forEach(article => {
                html += `
                    <div class="col">
                        <div class="card h-100">
                            <div class="card-body">
                                <h5 class="card-title">
                                    <a href="#" onclick="showArticle(${article.id}); return false;" class="text-decoration-none">${article.title}</a>
                                </h5>
                                <h6 class="card-subtitle mb-2 text-muted">${article.category} · ${article.author}</h6>
                                <p class="card-text">${article.content.substring(0, 100)}...</p>
                                <a href="#" onclick="showArticle(${article.id}); return false;" class="btn btn-sm btn-outline-primary">阅读全文</a>
                            </div>
                        </div>
                    </div>
                `;
            });
            articleListEl.innerHTML = html;
        }

        // 显示文章详情（模态框）
        window.showArticle = function(articleId) {
            const article = articles.find(a => a.id === articleId);
            if (article) {
                modalTitle.innerText = article.title;
                // 处理换行
                modalBody.innerHTML = article.content.replace(/\n/g, '<br>');
                articleModal.show();
            }
        };

        // 搜索功能
        window.searchArticles = function() {
            const query = searchInput.value.trim().toLowerCase();
            if (query === '') {
                renderArticles(articles);
                return;
            }
            const filtered = articles.filter(article => 
                article.title.toLowerCase().includes(query) || 
                article.content.toLowerCase().includes(query)
            );
            renderArticles(filtered);
        };

        // 初始渲染所有文章
        renderArticles(articles);

        // ---------- AI 助手功能 (关键词回复模拟) ----------
        const chatBody = document.getElementById('chatBody');
        const chatMessages = document.getElementById('chatMessages');
        const userInput = document.getElementById('userInput');
        const toggleBtn = document.getElementById('toggleBtn');

        // 简单关键词回复库
        const responses = {
            "感冒": "感冒通常由病毒引起，建议多休息、多喝水，必要时服用感冒药。如果症状持续或加重，请就医。",
            "发烧": "发烧可能是感染的表现。如果体温超过38.5℃，可考虑服用退烧药，并多喝水。持续高烧请立即就医。",
            "高血压": "高血压患者应低盐饮食、定期监测血压、遵医嘱服药。",
            "糖尿病": "糖尿病患者需控制饮食、规律运动、监测血糖，并遵医嘱用药。",
            "疫苗": "疫苗接种是预防传染病的重要手段，建议按照当地疾控中心的安排接种。",
            "默认": "您好，我是医疗知识助手。由于医疗信息具有专业性，我的回答仅供参考，如有不适请及时就医。"
        };

        // 切换聊天窗口折叠
        window.toggleChat = function() {
            if (chatBody.classList.contains('collapsed')) {
                chatBody.classList.remove('collapsed');
                toggleBtn.innerText = '▼';
            } else {
                chatBody.classList.add('collapsed');
                toggleBtn.innerText = '▲';
            }
        };

        // 添加消息到聊天窗口
        function addMessage(sender, text) {
            const messageDiv = document.createElement('div');
            messageDiv.className = `message ${sender}`;
            messageDiv.innerHTML = `<div class="content">${text}</div>`;
            chatMessages.appendChild(messageDiv);
            // 滚动到底部
            chatMessages.scrollTop = chatMessages.scrollHeight;
        }

        // 模拟 AI 回复（关键词匹配）
        function getBotReply(userMsg) {
            userMsg = userMsg.toLowerCase();
            for (let keyword in responses) {
                if (userMsg.includes(keyword)) {
                    return responses[keyword];
                }
            }
            return responses["默认"];
        }

        // 发送消息
        window.sendMessage = function() {
            const msg = userInput.value.trim();
            if (msg === '') return;
            // 显示用户消息
            addMessage('user', msg);
            userInput.value = '';
            // 模拟思考延迟
            setTimeout(() => {
                const reply = getBotReply(msg);
                addMessage('bot', reply);
            }, 500);
        };
    </script>
</body>
</html>

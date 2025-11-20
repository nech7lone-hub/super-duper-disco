<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=10">
    <title>简易连点器</title>
    <style>
        body {
            font-family: 'Microsoft YaHei', Arial, sans-serif;
            max-width: 600px;
            margin: 0 auto;
            padding: 20px;
            background-color: #f5f5f5;
        }
        .container {
            background: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0,0,0,01);
        }
        h1 {
            text-align: center;
            color: #333;
            margin-bottom: 30px;
        }
        .control-group {
            margin-bottom: 20px;
        }
        label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
            color: #555;
        }
        input[type="number"], select {
            width: 100%;
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 16px;
        }
        .button-group {
            display: flex;
            gap: 10px;
            margin-top: 30px;
        }
        button {
            flex: 1;
            padding: 12px;
            border: none;
            border-radius: 5px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            transition: all 03s ease;
        }
        #startBtn {
            background-color: #4CAF50;
            color: white;
        }
        #startBtn:hover {
            background-color: #45a049;
        }
        #stopBtn {
            background-color: #f44336;
            color: white;
        }
        #stopBtn:hover {
            background-color: #da190b;
        }
        #pauseBtn {
            background-color: #ff9800;
            color: white;
        }
        #pauseBtn:hover {
            background-color: #e68a00;
        }
        .status {
            text-align: center;
            margin-top: 20px;
            padding: 10px;
            border-radius: 5px;
            font-weight: bold;
        }
        .status.running {
            background-color: #d4edda;
            color: #155724;
        }
        .status.stopped {
            background-color: #f8d7da;
            color: #721c24;
        }
        .status.paused {
            background-color: #fff3cd;
            color: #856404;
        }
        .info {
            background-color: #e7f3ff;
            padding: 15px;
            border-radius: 5px;
            margin-top: 20px;
            border-left: 4px solid #2196F3;
        }
        .info h3 {
            margin-top: 0;
            color: #0d47a1;
        }
        .hotkey-display {
            background-color: #f8f9fa;
            padding: 8px;
            border-radius: 4px;
            font-family: monospace;
            font-size: 14px;
            color: #495057;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>简易连点器</h1>
        
        <div class="control-group">
            <label for="clickInterval">点击间隔 (毫秒):</label>
            <input type="number" id="clickInterval" value="100" min="1" max="10000">
        </div>
        
        <div class="control-group">
            <label for="clickCount">点击次数 (0表示无限):</label>
            <input type="number" id="clickCount" value="0" min="0" max="1000000">
        </div>
        
        <div class="control-group">
            <label for="clickType">点击类型:</label>
            <select id="clickType">
                <option value="left">左键点击</option>
                <option value="right">右键点击</option>
                <option value="double">双击</option>
            </select>
        </div>
        
        <div class="button-group">
            <button id="startBtn">开始连点</button>
            <button id="pauseBtn">暂停</button>
            <button id="stopBtn">停止</button>
        </div>
        
        <div class="status stopped" id="status">
            状态: 已停止
        </div>
        
        <div class="info">
            <h3>使用说明:</h3>
            <ul>
                <li>设置点击间隔和次数</li>
                <li>选择点击类型（左键/右键/双击）</li>
                <li>点击"开始连点"按钮启动</li>
                <li>将鼠标移动到目标位置</li>
                <li>程序会自动在当前鼠标位置进行点击</li>
                <li>按 <span class="hotkey-display">F8</span> 开始/暂停，按 <span class="hotkey-display">F9</span> 停止</li>
            </ul>
        </div>
    </div>

    <script>
        // 全局变量
        let clickInterval = 100;
        let clickCount = 0;
        let clickType = 'left';
        let clickTimer = null;
        let currentClicks = 0;
        let isRunning = false;
        let isPaused = false;
        
        // DOM 元素
        const startBtn = document.getElementById('startBtn');
        const pauseBtn = document.getElementById('pauseBtn');
        const stopBtn = document.getElementById('stopBtn');
        const intervalInput = document.getElementById('clickInterval');
        const countInput = document.getElementById('clickCount');
        const typeSelect = document.getElementById('clickType');
        const statusDiv = document.getElementById('status');
        
        // 初始化
        function init() {
            startBtn.addEventListener('click', startClicking);
            pauseBtn.addEventListener('click', togglePause);
            stopBtn.addEventListener('click', stopClicking);
            
            // 监听设置变化
            intervalInput.addEventListener('change', updateSettings);
            countInput.addEventListener('change', updateSettings);
            typeSelect.addEventListener('change', updateSettings);
            
            // 注册热键
            document.addEventListener('keydown', handleHotkey);
            
            updateSettings();
        }
        
        // 更新设置
        function updateSettings() {
            clickInterval = parseInt(intervalInput.value) || 100;
            clickCount = parseInt(countInput.value) || 0;
            clickType = typeSelect.value;
        }
        
        // 开始连点
        function startClicking() {
            if (isRunning && !isPaused) return;
            
            updateSettings();
            isRunning = true;
            isPaused = false;
            currentClicks = 0;
            
            updateStatus('running', '状态: 正在连点中...');
            
            // 创建点击定时器
            clickTimer = setInterval(() => {
                performClick();
                currentClicks++;
                
                // 检查是否达到点击次数限制
                if (clickCount > 0 && currentClicks >= clickCount) {
                    stopClicking();
                    updateStatus('stopped', `状态: 已完成 ${currentClicks} 次点击`);
                }
            }, clickInterval);
        }
        
        // 执行点击
        function performClick() {
            try {
                // 创建点击事件
                const clickEvent = new MouseEvent(clickType === 'double' ? 'dblclick' : 'click', {
                    bubbles: true,
                    cancelable: true,
                    view: window
                });
                
                // 获取当前鼠标位置的元素
                const elementUnderMouse = document.elementFromPoint(
                    window.event ? window.event.clientX : 0,
                    window.event ? window.event.clientY : 0
                );
                
                if (elementUnderMouse) {
                    elementUnderMouse.dispatchEvent(clickEvent);
                }
            } catch (error) {
                console.error('点击执行失败:', error);
            }
        }
        
        // 切换暂停状态
        function togglePause() {
            if (!isRunning) return;
            
            if (isPaused) {
                // 恢复连点
                startClicking();
                updateStatus('running', '状态: 继续连点中...');
            } else {
                // 暂停连点
                isPaused = true;
                clearInterval(clickTimer);
                updateStatus('paused', `状态: 已暂停 (已点击 ${currentClicks} 次)`);
            }
        }
        
        // 停止连点
        function stopClicking() {
            isRunning = false;
            isPaused = false;
            clearInterval(clickTimer);
            updateStatus('stopped', `状态: 已停止 (共点击 ${currentClicks} 次)`);
        }
        
        // 更新状态显示
        function updateStatus(status, message) {
            statusDiv.className = `status ${status}`;
            statusDiv.textContent = message;
        }
        
        // 处理热键
        function handleHotkey(event) {
            if (event.key === 'F8') {
                event.preventDefault();
                if (isRunning && !isPaused) {
                    togglePause();
                } else {
                    startClicking();
                }
            } else if (event.key === 'F9') {
                event.preventDefault();
                stopClicking();
            }
        }
        
        // 页面加载完成后初始化
        document.addEventListener('DOMContentLoaded', init);
    </script>
</body>
</html>

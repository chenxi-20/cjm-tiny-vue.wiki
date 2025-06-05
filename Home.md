<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>语音输入页面</title>
</head>
<body>
    <button id="startButton">开始语音输入</button>
    <p id="result">语音输入结果将显示在这里</p>

    <script>
        const startButton = document.getElementById('startButton');
        const resultElement = document.getElementById('result');

        // 检查浏览器是否支持 Web Speech API
        if ('webkitSpeechRecognition' in window) {
            const recognition = new webkitSpeechRecognition();
            recognition.lang = 'zh-CN'; // 设置识别语言为中文
            recognition.continuous = false; // 单次识别
            recognition.interimResults = false; // 不返回临时结果

            // 开始识别
            startButton.addEventListener('click', () => {
                recognition.start();
            });

            // 识别结果处理
            recognition.addEventListener('result', (event) => {
                const transcript = event.results[0][0].transcript;
                resultElement.textContent = transcript;
            });

            // 识别结束处理
            recognition.addEventListener('end', () => {
                console.log('语音识别已结束');
            });

            // 识别错误处理
            recognition.addEventListener('error', (event) => {
                console.error('语音识别出错:', event.error);
            });
        } else {
            resultElement.textContent = '您的浏览器不支持语音识别功能，请使用 Chrome 等支持 Web Speech API 的浏览器。';
        }
    </script>
</body>
</html>
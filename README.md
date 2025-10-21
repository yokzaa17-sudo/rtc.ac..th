# rtc.ac..th
เกมตอบคำถามเกี่ยวนักศึกษาวิชาทหาร
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>เกมตอบคำถาม นศท. พื้นฐาน</title>
    <style>
        body {
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
            background: linear - gradient (135 deg, #1e3c72 0 %, #2a5298 100 %);
            color: white;
            height: 100 %;
            overflow-x: hidden;
        }

        html {
            height: 100%;
        }

        .container {
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
            min-height: 100%;
            display: flex;
            flex-direction: column;
            justify-content: center;
        }

        .header {
            text-align: center;
            margin-bottom: 30px;
        }

        .title {
            font-size: 2.5rem;
            font-weight: bold;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .subtitle {
            font-size: 1.2rem;
            opacity: 0.9;
            margin-bottom: 20px;
        }

        .quiz-info {
            background: rgba(255,255,255,0.1);
            padding: 20px;
            border-radius: 15px;
            margin-bottom: 30px;
            backdrop-filter: blur(10px);
        }

        .start-screen {
            text-align: center;
        }

        .start-btn {
            background: linear-gradient(45deg, #ff6b6b, #ee5a24);
            color: white;
            border: none;
            padding: 15px 40px;
            font-size: 1.3rem;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
        }

        .start-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(0,0,0,0.3);
        }

        .quiz-container {
            display: none;
        }

        .progress-bar {
            background: rgba(255,255,255,0.2);
            height: 8px;
            border-radius: 4px;
            margin-bottom: 20px;
            overflow: hidden;
        }

        .progress-fill {
            background: linear-gradient(90deg, #00d2ff, #3a7bd5);
            height: 100%;
            width: 0%;
            transition: width 0.3s ease;
        }

        .question-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }

        .question-number {
            font-size: 1.1rem;
            font-weight: bold;
        }

        .timer {
            background: rgba(255,255,255,0.2);
            padding: 8px 16px;
            border-radius: 20px;
            font-weight: bold;
            min-width: 60px;
            text-align: center;
        }

        .timer.warning {
            background: #ff6b6b;
            animation: pulse 0.5s infinite alternate;
        }

        @keyframes pulse {
            from { transform: scale(1); }
            to { transform: scale(1.05); }
        }

        .question-card {
            background: rgba(255,255,255,0.1);
            padding: 30px;
            border-radius: 20px;
            margin-bottom: 20px;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255,255,255,0.2);
        }

        .question-text {
            font-size: 1.4rem;
            margin-bottom: 25px;
            line-height: 1.6;
            text-align: center;
        }

        .options {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
        }

        .option {
            background: rgba(255,255,255,0.1);
            border: 2px solid rgba(255,255,255,0.3);
            color: white;
            padding: 15px 20px;
            border-radius: 12px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-size: 1.1rem;
            text-align: center;
        }

        .option:hover {
            background: rgba(255,255,255,0.2);
            transform: translateY(-2px);
        }

        .option.selected {
            background: #3a7bd5;
            border-color: #00d2ff;
        }

        .option.correct {
            background: #27ae60;
            border-color: #2ecc71;
        }

        .option.incorrect {
            background: #e74c3c;
            border-color: #c0392b;
        }

        .next-btn {
            background: linear-gradient(45deg, #00d2ff, #3a7bd5);
            color: white;
            border: none;
            padding: 12px 30px;
            font-size: 1.1rem;
            border-radius: 25px;
            cursor: pointer;
            margin-top: 20px;
            transition: all 0.3s ease;
            display: none;
        }

        .next-btn:hover {
            transform: translateY(-2px);
        }

        .results {
            display: none;
            text-align: center;
        }

        .score {
            font-size: 3rem;
            font-weight: bold;
            margin: 20px 0;
            color: #00d2ff;
        }

        .restart-btn {
            background: linear-gradient(45deg, #ff6b6b, #ee5a24);
            color: white;
            border: none;
            padding: 15px 40px;
            font-size: 1.2rem;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
            margin-top: 20px;
        }

        .restart-btn:hover {
            transform: translateY(-2px);
        }

        @media (max-width: 768px) {
            .container {
                padding: 15px;
            }
            
            .title {
                font-size: 2rem;
            }
            
            .options {
                grid-template-columns: 1fr;
            }
            
            .question-text {
                font-size: 1.2rem;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1 class="title">🎖️ เกมตอบคำถาม นศท.</h1>
            <p class="subtitle">ความรู้พื้นฐานนักศึกษาวิชาทหาร</p>
        </div>

        <div class="start-screen" id="startScreen">
            <div class="quiz-info">
                <h3>📋 รายละเอียดเกม</h3>
                <p>• จำนวนคำถาม: 20 ข้อ</p>
                <p>• เวลาต่อข้อ: 15 วินาที</p>
                <p>• เนื้อหา: ความรู้พื้นฐาน นศท.</p>
                <p>• รูปแบบ: เลือกตอบ 4 ตัวเลือก</p>
            </div>
            <button class="start-btn" onclick="startQuiz()">🚀 เริ่มเกม</button>
        </div>

        <div class="quiz-container" id="quizContainer">
            <div class="progress-bar">
                <div class="progress-fill" id="progressFill"></div>
            </div>
            
            <div class="question-header">
                <span class="question-number" id="questionNumber">คำถามที่ 1/20</span>
                <span class="timer" id="timer">15</span>
            </div>

            <div class="question-card">
                <div class="question-text" id="questionText"></div>
                <div class="options" id="options"></div>
                <button class="next-btn" id="nextBtn" onclick="nextQuestion()">ข้อต่อไป →</button>
            </div>
        </div>

        <div class="results" id="results">
            <h2>🎉 เสร็จสิ้น!</h2>
            <div class="score" id="finalScore">0/20</div>
            <p id="scoreMessage"></p>
            <button class="restart-btn" onclick="restartQuiz()">🔄 เล่นใหม่</button>
        </div>
    </div>

    <script>
        const questions = [
            {
                question: "นศท. ย่อมาจากคำว่าอะไร?",
                options: ["นักศึกษาวิชาทหาร", "นักศึกษาวิชาการทหาร", "นักศึกษาวิทยาทหาร", "นักศึกษาวิชาชีพทหาร"],
                correct: 0
            },
            {
                question: "การฝึก นศท. ขั้นต่ำมีระยะเวลากี่ปี?",
                options: ["1 ปี", "2 ปี", "3 ปี", "4 ปี"],
                correct: 2
            },
            {
                question: "สีของชุดฝึก นศท. คือสีอะไร?",
                options: ["สีเขียวเข้ม", "สีน้ำตาล", "สีกากี", "สีดำ"],
                correct: 0
            },
            {
                question: "การทำความเคารพแบบทหารใช้มือข้างไหน?",
                options: ["มือซ้าย", "มือขวา", "ทั้งสองมือ", "ขึ้นอยู่กับสถานการณ์"],
                correct: 1
            },
            {
                question: "เครื่องหมายยศของ นศท. ปีที่ 1 คืออะไร?",
                options: ["ไม่มีเครื่องหมาย", "ดาวหนึ่งดวง", "แถบหนึ่งแถบ", "วงกลมหนึ่งวง"],
                correct: 0
            },
            {
                question: "เข็มทิศมีกี่ทิศ?",
                options: ["1 ทิศ", "6 ทิศ", "8 ทิศ", "4 ทิศ"],
                correct: 3
            },
            {
                question: "คำสั่ง 'ตรง' หมายถึงอะไร?",
                options: ["ยืนตรง", "เดินตรง", "มองตรง", "ทั้งหมดที่กล่าว"],
                correct: 0
            },
            {
                question: "สถานที่ฝึกภาคสนามหลักของ นศท. คือที่ใด?",
                options: ["เขาใหญ่", "เขาบิน", "เขาชนไก่", "เขาค้อ"],
                correct: 2
            },
            {
                question: "นศท. ที่สำเร็จชั้นปีที่ 5 จะได้รับยศอะไร?",
                options: ["ว่าที่นายสิบ", "ว่าที่ร้อยตรี", "ว่าร้อยเอก", "ว่าที่นายพัน"],
                correct: 1
            },
            {
                question: "หน้าที่หลักของ นศท. คืออะไร?",
                options: ["รับราชการทหาร", "เรียนรู้วิชาทหาร", "ป้องกันประเทศ", "ฝึกวินัย"],
                correct: 1
            },
            {
                question: "การทำความเคารพต้องทำเมื่อใด?",
                options: ["เมื่อพบผู้บังคับบัญชา", "เมื่อเข้าห้องเรียน", "เมื่อเริ่มกิจกรรม", "ทุกข้อที่กล่าว"],
                correct: 3
            },
            {
                question: "ชุดฝึก นศท. ประกอบด้วยอะไรบ้าง?",
                options: ["เสื้อ กางเกง หมวก", "เสื้อ กางเกง รองเท้า", "เสื้อ กางเกง หมวก รองเท้า", "เสื้อ กางเกง เข็มขัด"],
                correct: 2
            },
            {
                question: "ในการอ่านเเผนที่ สีเขียวบนเเผนที่ที่เเสดงถึงอะไร?",
                options: ["เเหล่งน้ำ", "พื้นที่ป่าไม้หรือพืชพรรณ", "ถนน", "อาคาร"],
                correct: 1
            },
            {
                question: "นศท. ที่สำเร็จชั้นปีที่3 มีหน้าที่อะไรเกี่ยวกับการเรียกพล?",
                options: ["ไม่ต้องเข้ารับการเรียกพล", "ต้องเข้ารับการเรียกพลเพื่อตรวจสอบเเละฝึกวิชาทหาร", "ต้องเข้ารับการเกณฑ์ทหารเหมือนคนทั่วไป", "ต้องไปรับใช้ทหารกองประจำการ2ปี"],
                correct: 1
            },
            {
                question: "การฝึกวินัยของ นศท. มีจุดประสงค์หลักคืออะไร?",
                options: ["สร้างความเข้มแข็ง", "สร้างความมีระเบียบ", "สร้างความกล้าหาญ", "สร้างความรู้"],
                correct: 1
            },
            {
                question: "นศท.ปีที่2 จะเรียนเนื้อหาเพิ่มเติมเรื่องอะไรจากปีที่1?",
                options: ["เฉพาะทฤษฎีเท่านั้น", "การบริหารจัดการเท่านั้น", "การใช้อาวุธเเละยุทธวิธีเบื้องต้น", "การเมืองเเละการทูต"],
                correct: 2
            },
            {
                question: "นศท.ที่สำเร็จชั้นปีที่3 จะได้รับยศอะไร?",
                options: ["ว่าที่ร้อยตรี", "ว่าที่นายสิบ", "ว่าที่นายร้อย", "ว่าที่จ่าสิบเอก"],
                correct: 1
            },
            {
                question: "นศท.ต้องเรียนกี่ปีเพื่อให้ได้รับการยกเว้นการเกณฑ์ทหาร?",
                options: ["1 ปี", "2 ปี ", "3 ปี ", "4 ปี"],
                correct: 2
            },
            {
                question: "วันทยหัตยถ์ หมายถึงอะไร?",
                options: ["การยกมือขวาขึ้นข้างหน้าผากเพื่อเเสดงความเคารพ", "การยกมือขึ้นเหนือหัวเพื่อเเสดงความเคารพ", "การโค้งคำนับ", "การยืนตรง"],
                correct: 0
            },
            {
                question: "หลักการสำคัญของ นศท. คืออะไร?",
                options: ["วินัย เสียสละ รักชาติ", "กล้าหาญ ซื่อสัตย์ เสียสละ", "รักชาติ ศาสน์ กษัตริย์", "ทั้งหมดที่กล่าว"],
                correct: 3
            }
        ];

        let currentQuestion = 0;
        let score = 0;
        let timeLeft = 15;
        let timer;
        let selectedAnswer = null;

        function startQuiz() {
            document.getElementById('startScreen').style.display = 'none';
            document.getElementById('quizContainer').style.display = 'block';
            showQuestion();
            startTimer();
        }

        function showQuestion() {
            const question = questions[currentQuestion];
            document.getElementById('questionNumber').textContent = `คำถามที่ ${currentQuestion + 1}/20`;
            document.getElementById('questionText').textContent = question.question;
            
            const optionsContainer = document.getElementById('options');
            optionsContainer.innerHTML = '';
            
            question.options.forEach((option, index) => {
                const button = document.createElement('button');
                button.className = 'option';
                button.textContent = option;
                button.onclick = () => selectAnswer(index);
                optionsContainer.appendChild(button);
            });

            updateProgress();
            resetTimer();
        }

        function selectAnswer(index) {
            if (selectedAnswer !== null) return;
            
            selectedAnswer = index;
            const options = document.querySelectorAll('.option');
            const question = questions[currentQuestion];
            
            clearInterval(timer);
            
            options.forEach((option, i) => {
                if (i === question.correct) {
                    option.classList.add('correct');
                } else if (i === selectedAnswer) {
                    option.classList.add('incorrect');
                }
                option.style.pointerEvents = 'none';
            });

            if (selectedAnswer === question.correct) {
                score++;
            }

            document.getElementById('nextBtn').style.display = 'block';
        }

        function nextQuestion() {
            currentQuestion++;
            selectedAnswer = null;
            document.getElementById('nextBtn').style.display = 'none';
            
            if (currentQuestion < questions.length) {
                showQuestion();
                startTimer();
            } else {
                showResults();
            }
        }

        function startTimer() {
            timeLeft = 15;
            updateTimerDisplay();
            
            timer = setInterval(() => {
                timeLeft--;
                updateTimerDisplay();
                
                if (timeLeft <= 5) {
                    document.getElementById('timer').classList.add('warning');
                }
                
                if (timeLeft <= 0) {
                    clearInterval(timer);
                    if (selectedAnswer === null) {
                        selectAnswer(-1); // Auto-select wrong answer
                    }
                }
            }, 1000);
        }

        function resetTimer() {
            clearInterval(timer);
            timeLeft = 15;
            document.getElementById('timer').classList.remove('warning');
            updateTimerDisplay();
        }

        function updateTimerDisplay() {
            document.getElementById('timer').textContent = timeLeft;
        }

        function updateProgress() {
            const progress = ((currentQuestion + 1) / questions.length) * 100;
            document.getElementById('progressFill').style.width = progress + '%';
        }

        function showResults() {
            document.getElementById('quizContainer').style.display = 'none';
            document.getElementById('results').style.display = 'block';
            
            document.getElementById('finalScore').textContent = `${score}/20`;
            
            let message = '';
            const percentage = (score / 20) * 100;
            
            if (percentage >= 90) {
                message = '🏆 ยอดเยี่ยม! คุณมีความรู้เรื่อง นศท. อย่างดีเลิศ';
            } else if (percentage >= 80) {
                message = '🎖️ ดีมาก! คุณมีความรู้พื้นฐานที่แข็งแกร่ง';
            } else if (percentage >= 70) {
                message = '👍 ดี! คุณมีความรู้พื้นฐานที่ดี';
            } else if (percentage >= 60) {
                message = '📚 พอใช้ ควรศึกษาเพิ่มเติม';
            } else {
                message = '💪 ต้องพยายามมากขึ้น ลองเล่นใหม่นะ!';
            }
            
            document.getElementById('scoreMessage').textContent = message;
        }

        function restartQuiz() {
            currentQuestion = 0;
            score = 0;
            selectedAnswer = null;
            
            document.getElementById('results').style.display = 'none';
            document.getElementById('startScreen').style.display = 'block';
            
            resetTimer();
        }
    </script>

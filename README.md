<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>나이아드 물절약 시스템</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Noto Sans KR', sans-serif;
        }
        
        body {
            background-color: #f5f8fa;
            color: #333;
            line-height: 1.6;
        }
        
        header {
            background-color: #3498db;
            color: white;
            padding: 15px 0;
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
        }
        
        .header-container {
            max-width: 1000px;
            margin: 0 auto;
            padding: 0 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            font-size: 24px;
            font-weight: bold;
        }
        
        .user-section {
            display: flex;
            align-items: center;
        }
        
        .user-icon {
            width: 35px;
            height: 35px;
            background-color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-right: 10px;
            color: #3498db;
            font-weight: bold;
        }
        
        main {
            max-width: 1000px;
            margin: 20px auto;
            padding: 0 20px;
        }
        
        .tab-container {
            margin: 20px 0;
        }
        
        .tabs {
            display: flex;
            border-bottom: 1px solid #ddd;
            margin-bottom: 20px;
        }
        
        .tab {
            padding: 10px 20px;
            cursor: pointer;
            border-bottom: 3px solid transparent;
        }
        
        .tab.active {
            border-bottom-color: #3498db;
            color: #3498db;
            font-weight: bold;
        }
        
        .tab-content {
            display: none;
        }
        
        .tab-content.active {
            display: block;
        }
        
        .dashboard-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
        }
        
        .card {
            background-color: white;
            border-radius: 8px;
            padding: 20px;
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
        }
        
        .card-title {
            font-size: 16px;
            font-weight: bold;
            margin-bottom: 15px;
            color: #555;
        }
        
        .water-usage {
            font-size: 32px;
            font-weight: bold;
            color: #3498db;
            margin-bottom: 10px;
        }
        
        .water-comparison {
            font-size: 14px;
            color: #666;
        }
        
        .positive {
            color: #27ae60;
        }
        
        .negative {
            color: #e74c3c;
        }
        
        .chart-container {
            height: 200px;
            margin-top: 10px;
        }
        
        .progress-container {
            margin-top: 15px;
        }
        
        .progress-label {
            display: flex;
            justify-content: space-between;
            margin-bottom: 5px;
            font-size: 14px;
        }
        
        .progress-bar-outer {
            width: 100%;
            height: 8px;
            background-color: #ecf0f1;
            border-radius: 4px;
            overflow: hidden;
        }
        
        .progress-bar-inner {
            height: 100%;
            background-color: #3498db;
            border-radius: 4px;
            transition: width 0.3s;
        }
        
        .rewards-container {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
        }
        
        .reward-badge {
            width: 80px;
            height: 80px;
            border-radius: 50%;
            background-color: #ecf0f1;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
        }
        
        .reward-badge.earned {
            background-color: #3498db;
            color: white;
        }
        
        .upload-container {
            text-align: center;
            padding: 40px 20px;
            border: 2px dashed #ddd;
            border-radius: 8px;
            margin: 20px 0;
            background-color: #fafafa;
        }
        
        .upload-icon {
            font-size: 48px;
            color: #3498db;
            margin-bottom: 15px;
        }
        
        .upload-text {
            margin-bottom: 20px;
        }
        
        .upload-btn {
            background-color: #3498db;
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 4px;
            cursor: pointer;
            font-size: 16px;
            transition: background-color 0.3s;
        }
        
        .upload-btn:hover {
            background-color: #2980b9;
        }
        
        .users-list {
            margin-top: 20px;
        }
        
        .user-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px;
            border-bottom: 1px solid #eee;
        }
        
        .user-name {
            font-weight: bold;
        }
        
        .user-actions button {
            background-color: #3498db;
            color: white;
            border: none;
            padding: 5px 10px;
            border-radius: 4px;
            cursor: pointer;
            margin-left: 5px;
        }
        
        .login-container {
            max-width: 400px;
            margin: 80px auto;
            background-color: white;
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
        }
        
        .login-title {
            text-align: center;
            margin-bottom: 30px;
            font-size: 24px;
            font-weight: bold;
        }
        
        .input-group {
            margin-bottom: 20px;
        }
        
        .input-label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
            font-size: 14px;
        }
        
        .input-field {
            width: 100%;
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 16px;
        }
        
        .login-btn {
            width: 100%;
            background-color: #3498db;
            color: white;
            border: none;
            padding: 12px;
            border-radius: 4px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            margin-top: 10px;
        }
        
        .login-btn:hover {
            background-color: #2980b9;
        }
        
        .footer {
            background-color: #f0f0f0;
            padding: 20px 0;
            margin-top: 40px;
            text-align: center;
            color: #666;
            font-size: 14px;
        }
        
        @media (max-width: 768px) {
            .dashboard-grid {
                grid-template-columns: 1fr;
            }
        }

        /* 추가 스타일: 버튼 및 알림 */
        .notification {
            position: fixed;
            top: 20px;
            left: 50%;
            transform: translateX(-50%);
            background: rgba(52, 152, 219, 0.9);
            padding: 10px 20px;
            border-radius: 4px;
            color: white;
            z-index: 1000;
            display: none;
        }

        /* 사진 미리보기 영역 */
        .preview-container {
            margin-top: 20px;
            display: none;
        }

        .preview-image {
            max-width: 100%;
            max-height: 300px;
            border-radius: 8px;
        }

        .action-buttons {
            display: flex;
            gap: 10px;
            margin-top: 15px;
        }

        .action-btn {
            flex: 1;
            padding: 8px;
            border-radius: 4px;
            cursor: pointer;
            border: none;
        }

        .submit-btn {
            background-color: #27ae60;
            color: white;
        }

        .cancel-btn {
            background-color: #e74c3c;
            color: white;
        }

        /* 드래그 앤 드롭 스타일 */
        .upload-container.dragover {
            border-color: #3498db;
            background-color: rgba(52, 152, 219, 0.1);
        }

        .user-photo {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background-color: #3498db;
            margin-right: 10px;
            display: flex;
            justify-content: center;
            align-items: center;
            color: white;
        }
    </style>
</head>
<body>
    <!-- 알림 영역 -->
    <div class="notification" id="notification"></div>

    <!-- 관리자 모드일 때 -->
    <div id="adminMode">
        <header>
            <div class="header-container">
                <div class="logo">💧 나이아드 관리자</div>
                <div class="user-section">
                    <div class="user-icon">A</div>
                    <span>관리자</span>
                </div>
            </div>
        </header>
        
        <main>
            <div class="tab-container">
                <div class="tabs">
                    <div class="tab active" data-tab="dashboard">대시보드</div>
                    <div class="tab" data-tab="photos">사진 승인</div>
                    <div class="tab" data-tab="users">사용자 관리</div>
                </div>
                
                <div class="tab-content active" id="dashboard">
                    <h2>시스템 현황</h2>
                    <div class="dashboard-grid">
                        <div class="card">
                            <div class="card-title">총 사용자 수</div>
                            <div class="water-usage">43명</div>
                            <div class="water-comparison positive">
                                <span>+5명</span> 지난 주 대비
                            </div>
                        </div>
                        
                        <div class="card">
                            <div class="card-title">총 절약된 물</div>
                            <div class="water-usage">2,158L</div>
                            <div class="water-comparison positive">
                                <span>+320L</span> 지난 주 대비
                            </div>
                        </div>
                        
                        <div class="card">
                            <div class="card-title">평균 절약률</div>
                            <div class="water-usage">22%</div>
                            <div class="water-comparison positive">
                                <span>+3%</span> 지난 주 대비
                            </div>
                        </div>
                        
                        <div class="card">
                            <div class="card-title">오늘 활동 사용자</div>
                            <div class="water-usage">18명</div>
                            <div class="water-comparison negative">
                                <span>-2명</span> 어제 대비
                            </div>
                        </div>
                    </div>
                    
                    <div class="card" style="margin-top: 20px;">
                        <div class="card-title">주간 물 절약량 추이</div>
                        <div class="chart-container">
                            <svg width="100%" height="100%" viewBox="0 0 400 200" xmlns="http://www.w3.org/2000/svg">
                                <!-- 배경 그리드 -->
                                <line x1="50" y1="0" x2="50" y2="160" stroke="#eee" stroke-width="1"/>
                                <line x1="100" y1="0" x2="100" y2="160" stroke="#eee" stroke-width="1"/>
                                <line x1="150" y1="0" x2="150" y2="160" stroke="#eee" stroke-width="1"/>
                                <line x1="200" y1="0" x2="200" y2="160" stroke="#eee" stroke-width="1"/>
                                <line x1="250" y1="0" x2="250" y2="160" stroke="#eee" stroke-width="1"/>
                                <line x1="300" y1="0" x2="300" y2="160" stroke="#eee" stroke-width="1"/>
                                <line x1="350" y1="0" x2="350" y2="160" stroke="#eee" stroke-width="1"/>
                                
                                <line x1="0" y1="0" x2="400" y2="0" stroke="#eee" stroke-width="1"/>
                                <line x1="0" y1="40" x2="400" y2="40" stroke="#eee" stroke-width="1"/>
                                <line x1="0" y1="80" x2="400" y2="80" stroke="#eee" stroke-width="1"/>
                                <line x1="0" y1="120" x2="400" y2="120" stroke="#eee" stroke-width="1"/>
                                <line x1="0" y1="160" x2="400" y2="160" stroke="#eee" stroke-width="1"/>
                                
                                <!-- x축 -->
                                <line x1="0" y1="160" x2="400" y2="160" stroke="#999" stroke-width="1"/>
                                
                                <!-- y축 -->
                                <line x1="0" y1="0" x2="0" y2="160" stroke="#999" stroke-width="1"/>
                                
                                <!-- 데이터 포인트 -->
                                <polyline
                                    fill="none"
                                    stroke="#3498db"
                                    stroke-width="2"
                                    points="
                                        0,120
                                        50,100
                                        100,130
                                        150,90
                                        200,70
                                        250,80
                                        300,60
                                        350,40
                                        400,50
                                    "
                                />
                                
                                <!-- 데이터 포인트 마커 -->
                                <circle cx="0" cy="120" r="4" fill="#3498db"/>
                                <circle cx="50" cy="100" r="4" fill="#3498db"/>
                                <circle cx="100" cy="130" r="4" fill="#3498db"/>
                                <circle cx="150" cy="90" r="4" fill="#3498db"/>
                                <circle cx="200" cy="70" r="4" fill="#3498db"/>
                                <circle cx="250" cy="80" r="4" fill="#3498db"/>
                                <circle cx="300" cy="60" r="4" fill="#3498db"/>
                                <circle cx="350" cy="40" r="4" fill="#3498db"/>
                                <circle cx="400" cy="50" r="4" fill="#3498db"/>
                                
                                <!-- x축 라벨 -->
                                <text x="0" y="180" font-size="12" text-anchor="middle">10/10</text>
                                <text x="50" y="180" font-size="12" text-anchor="middle">10/11</text>
                                <text x="100" y="180" font-size="12" text-anchor="middle">10/12</text>
                                <text x="150" y="180" font-size="12" text-anchor="middle">10/13</text>
                                <text x="200" y="180" font-size="12" text-anchor="middle">10/14</text>
                                <text x="250" y="180" font-size="12" text-anchor="middle">10/15</text>
                                <text x="300" y="180" font-size="12" text-anchor="middle">10/16</text>
                                <text x="350" y="180" font-size="12" text-anchor="middle">10/17</text>
                                <text x="400" y="180" font-size="12" text-anchor="middle">오늘</text>
                                
                                <!-- y축 라벨 -->
                                <text x="-5" y="0" font-size="12" text-anchor="end" dominant-baseline="middle">25L</text>
                                <text x="-5" y="40" font-size="12" text-anchor="end" dominant-baseline="middle">20L</text>
                                <text x="-5" y="80" font-size="12" text-anchor="end" dominant-baseline="middle">15L</text>
                                <text x="-5" y="120" font-size="12" text-anchor="end" dominant-baseline="middle">10L</text>
                                <text x="-5" y="160" font-size="12" text-anchor="end" dominant-baseline="middle">5L</text>
                            </svg>
                        </div>
                    </div>
                </div>
                
                <div class="tab-content" id="user-upload">
                    <h2>물절약 활동 인증</h2>
                    <p style="margin-bottom: 20px;">나이아드 시스템 설치 사진이나 물절약 활동을 인증해 보상을 받으세요.</p>
                    
                    <div class="upload-container" id="uploadZone">
                        <div class="upload-icon">📷</div>
                        <div class="upload-text">사진을 끌어다 놓거나 클릭하여 업로드하세요</div>
                        <input type="file" id="fileInput" style="display: none;" accept="image/*">
                        <button class="upload-btn" id="uploadBtn">사진 선택</button>
                    </div>
                    
                    <div class="preview-container" id="previewContainer">
                        <img class="preview-image" id="previewImage" src="" alt="미리보기">
                        <div class="input-group" style="margin-top: 15px;">
                            <label class="input-label" for="activityType">활동 유형</label>
                            <select class="input-field" id="activityType">
                                <option value="faucet">수도꼭지 사용 절약</option>
                                <option value="shower">샤워 물 절약</option>
                                <option value="device">절수 장치 설치</option>
                                <option value="repair">수도 누수 수리</option>
                                <option value="other">기타 절수 활동</option>
                            </select>
                        </div>
                        <div class="input-group">
                            <label class="input-label" for="activityDesc">활동 설명</label>
                            <textarea class="input-field" id="activityDesc" rows="3" placeholder="간단한 활동 설명을 입력하세요"></textarea>
                        </div>
                        <div class="action-buttons">
                            <button class="action-btn cancel-btn" id="cancelBtn">취소</button>
                            <button class="action-btn submit-btn" id="submitBtn">인증 제출</button>
                        </div>
                    </div>
                </div>
                
                <div class="tab-content" id="user-rewards">
                    <h2>나의 보상</h2>
                    <div class="dashboard-grid">
                        <div class="card">
                            <div class="card-title">보유 포인트</div>
                            <div class="water-usage">720점</div>
                            <div class="water-comparison">
                                <span>다음 배지까지 280점</span>
                            </div>
                            <div class="progress-container">
                                <div class="progress-label">
                                    <span>0점</span>
                                    <span>1000점</span>
                                </div>
                                <div class="progress-bar-outer">
                                    <div class="progress-bar-inner" style="width: 72%;"></div>
                                </div>
                            </div>
                        </div>
                        
                        <div class="card">
                            <div class="card-title">환경 기여도</div>
                            <div class="water-usage">78.3L</div>
                            <div class="water-comparison">
                                <span>CO₂ 39g 감축 효과</span>
                            </div>
                        </div>
                    </div>
                    
                    <div class="card" style="margin-top: 20px;">
                        <div class="card-title">획득한 배지</div>
                        <div class="rewards-container">
                            <div class="reward-badge earned">💧</div>
                            <div class="reward-badge earned">🌱</div>
                            <div class="reward-badge earned">🌿</div>
                            <div class="reward-badge">🌳</div>
                            <div class="reward-badge">🏆</div>
                            <div class="reward-badge">🌊</div>
                        </div>
                    </div>
                    
                    <div class="card" style="margin-top: 20px;">
                        <div class="card-title">최근 활동 내역</div>
                        <div class="users-list">
                            <div class="user-item">
                                <div>
                                    <div>샤워 물 절약</div>
                                    <div style="font-size: 14px; color: #666;">10/16 - 50포인트 획득</div>
                                </div>
                                <div><span style="color: #27ae60">승인됨</span></div>
                            </div>
                            <div class="user-item">
                                <div>
                                    <div>절수형 수도꼭지 설치</div>
                                    <div style="font-size: 14px; color: #666;">10/14 - 100포인트 획득</div>
                                </div>
                                <div><span style="color: #27ae60">승인됨</span></div>
                            </div>
                            <div class="user-item">
                                <div>
                                    <div>물 받아서 설거지</div>
                                    <div style="font-size: 14px; color: #666;">10/12 - 50포인트 획득</div>
                                </div>
                                <div><span style="color: #27ae60">승인됨</span></div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </main>
    </div>

    <!-- 로그인 화면 (처음에는 숨겨져 있음) -->
    <div id="loginScreen" style="display:none">
        <div class="login-container">
            <div class="login-title">나이아드 물절약 시스템</div>
            
            <div class="input-group">
                <label class="input-label" for="userType">로그인 유형</label>
                <select class="input-field" id="userType">
                    <option value="user">일반 사용자</option>
                    <option value="admin">관리자</option>
                </select>
            </div>
            
            <div class="input-group">
                <label class="input-label" for="email">이메일</label>
                <input type="email" id="email" class="input-field" placeholder="이메일 주소를 입력하세요">
            </div>
            
            <div class="input-group">
                <label class="input-label" for="password">비밀번호</label>
                <input type="password" id="password" class="input-field" placeholder="비밀번호를 입력하세요">
            </div>
            
            <button class="login-btn" id="loginBtn">로그인</button>
            
            <div style="margin-top: 20px; text-align: center;">
                <a href="#" style="color: #3498db; text-decoration: none; font-size: 14px;">계정 만들기</a>
                <span style="margin: 0 10px; color: #999;">|</span>
                <a href="#" style="color: #3498db; text-decoration: none; font-size: 14px;">비밀번호 찾기</a>
            </div>
        </div>
    </div>

    <div class="footer">
        <p>© 2025 나이아드 물절약 시스템 | 문의: info@naiad.kr</p>
    </div>

    <script>
        // 사용자 데이터
        const users = {
            "chung1wja@gmail.com": {
                password: "chung1wja@gmail.com",
                name: "정관리자",
                type: "admin",
                initial: "정"
            },
            "hong1wja@gmail.com": {
                password: "hong1wja@gmail.com",
                name: "홍길동",
                type: "user",
                initial: "홍",
                savedAmount: 18.5,
                weeklyAmount: 78.3,
                points: 720,
                streak: 7,
                badges: ["💧", "🌱", "🌿"],
                activities: [
                    {
                        type: "shower",
                        desc: "샤워 물 절약",
                        date: "10/16",
                        points: 50,
                        status: "승인됨"
                    },
                    {
                        type: "device",
                        desc: "절수형 수도꼭지 설치",
                        date: "10/14",
                        points: 100,
                        status: "승인됨"
                    },
                    {
                        type: "other",
                        desc: "물 받아서 설거지",
                        date: "10/12",
                        points: 50,
                        status: "승인됨"
                    }
                ]
            }
        };
        
        // 승인 대기 활동 데이터
        let pendingActivities = [
            {
                user: "김철수",
                email: "kim@example.com",
                desc: "세면대 물절약 실천",
                date: "10/16"
            },
            {
                user: "이영희",
                email: "lee@example.com",
                desc: "샤워시 물절약",
                date: "10/15"
            }
        ];
        
        // 현재 로그인한 사용자
        let currentUser = null;
        
        // 탭 전환 기능
        document.querySelectorAll('.tab').forEach(tab => {
            tab.addEventListener('click', function() {
                const tabId = this.getAttribute('data-tab');
                
                // 모든 탭 비활성화
                document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
                document.querySelectorAll('.tab-content').forEach(c => c.classList.remove('active'));
                
                // 선택된 탭 활성화
                this.classList.add('active');
                document.getElementById(tabId).classList.add('active');
            });
        });
        
        // 로그인 화면 전환 함수들
        const switchToUserMode = (user) => {
            document.getElementById('adminMode').style.display = 'none';
            document.getElementById('userMode').style.display = 'block';
            document.getElementById('loginScreen').style.display = 'none';
            
            // 사용자 정보 업데이트
            document.querySelector('#userMode .user-icon').textContent = user.initial;
            document.querySelector('#userMode .user-section span').textContent = user.name;
            
            // 사용자 데이터 표시
            document.querySelector('#user-dashboard .water-usage').textContent = user.savedAmount + 'L';
            document.querySelectorAll('#user-dashboard .water-usage')[1].textContent = user.weeklyAmount + 'L';
            document.querySelectorAll('#user-dashboard .water-usage')[2].textContent = user.points + '점';
            document.querySelectorAll('#user-dashboard .water-usage')[3].textContent = user.streak + '일';
            
            // 포인트 업데이트
            document.querySelector('#user-rewards .water-usage').textContent = user.points + '점';
            
            // 배지 표시
            const badgeContainer = document.querySelector('.rewards-container');
            badgeContainer.innerHTML = '';
            
            // 획득한 배지
            user.badges.forEach(badge => {
                const badgeElement = document.createElement('div');
                badgeElement.className = 'reward-badge earned';
                badgeElement.textContent = badge;
                badgeContainer.appendChild(badgeElement);
            });
            
            // 미획득 배지 (총 6개)
            const totalBadges = 6;
            for (let i = 0; i < totalBadges - user.badges.length; i++) {
                const badgeElement = document.createElement('div');
                badgeElement.className = 'reward-badge';
                badgeElement.textContent = ['🌳', '🏆', '🌊'][i];
                badgeContainer.appendChild(badgeElement);
            }
            
            // 활동 내역 표시
            const activityList = document.querySelector('#user-rewards .users-list');
            activityList.innerHTML = '';
            
            user.activities.forEach(activity => {
                const item = document.createElement('div');
                item.className = 'user-item';
                item.innerHTML = `
                    <div>
                        <div>${activity.desc}</div>
                        <div style="font-size: 14px; color: #666;">${activity.date} - ${activity.points}포인트 획득</div>
                    </div>
                    <div><span style="color: #27ae60">${activity.status}</span></div>
                `;
                activityList.appendChild(item);
            });
            
            showNotification('환영합니다, ' + user.name + '님!');
        };
        
        const switchToAdminMode = (user) => {
            document.getElementById('adminMode').style.display = 'block';
            document.getElementById('userMode').style.display = 'none';
            document.getElementById('loginScreen').style.display = 'none';
            
            // 관리자 정보 업데이트
            document.querySelector('#adminMode .user-icon').textContent = user.initial;
            document.querySelector('#adminMode .user-section span').textContent = user.name;
            
            // 대기 중인 활동 표시
            updatePendingActivities();
            
            showNotification('관리자 모드로 로그인되었습니다.');
        };
        
        const switchToLoginScreen = () => {
            document.getElementById('adminMode').style.display = 'none';
            document.getElementById('userMode').style.display = 'none';
            document.getElementById('loginScreen').style.display = 'block';
            
            // 로그인 폼 초기화
            document.getElementById('email').value = '';
            document.getElementById('password').value = '';
        };
        
        // 관리자 모드: 대기 중인 활동 업데이트
        function updatePendingActivities() {
            const photosList = document.querySelector('#photos .users-list');
            photosList.innerHTML = '';
            
            // 사용자가 방금 업로드한 활동이 있으면 맨 위에 표시
            if (pendingActivities.length > 0) {
                pendingActivities.forEach((activity, index) => {
                    const item = document.createElement('div');
                    item.className = 'user-item';
                    item.innerHTML = `
                        <div style="display: flex; align-items: center;">
                            <div class="user-photo">📷</div>
                            <div>
                                <div class="user-name">${activity.user}</div>
                                <div style="font-size: 14px; color: #666;">${activity.desc} - ${activity.date}</div>
                            </div>
                        </div>
                        <div class="user-actions">
                            <button style="background-color: #27ae60;" onclick="approveActivity(${index})">승인</button>
                            <button style="background-color: #e74c3c;" onclick="rejectActivity(${index})">거부</button>
                            <button onclick="viewActivity(${index})">보기</button>
                        </div>
                    `;
                    photosList.appendChild(item);
                });
            }
        }
        
        // 활동 승인
        window.approveActivity = function(index) {
            const activity = pendingActivities[index];
            showNotification(`${activity.user}님의 활동이 승인되었습니다.`);
            
            // 알림 이메일 메시지 (실제로는 메일 발송 코드 필요)
            console.log(`${activity.email}님에게 활동 승인 알림 이메일 발송 완료`);
            
            // 목록에서 제거
            pendingActivities.splice(index, 1);
            updatePendingActivities();
        };
        
        // 활동 거부
        window.rejectActivity = function(index) {
            const activity = pendingActivities[index];
            showNotification(`${activity.user}님의 활동이 거부되었습니다.`);
            
            // 알림 이메일 메시지 (실제로는 메일 발송 코드 필요)
            console.log(`${activity.email}님에게 활동 거부 알림 이메일 발송 완료`);
            
            // 목록에서 제거
            pendingActivities.splice(index, 1);
            updatePendingActivities();
        };
        
        // 활동 상세 보기
        window.viewActivity = function(index) {
            const activity = pendingActivities[index];
            alert(`${activity.user}님의 활동: ${activity.desc}\n날짜: ${activity.date}`);
        };
        
        // 로그인 버튼 클릭 이벤트
        document.getElementById('loginBtn').addEventListener('click', function() {
            const email = document.getElementById('email').value.trim();
            const password = document.getElementById('password').value;
            
            if (!email || !password) {
                showNotification('이메일과 비밀번호를 입력해주세요.', 'warning');
                return;
            }
            
            const user = users[email];
            
            if (user && user.password === password) {
                currentUser = user;
                
                if (user.type === 'admin') {
                    switchToAdminMode(user);
                } else {
                    switchToUserMode(user);
                }
            } else {
                showNotification('이메일 또는 비밀번호가 올바르지 않습니다.', 'error');
            }
        });
        
        // 회원가입 링크 이벤트
        document.querySelector('.login-container a:first-of-type').addEventListener('click', function(e) {
            e.preventDefault();
            showRegisterForm();
        });
        
        // 회원가입 폼 표시
        function showRegisterForm() {
            document.getElementById('loginScreen').innerHTML = `
                <div class="login-container">
                    <div class="login-title">회원가입</div>
                    
                    <div class="input-group">
                        <label class="input-label" for="regName">이름</label>
                        <input type="text" id="regName" class="input-field" placeholder="이름을 입력하세요">
                    </div>
                    
                    <div class="input-group">
                        <label class="input-label" for="regEmail">이메일</label>
                        <input type="email" id="regEmail" class="input-field" placeholder="이메일 주소를 입력하세요">
                    </div>
                    
                    <div class="input-group">
                        <label class="input-label" for="regPassword">비밀번호</label>
                        <input type="password" id="regPassword" class="input-field" placeholder="비밀번호를 입력하세요">
                    </div>
                    
                    <div class="input-group">
                        <label class="input-label" for="regPasswordConfirm">비밀번호 확인</label>
                        <input type="password" id="regPasswordConfirm" class="input-field" placeholder="비밀번호를 다시 입력하세요">
                    </div>
                    
                    <button class="login-btn" id="registerBtn">회원가입</button>
                    
                    <div style="margin-top: 20px; text-align: center;">
                        <a href="#" id="backToLoginBtn" style="color: #3498db; text-decoration: none; font-size: 14px;">로그인 화면으로 돌아가기</a>
                    </div>
                </div>
            `;
            
            // 회원가입 버튼 이벤트
            document.getElementById('registerBtn').addEventListener('click', function() {
                const name = document.getElementById('regName').value.trim();
                const email = document.getElementById('regEmail').value.trim();
                const password = document.getElementById('regPassword').value;
                const passwordConfirm = document.getElementById('regPasswordConfirm').value;
                
                if (!name || !email || !password || !passwordConfirm) {
                    showNotification('모든 필드를 입력해주세요.', 'warning');
                    return;
                }
                
                if (password !== passwordConfirm) {
                    showNotification('비밀번호가 일치하지 않습니다.', 'warning');
                    return;
                }
                
                if (users[email]) {
                    showNotification('이미 사용 중인 이메일입니다.', 'warning');
                    return;
                }
                
                // 가입 완료 (실제로는 서버에 데이터 전송)
                users[email] = {
                    password: password,
                    name: name,
                    type: 'user',
                    initial: name.charAt(0),
                    savedAmount: 0,
                    weeklyAmount: 0,
                    points: 0,
                    streak: 0,
                    badges: [],
                    activities: []
                };
                
                showNotification('회원가입이 완료되었습니다. 로그인해주세요.');
                
                // 로그인 화면으로 돌아가기
                switchToLoginScreen();
            });
            
            // 로그인 화면으로 돌아가기 링크
            document.getElementById('backToLoginBtn').addEventListener('click', function(e) {
                e.preventDefault();
                switchToLoginScreen();
            });
        }
        
        // 알림 표시 함수
        function showNotification(message, type = 'info') {
            const notification = document.getElementById('notification');
            notification.textContent = message;
            notification.className = 'notification';
            
            if (type === 'warning') {
                notification.classList.add('warning');
            } else if (type === 'error') {
                notification.classList.add('error');
            }
            
            notification.style.display = 'block';
            
            setTimeout(() => {
                notification.style.display = 'none';
            }, 3000);
        }
        
        // 파일 업로드 기능
        const uploadBtn = document.getElementById('uploadBtn');
        const fileInput = document.getElementById('fileInput');
        const uploadZone = document.getElementById('uploadZone');
        const previewContainer = document.getElementById('previewContainer');
        const previewImage = document.getElementById('previewImage');
        const cancelBtn = document.getElementById('cancelBtn');
        const submitBtn = document.getElementById('submitBtn');
        
        uploadBtn.addEventListener('click', () => {
            fileInput.click();
        });
        
        fileInput.addEventListener('change', handleFileSelect);
        
        function handleFileSelect(e) {
            const file = e.target.files[0];
            if (!file) return;
            
            const reader = new FileReader();
            reader.onload = function(e) {
                previewImage.src = e.target.result;
                uploadZone.style.display = 'none';
                previewContainer.style.display = 'block';
            };
            reader.readAsDataURL(file);
        }
        
        // 드래그 앤 드롭 기능
        ['dragenter', 'dragover', 'dragleave', 'drop'].forEach(eventName => {
            uploadZone.addEventListener(eventName, preventDefaults, false);
        });
        
        function preventDefaults(e) {
            e.preventDefault();
            e.stopPropagation();
        }
        
        ['dragenter', 'dragover'].forEach(eventName => {
            uploadZone.addEventListener(eventName, highlight, false);
        });
        
        ['dragleave', 'drop'].forEach(eventName => {
            uploadZone.addEventListener(eventName, unhighlight, false);
        });
        
        function highlight() {
            uploadZone.classList.add('dragover');
        }
        
        function unhighlight() {
            uploadZone.classList.remove('dragover');
        }
        
        uploadZone.addEventListener('drop', handleDrop, false);
        
        function handleDrop(e) {
            const dt = e.dataTransfer;
            const file = dt.files[0];
            
            const reader = new FileReader();
            reader.onload = function(e) {
                previewImage.src = e.target.result;
                uploadZone.style.display = 'none';
                previewContainer.style.display = 'block';
            };
            reader.readAsDataURL(file);
        }
        
        // 취소 버튼
        cancelBtn.addEventListener('click', () => {
            previewContainer.style.display = 'none';
            uploadZone.style.display = 'block';
            fileInput.value = '';
        });
        
        // 제출 버튼
        submitBtn.addEventListener('click', () => {
            const activityType = document.getElementById('activityType').value;
            const activityDesc = document.getElementById('activityDesc').value;
            
            if (!activityDesc.trim()) {
                showNotification('활동 설명을 입력해주세요.', 'warning');
                return;
            }
            
            if (!currentUser) {
                showNotification('로그인이 필요합니다.', 'warning');
                return;
            }
            
            // 새 활동 추가 (실제로는 서버에 데이터 전송)
            const today = new Date();
            const dateStr = `${today.getMonth() + 1}/${today.getDate()}`;
            
            // 대기 중인 활동에 추가
            pendingActivities.unshift({
                user: currentUser.name,
                email: "chung1wja@gmail.com", // 관리자에게 알림이 가도록 설정
                desc: activityDesc,
                date: dateStr
            });
            
            showNotification('활동 인증이 제출되었습니다. 관리자 승인 후 포인트가 지급됩니다.');
            
            // 폼 초기화
            previewContainer.style.display = 'none';
            uploadZone.style.display = 'block';
            fileInput.value = '';
            document.getElementById('activityDesc').value = '';
        });
        
        // 로그아웃 기능
        function setupLogout() {
            // 관리자 모드 헤더의 사용자 섹션에 로그아웃 옵션 추가
            const adminUserSection = document.querySelector('#adminMode .user-section');
            adminUserSection.style.cursor = 'pointer';
            adminUserSection.title = '클릭하여 로그아웃';
            adminUserSection.addEventListener('click', logout);
            
            // 사용자 모드 헤더의 사용자 섹션에 로그아웃 옵션 추가
            const userUserSection = document.querySelector('#userMode .user-section');
            userUserSection.style.cursor = 'pointer';
            userUserSection.title = '클릭하여 로그아웃';
            userUserSection.addEventListener('click', logout);
        }
        
        function logout() {
            currentUser = null;
            switchToLoginScreen();
            showNotification('로그아웃되었습니다.');
        }
        
        // 초기화 (로그인 화면부터 시작)
        window.onload = function() {
            switchToLoginScreen();
            setupLogout();
        };
    </script>
</body>
</html> x="200" y="180" font-size="12" text-anchor="middle">10/14</text>
                                <text x="250" y="180" font-size="12" text-anchor="middle">10/15</text>
                                <text x="300" y="180" font-size="12" text-anchor="middle">10/16</text>
                                <text x="350" y="180" font-size="12" text-anchor="middle">10/17</text>
                                <text x="400" y="180" font-size="12" text-anchor="middle">오늘</text>
                                
                                <!-- y축 라벨 -->
                                <text x="-5" y="0" font-size="12" text-anchor="end" dominant-baseline="middle">400L</text>
                                <text x="-5" y="40" font-size="12" text-anchor="end" dominant-baseline="middle">300L</text>
                                <text x="-5" y="80" font-size="12" text-anchor="end" dominant-baseline="middle">200L</text>
                                <text x="-5" y="120" font-size="12" text-anchor="end" dominant-baseline="middle">100L</text>
                                <text x="-5" y="160" font-size="12" text-anchor="end" dominant-baseline="middle">0L</text>
                            </svg>
                        </div>
                    </div>
                </div>
                
                <div class="tab-content" id="photos">
                    <h2>사진 승인 관리</h2>
                    <div class="users-list">
                        <div class="user-item">
                            <div style="display: flex; align-items: center;">
                                <div class="user-photo">📷</div>
                                <div>
                                    <div class="user-name">홍길동</div>
                                    <div style="font-size: 14px; color: #666;">수전 세면대 교체 - 10/16</div>
                                </div>
                            </div>
                            <div class="user-actions">
                                <button style="background-color: #27ae60;">승인</button>
                                <button style="background-color: #e74c3c;">거부</button>
                                <button>보기</button>
                            </div>
                        </div>
                        <div class="user-item">
                            <div style="display: flex; align-items: center;">
                                <div class="user-photo">📷</div>
                                <div>
                                    <div class="user-name">김철수</div>
                                    <div style="font-size: 14px; color: #666;">세면대 물절약 실천 - 10/16</div>
                                </div>
                            </div>
                            <div class="user-actions">
                                <button style="background-color: #27ae60;">승인</button>
                                <button style="background-color: #e74c3c;">거부</button>
                                <button>보기</button>
                            </div>
                        </div>
                        <div class="user-item">
                            <div style="display: flex; align-items: center;">
                                <div class="user-photo">📷</div>
                                <div>
                                    <div class="user-name">이영희</div>
                                    <div style="font-size: 14px; color: #666;">샤워시 물절약 - 10/15</div>
                                </div>
                            </div>
                            <div class="user-actions">
                                <button style="background-color: #27ae60;">승인</button>
                                <button style="background-color: #e74c3c;">거부</button>
                                <button>보기</button>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="tab-content" id="users">
                    <h2>사용자 관리</h2>
                    <div class="users-list">
                        <div class="user-item">
                            <div style="display: flex; align-items: center;">
                                <div class="user-icon">홍</div>
                                <div>
                                    <div class="user-name">홍길동</div>
                                    <div style="font-size: 14px; color: #666;">hong@example.com</div>
                                </div>
                            </div>
                            <div class="user-actions">
                                <button>상세</button>
                                <button style="background-color: #e74c3c;">정지</button>
                            </div>
                        </div>
                        <div class="user-item">
                            <div style="display: flex; align-items: center;">
                                <div class="user-icon">김</div>
                                <div>
                                    <div class="user-name">김철수</div>
                                    <div style="font-size: 14px; color: #666;">kim@example.com</div>
                                </div>
                            </div>
                            <div class="user-actions">
                                <button>상세</button>
                                <button style="background-color: #e74c3c;">정지</button>
                            </div>
                        </div>
                        <div class="user-item">
                            <div style="display: flex; align-items: center;">
                                <div class="user-icon">이</div>
                                <div>
                                    <div class="user-name">이영희</div>
                                    <div style="font-size: 14px; color: #666;">lee@example.com</div>
                                </div>
                            </div>
                            <div class="user-actions">
                                <button>상세</button>
                                <button style="background-color: #e74c3c;">정지</button>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </main>
    </div>

    <!-- 사용자 모드일 때 -->
    <div id="userMode" style="display:none">
        <header>
            <div class="header-container">
                <div class="logo">💧 나이아드 시스템</div>
                <div class="user-section">
                    <div class="user-icon">홍</div>
                    <span>홍길동</span>
                </div>
            </div>
        </header>
        
        <main>
            <div class="tab-container">
                <div class="tabs">
                    <div class="tab active" data-tab="user-dashboard">내 현황</div>
                    <div class="tab" data-tab="user-upload">활동 인증</div>
                    <div class="tab" data-tab="user-rewards">보상</div>
                </div>
                
                <div class="tab-content active" id="user-dashboard">
                    <h2>물 사용 현황</h2>
                    <div class="dashboard-grid">
                        <div class="card">
                            <div class="card-title">오늘의 절약량</div>
                            <div class="water-usage">18.5L</div>
                            <div class="water-comparison positive">
                                <span>목표의 74%</span> 달성
                            </div>
                            <div class="progress-container">
                                <div class="progress-label">
                                    <span>0L</span>
                                    <span>목표: 25L</span>
                                </div>
                                <div class="progress-bar-outer">
                                    <div class="progress-bar-inner" style="width: 74%;"></div>
                                </div>
                            </div>
                        </div>
                        
                        <div class="card">
                            <div class="card-title">이번 주 누적</div>
                            <div class="water-usage">78.3L</div>
                            <div class="water-comparison positive">
                                <span>+12.4L</span> 지난 주 대비
                            </div>
                        </div>
                        
                        <div class="card">
                            <div class="card-title">물 절약 점수</div>
                            <div class="water-usage">720점</div>
                            <div class="water-comparison">
                                <span>상위 27%</span> 랭킹
                            </div>
                        </div>
                        
                        <div class="card">
                            <div class="card-title">연속 달성일</div>
                            <div class="water-usage">7일</div>
                            <div class="water-comparison positive">
                                <span>+3일</span> 최고 기록
                            </div>
                        </div>
                    </div>
                    
                    <div class="card" style="margin-top: 20px;">
                        <div class="card-title">나의 물 절약 추이</div>
                        <div class="chart-container">
                            <!-- 동일한 차트 SVG -->
                            <svg width="100%" height="100%" viewBox="0 0 400 200" xmlns="http://www.w3.org/2000/svg">
                                <!-- 배경 그리드 -->
                                <line x1="50" y1="0" x2="50" y2="160" stroke="#eee" stroke-width="1"/>
                                <line x1="100" y1="0" x2="100" y2="160" stroke="#eee" stroke-width="1"/>
                                <line x1="150" y1="0" x2="150" y2="160" stroke="#eee" stroke-width="1"/>
                                <line x1="200" y1="0" x2="200" y2="160" stroke="#eee" stroke-width="1"/>
                                <line x1="250" y1="0" x2="250" y2="160" stroke="#eee" stroke-width="1"/>
                                <line x1="300" y1="0" x2="300" y2="160" stroke="#eee" stroke-width="1"/>
                                <line x1="350" y1="0" x2="350" y2="160" stroke="#eee" stroke-width="1"/>
                                
                                <line x1="0" y1="0" x2="400" y2="0" stroke="#eee" stroke-width="1"/>
                                <line x1="0" y1="40" x2="400" y2="40" stroke="#eee" stroke-width="1"/>
                                <line x1="0" y1="80" x2="400" y2="80" stroke="#eee" stroke-width="1"/>
                                <line x1="0" y1="120" x2="400" y2="120" stroke="#eee" stroke-width="1"/>
                                <line x1="0" y1="160" x2="400" y2="160" stroke="#eee" stroke-width="1"/>
                                
                                <!-- x축 -->
                                <line x1="0" y1="160" x2="400" y2="160" stroke="#999" stroke-width="1"/>
                                
                                <!-- y축 -->
                                <line x1="0" y1="0" x2="0" y2="160" stroke="#999" stroke-width="1"/>
                                
                                <!-- 데이터 포인트 -->
                                <polyline
                                    fill="none"
                                    stroke="#3498db"
                                    stroke-width="2"
                                    points="
                                        0,100
                                        50,90
                                        100,110
                                        150,80
                                        200,60
                                        250,70
                                        300,50
                                        350,30
                                        400,40
                                    "
                                />
                                
                                <!-- 데이터 포인트 마커 -->
                                <circle cx="0" cy="100" r="4" fill="#3498db"/>
                                <circle cx="50" cy="90" r="4" fill="#3498db"/>
                                <circle cx="100" cy="110" r="4" fill="#3498db"/>
                                <circle cx="150" cy="80" r="4" fill="#3498db"/>
                                <circle cx="200" cy="60" r="4" fill="#3498db"/>
                                <circle cx="250" cy="70" r="4" fill="#3498db"/>
                                <circle cx="300" cy="50" r="4" fill="#3498db"/>
                                <circle cx="350" cy="30" r="4" fill="#3498db"/>
                                <circle cx="400" cy="40" r="4" fill="#3498db"/>
                                
                                <!-- x축 라벨 -->
                                <text x="0" y="180" font-size="12" text-anchor="middle">10/10</text>
                                <text x="50" y="180" font-size="12" text-anchor="middle">10/11</text>
                                <text x="100" y="180" font-size="12" text-anchor="middle">10/12</text>
                                <text x="150" y="180" font-size="12" text-anchor="middle">10/13</text>
                                <text

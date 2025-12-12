<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>羽毛球费用分摊系统</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdn.jsdelivr.net/npm/font-awesome@4.7.0/css/font-awesome.min.css" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#3b82f6',
                        secondary: '#10b981',
                        accent: '#f59e0b',
                        neutral: '#6b7280',
                        'neutral-light': '#f3f4f6',
                        'neutral-dark': '#374151',
                    },
                    fontFamily: {
                        sans: ['Inter', 'system-ui', 'sans-serif'],
                    },
                    boxShadow: {
                        'card': '0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06)',
                        'card-hover': '0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05)',
                    }
                }
            }
        }
    </script>
    <style type="text/tailwindcss">
        @layer utilities {
            .glass-effect {
                background: rgba(255, 255, 255, 0.25);
                backdrop-filter: blur(10px);
                border: 1px solid rgba(255, 255, 255, 0.18);
            }
            .text-shadow {
                text-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
            }
            .transition-all-300 {
                transition: all 0.3s ease;
            }
            .table-hover-effect tr:hover {
                background-color: rgba(59, 130, 246, 0.05);
            }
            .animate-fade-in {
                animation: fadeIn 0.5s ease-in-out;
            }
            @keyframes fadeIn {
                from { opacity: 0; transform: translateY(10px); }
                to { opacity: 1; transform: translateY(0); }
            }
            .animate-slide-in {
                animation: slideIn 0.3s ease-out;
            }
            @keyframes slideIn {
                from { transform: translateX(-20px); opacity: 0; }
                to { transform: translateX(0); opacity: 1; }
            }
            .progress-bar {
                transition: width 0.5s ease-in-out;
            }
        }
    </style>
</head>
<body class="bg-gradient-to-br from-blue-50 to-indigo-100 min-h-screen font-sans">
    <div class="container mx-auto px-4 py-8 max-w-6xl">
        <!-- 头部信息 -->
        <header class="text-center mb-8 animate-fade-in">
            <h1 class="text-4xl md:text-5xl font-bold text-primary text-shadow mb-2">羽毛球费用分摊系统</h1>
            <p class="text-neutral text-lg">智能记录，公平分摊，轻松管理</p>
        </header>

        <!-- 总览卡片 -->
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
            <div class="bg-white rounded-xl shadow-card p-6 transition-all-300 hover:shadow-card-hover animate-fade-in" style="animation-delay: 0.1s;">
                <div class="flex items-center justify-between mb-4">
                    <h3 class="text-lg font-semibold text-neutral-dark">总储值金额</h3>
                    <i class="fa fa-credit-card text-primary text-xl"></i>
                </div>
                <p class="text-3xl font-bold text-primary">¥1,100</p>
                <p class="text-sm text-neutral mt-2">含优惠 ¥100</p>
            </div>
            
            <div class="bg-white rounded-xl shadow-card p-6 transition-all-300 hover:shadow-card-hover animate-fade-in" style="animation-delay: 0.2s;">
                <div class="flex items-center justify-between mb-4">
                    <h3 class="text-lg font-semibold text-neutral-dark">剩余金额</h3>
                    <i class="fa fa-money text-secondary text-xl"></i>
                </div>
                <p id="remaining-amount" class="text-3xl font-bold text-secondary">¥1,100</p>
                <div class="mt-4 bg-neutral-light rounded-full h-2.5">
                    <div id="amount-progress" class="bg-secondary h-2.5 rounded-full progress-bar" style="width: 100%"></div>
                </div>
            </div>
            
            <div class="bg-white rounded-xl shadow-card p-6 transition-all-300 hover:shadow-card-hover animate-fade-in" style="animation-delay: 0.3s;">
                <div class="flex items-center justify-between mb-4">
                    <h3 class="text-lg font-semibold text-neutral-dark">已使用金额</h3>
                    <i class="fa fa-shopping-cart text-accent text-xl"></i>
                </div>
                <p id="used-amount" class="text-3xl font-bold text-accent">¥0</p>
                <p class="text-sm text-neutral mt-2">共 <span id="total-sessions">0</span> 次使用</p>
            </div>
        </div>

        <!-- 主要内容区域 -->
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
            <!-- 左侧：使用记录 -->
            <div class="lg:col-span-2">
                <div class="bg-white rounded-xl shadow-card p-6 mb-6 animate-fade-in" style="animation-delay: 0.4s;">
                    <div class="flex items-center justify-between mb-6">
                        <h2 class="text-2xl font-bold text-neutral-dark">使用记录</h2>
                        <button id="add-record-btn" class="bg-primary hover:bg-blue-600 text-white px-4 py-2 rounded-lg transition-all-300 flex items-center">
                            <i class="fa fa-plus mr-2"></i> 添加记录
                        </button>
                    </div>
                    
                    <div class="overflow-x-auto">
                        <table class="w-full min-w-[600px] table-hover-effect">
                            <thead>
                                <tr class="border-b border-neutral-light">
                                    <th class="py-3 px-4 text-left text-sm font-semibold text-neutral-dark">日期</th>
                                    <th class="py-3 px-4 text-left text-sm font-semibold text-neutral-dark">时间段</th>
                                    <th class="py-3 px-4 text-left text-sm font-semibold text-neutral-dark">价格</th>
                                    <th class="py-3 px-4 text-left text-sm font-semibold text-neutral-dark">使用人</th>
                                    <th class="py-3 px-4 text-left text-sm font-semibold text-neutral-dark">操作</th>
                                </tr>
                            </thead>
                            <tbody id="usage-records">
                                <!-- 记录将通过JavaScript动态添加 -->
                                <tr class="border-b border-neutral-light">
                                    <td colspan="5" class="py-8 text-center text-neutral">暂无使用记录</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>

                <!-- 费用明细 -->
                <div class="bg-white rounded-xl shadow-card p-6 animate-fade-in" style="animation-delay: 0.5s;">
                    <h2 class="text-2xl font-bold text-neutral-dark mb-6">费用明细</h2>
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-6">
                        <div class="bg-neutral-light rounded-lg p-4 text-center">
                            <p class="text-sm text-neutral mb-1">55元/小时</p>
                            <p class="text-xl font-bold text-primary"><span id="count-55">0</span> 次</p>
                            <p class="text-sm text-neutral mt-1">总计: ¥<span id="total-55">0</span></p>
                        </div>
                        <div class="bg-neutral-light rounded-lg p-4 text-center">
                            <p class="text-sm text-neutral mb-1">45元/小时</p>
                            <p class="text-xl font-bold text-primary"><span id="count-45">0</span> 次</p>
                            <p class="text-sm text-neutral mt-1">总计: ¥<span id="total-45">0</span></p>
                        </div>
                        <div class="bg-neutral-light rounded-lg p-4 text-center">
                            <p class="text-sm text-neutral mb-1">35元/小时</p>
                            <p class="text-xl font-bold text-primary"><span id="count-35">0</span> 次</p>
                            <p class="text-sm text-neutral mt-1">总计: ¥<span id="total-35">0</span></p>
                        </div>
                    </div>
                </div>
            </div>

            <!-- 右侧：个人分摊 -->
            <div class="lg:col-span-1">
                <div class="bg-white rounded-xl shadow-card p-6 mb-6 animate-fade-in" style="animation-delay: 0.6s;">
                    <h2 class="text-2xl font-bold text-neutral-dark mb-6">个人使用情况</h2>
                    <div id="personal-stats" class="space-y-4">
                        <!-- 个人统计将通过JavaScript动态添加 -->
                    </div>
                </div>

                <!-- 分摊结果 -->
                <div id="sharing-result" class="bg-white rounded-xl shadow-card p-6 hidden animate-fade-in" style="animation-delay: 0.7s;">
                    <div class="flex items-center justify-between mb-6">
                        <h2 class="text-2xl font-bold text-neutral-dark">分摊结果</h2>
                        <span class="bg-red-100 text-red-600 px-3 py-1 rounded-full text-sm font-semibold">费用已用完</span>
                    </div>
                    <div id="sharing-details" class="space-y-4">
                        <!-- 分摊结果将通过JavaScript动态添加 -->
                    </div>
                    <div class="mt-6 pt-6 border-t border-neutral-light">
                        <div class="flex justify-between items-center">
                            <span class="text-lg font-semibold text-neutral-dark">总需分摊:</span>
                            <span class="text-2xl font-bold text-primary">¥1,100</span>
                        </div>
                        <div class="flex justify-between items-center mt-2">
                            <span class="text-lg font-semibold text-neutral-dark">已支付:</span>
                            <span class="text-2xl font-bold text-green-600">-¥1,000</span>
                        </div>
                        <div class="flex justify-between items-center mt-4 text-lg font-semibold">
                            <span class="text-neutral-dark">还需支付:</span>
                            <span class="text-red-600">¥<span id="additional-payment">100</span></span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- 添加记录模态框 -->
    <div id="add-record-modal" class="fixed inset-0 bg-black bg-opacity-50 hidden items-center justify-center z-50">
        <div class="bg-white rounded-xl p-8 max-w-md w-full mx-4 animate-slide-in">
            <div class="flex items-center justify-between mb-6">
                <h3 class="text-2xl font-bold text-neutral-dark">添加使用记录</h3>
                <button id="close-modal-btn" class="text-neutral hover:text-neutral-dark">
                    <i class="fa fa-times text-xl"></i>
                </button>
            </div>
            
            <form id="add-record-form" class="space-y-4">
                <div>
                    <label class="block text-sm font-medium text-neutral-dark mb-1">日期</label>
                    <input type="date" id="record-date" class="w-full px-4 py-2 border border-neutral-light rounded-lg focus:ring-2 focus:ring-primary focus:border-transparent" required>
                </div>
                
                <div>
                    <label class="block text-sm font-medium text-neutral-dark mb-1">时间段</label>
                    <select id="record-time" class="w-full px-4 py-2 border border-neutral-light rounded-lg focus:ring-2 focus:ring-primary focus:border-transparent" required>
                        <option value="">请选择时间段</option>
                        <option value="09:00-10:00">09:00-10:00</option>
                        <option value="10:00-11:00">10:00-11:00</option>
                        <option value="11:00-12:00">11:00-12:00</option>
                        <option value="14:00-15:00">14:00-15:00</option>
                        <option value="15:00-16:00">15:00-16:00</option>
                        <option value="16:00-17:00">16:00-17:00</option>
                        <option value="17:00-18:00">17:00-18:00</option>
                        <option value="18:00-19:00">18:00-19:00</option>
                        <option value="19:00-20:00">19:00-20:00</option>
                        <option value="20:00-21:00">20:00-21:00</option>
                        <option value="21:00-22:00">21:00-22:00</option>
                    </select>
                </div>
                
                <div>
                    <label class="block text-sm font-medium text-neutral-dark mb-1">价格</label>
                    <select id="record-price" class="w-full px-4 py-2 border border-neutral-light rounded-lg focus:ring-2 focus:ring-primary focus:border-transparent" required>
                        <option value="55">55元/小时</option>
                        <option value="45">45元/小时</option>
                        <option value="35">35元/小时</option>
                    </select>
                </div>
                
                <div>
                    <label class="block text-sm font-medium text-neutral-dark mb-1">使用人</label>
                    <div class="grid grid-cols-2 gap-2">
                        <label class="flex items-center p-2 border border-neutral-light rounded-lg cursor-pointer hover:bg-neutral-light">
                            <input type="checkbox" class="user-checkbox mr-2" value="柏广鹏">
                            <span>柏广鹏</span>
                        </label>
                        <label class="flex items-center p-2 border border-neutral-light rounded-lg cursor-pointer hover:bg-neutral-light">
                            <input type="checkbox" class="user-checkbox mr-2" value="陈智悦">
                            <span>陈智悦</span>
                        </label>
                        <label class="flex items-center p-2 border border-neutral-light rounded-lg cursor-pointer hover:bg-neutral-light">
                            <input type="checkbox" class="user-checkbox mr-2" value="李佳琳">
                            <span>李佳琳</span>
                        </label>
                        <label class="flex items-center p-2 border border-neutral-light rounded-lg cursor-pointer hover:bg-neutral-light">
                            <input type="checkbox" class="user-checkbox mr-2" value="匡雪倩">
                            <span>匡雪倩</span>
                        </label>
                        <label class="flex items-center p-2 border border-neutral-light rounded-lg cursor-pointer hover:bg-neutral-light">
                            <input type="checkbox" class="user-checkbox mr-2" value="段恒怡">
                            <span>段恒怡</span>
                        </label>
                        <label class="flex items-center p-2 border border-neutral-light rounded-lg cursor-pointer hover:bg-neutral-light">
                            <input type="checkbox" class="user-checkbox mr-2" value="王浩宇">
                            <span>王浩宇</span>
                        </label>
                    </div>
                </div>
                
                <div class="flex justify-end space-x-3 pt-4">
                    <button type="button" id="cancel-add-btn" class="px-4 py-2 border border-neutral-light rounded-lg text-neutral-dark hover:bg-neutral-light transition-all-300">
                        取消
                    </button>
                    <button type="submit" class="px-4 py-2 bg-primary hover:bg-blue-600 text-white rounded-lg transition-all-300">
                        添加记录
                    </button>
                </div>
            </form>
        </div>
    </div>

    <script>
        // 全局变量
        let records = [];
        let users = ['柏广鹏', '陈智悦', '李佳琳', '匡雪倩', '段恒怡', '王浩宇'];
        let totalAmount = 1100;
        let usedAmount = 0;
        let priceCounts = {55: 0, 45: 0, 35: 0};
        let priceTotals = {55: 0, 45: 0, 35: 0};
        let userUsage = {};
        
        // 初始化用户使用情况
        users.forEach(user => {
            userUsage[user] = {
                sessions: 0,
                amount: 0,
                sharing: 0
            };
        });

        // DOM 元素
        const remainingAmountEl = document.getElementById('remaining-amount');
        const usedAmountEl = document.getElementById('used-amount');
        const totalSessionsEl = document.getElementById('total-sessions');
        const amountProgressEl = document.getElementById('amount-progress');
        const usageRecordsEl = document.getElementById('usage-records');
        const personalStatsEl = document.getElementById('personal-stats');
        const sharingResultEl = document.getElementById('sharing-result');
        const sharingDetailsEl = document.getElementById('sharing-details');
        const additionalPaymentEl = document.getElementById('additional-payment');
        const addRecordBtn = document.getElementById('add-record-btn');
        const addRecordModal = document.getElementById('add-record-modal');
        const closeModalBtn = document.getElementById('close-modal-btn');
        const cancelAddBtn = document.getElementById('cancel-add-btn');
        const addRecordForm = document.getElementById('add-record-form');

        // 统计元素
        const count55El = document.getElementById('count-55');
        const count45El = document.getElementById('count-45');
        const count35El = document.getElementById('count-35');
        const total55El = document.getElementById('total-55');
        const total45El = document.getElementById('total-45');
        const total35El = document.getElementById('total-35');

        // 设置默认日期为今天
        document.getElementById('record-date').valueAsDate = new Date();

        // 事件监听器
        addRecordBtn.addEventListener('click', () => {
            addRecordModal.classList.remove('hidden');
            addRecordModal.classList.add('flex');
        });

        closeModalBtn.addEventListener('click', closeModal);
        cancelAddBtn.addEventListener('click', closeModal);

        addRecordModal.addEventListener('click', (e) => {
            if (e.target === addRecordModal) {
                closeModal();
            }
        });

        addRecordForm.addEventListener('submit', (e) => {
            e.preventDefault();
            addRecord();
        });

        // 关闭模态框
        function closeModal() {
            addRecordModal.classList.add('hidden');
            addRecordModal.classList.remove('flex');
            addRecordForm.reset();
            document.getElementById('record-date').valueAsDate = new Date();
        }

        // 添加记录
        function addRecord() {
            const date = document.getElementById('record-date').value;
            const time = document.getElementById('record-time').value;
            const price = parseInt(document.getElementById('record-price').value);
            const selectedUsers = Array.from(document.querySelectorAll('.user-checkbox:checked')).map(cb => cb.value);

            if (!date || !time || !price || selectedUsers.length === 0) {
                alert('请填写完整信息');
                return;
            }

            // 检查余额是否足够
            if (usedAmount + price > totalAmount) {
                alert('余额不足！剩余金额：¥' + (totalAmount - usedAmount));
                return;
            }

            // 创建记录
            const record = {
                id: Date.now(),
                date,
                time,
                price,
                users: selectedUsers,
                amountPerUser: Math.round((price / selectedUsers.length) * 100) / 100
            };

            records.push(record);
            usedAmount += price;
            
            // 更新价格统计
            priceCounts[price]++;
            priceTotals[price] += price;

            // 更新用户使用情况
            selectedUsers.forEach(user => {
                userUsage[user].sessions++;
                userUsage[user].amount += record.amountPerUser;
            });

            updateUI();
            closeModal();

            // 检查是否用完
            if (usedAmount >= totalAmount) {
                calculateSharing();
            }
        }

        // 删除记录
        function deleteRecord(recordId) {
            const recordIndex = records.findIndex(r => r.id === recordId);
            if (recordIndex === -1) return;

            const record = records[recordIndex];
            
            // 恢复数据
            usedAmount -= record.price;
            priceCounts[record.price]--;
            priceTotals[record.price] -= record.price;

            // 更新用户使用情况
            record.users.forEach(user => {
                userUsage[user].sessions--;
                userUsage[user].amount -= record.amountPerUser;
            });

            // 移除记录
            records.splice(recordIndex, 1);

            // 重置分摊结果
            if (sharingResultEl.classList.contains('animate-fade-in')) {
                sharingResultEl.classList.remove('animate-fade-in');
                void sharingResultEl.offsetWidth; // 触发重排
            }
            sharingResultEl.classList.add('hidden');

            updateUI();
        }

        // 计算分摊
        function calculateSharing() {
            // 计算每个人的分摊金额
            users.forEach(user => {
                userUsage[user].sharing = Math.round((userUsage[user].amount / usedAmount) * totalAmount * 100) / 100;
            });

            // 显示分摊结果
            sharingResultEl.classList.remove('hidden');
            setTimeout(() => {
                sharingResultEl.classList.add('animate-fade-in');
            }, 10);

            updateSharingUI();
        }

        // 更新分摊UI
        function updateSharingUI() {
            sharingDetailsEl.innerHTML = '';
            
            // 按分摊金额排序
            const sortedUsers = [...users].sort((a, b) => userUsage[b].sharing - userUsage[a].sharing);
            
            sortedUsers.forEach(user => {
                const userEl = document.createElement('div');
                userEl.className = 'flex justify-between items-center p-3 bg-neutral-light rounded-lg';
                userEl.innerHTML = `
                    <div class="flex items-center">
                        <div class="w-8 h-8 bg-primary text-white rounded-full flex items-center justify-center mr-3">
                            ${user.charAt(0)}
                        </div>
                        <span class="font-medium">${user}</span>
                    </div>
                    <div class="text-right">
                        <div class="text-lg font-bold text-primary">¥${userUsage[user].sharing.toFixed(2)}</div>
                        <div class="text-xs text-neutral">使用 ${userUsage[user].sessions} 次</div>
                    </div>
                `;
                sharingDetailsEl.appendChild(userEl);
            });

            // 计算额外需要支付的金额
            const additionalPayment = totalAmount - 1000;
            additionalPaymentEl.textContent = additionalPayment.toFixed(2);
        }

        // 更新UI
        function updateUI() {
            // 更新总览
            remainingAmountEl.textContent = `¥${(totalAmount - usedAmount).toFixed(2)}`;
            usedAmountEl.textContent = `¥${usedAmount.toFixed(2)}`;
            totalSessionsEl.textContent = records.length;
            
            // 更新进度条
            const progress = (usedAmount / totalAmount) * 100;
            amountProgressEl.style.width = `${Math.min(progress, 100)}%`;
            
            // 根据剩余金额改变颜色
            if (totalAmount - usedAmount < 100) {
                amountProgressEl.classList.remove('bg-secondary');
                amountProgressEl.classList.add('bg-red-500');
                remainingAmountEl.classList.remove('text-secondary');
                remainingAmountEl.classList.add('text-red-500');
            } else if (totalAmount - usedAmount < 300) {
                amountProgressEl.classList.remove('bg-secondary', 'bg-red-500');
                amountProgressEl.classList.add('bg-yellow-500');
                remainingAmountEl.classList.remove('text-secondary', 'text-red-500');
                remainingAmountEl.classList.add('text-yellow-500');
            } else {
                amountProgressEl.classList.remove('bg-yellow-500', 'bg-red-500');
                amountProgressEl.classList.add('bg-secondary');
                remainingAmountEl.classList.remove('text-yellow-500', 'text-red-500');
                remainingAmountEl.classList.add('text-secondary');
            }

            // 更新使用记录表格
            updateRecordsTable();
            
            // 更新个人统计
            updatePersonalStats();
            
            // 更新价格统计
            updatePriceStats();
        }

        // 更新使用记录表格
        function updateRecordsTable() {
            if (records.length === 0) {
                usageRecordsEl.innerHTML = `
                    <tr class="border-b border-neutral-light">
                        <td colspan="5" class="py-8 text-center text-neutral">暂无使用记录</td>
                    </tr>
                `;
                return;
            }

            usageRecordsEl.innerHTML = '';
            
            // 按日期倒序排列
            const sortedRecords = [...records].sort((a, b) => new Date(b.date) - new Date(a.date));
            
            sortedRecords.forEach((record, index) => {
                const row = document.createElement('tr');
                row.className = 'border-b border-neutral-light animate-fade-in';
                row.style.animationDelay = `${index * 0.1}s`;
                
                row.innerHTML = `
                    <td class="py-4 px-4">${formatDate(record.date)}</td>
                    <td class="py-4 px-4">${record.time}</td>
                    <td class="py-4 px-4 font-semibold">¥${record.price}</td>
                    <td class="py-4 px-4">
                        <div class="flex flex-wrap gap-1">
                            ${record.users.map(user => `
                                <span class="bg-blue-100 text-blue-600 px-2 py-1 rounded-full text-xs">
                                    ${user}
                                </span>
                            `).join('')}
                        </div>
                        <div class="text-xs text-neutral mt-1">
                            每人 ¥${record.amountPerUser.toFixed(2)}
                        </div>
                    </td>
                    <td class="py-4 px-4">
                        <button onclick="deleteRecord(${record.id})" 
                                class="text-red-500 hover:text-red-700 transition-all-300">
                            <i class="fa fa-trash"></i>
                        </button>
                    </td>
                `;
                
                usageRecordsEl.appendChild(row);
            });
        }

        // 更新个人统计
        function updatePersonalStats() {
            personalStatsEl.innerHTML = '';
            
            users.forEach(user => {
                const userEl = document.createElement('div');
                userEl.className = 'bg-neutral-light rounded-lg p-4 transition-all-300 hover:bg-blue-50';
                
                userEl.innerHTML = `
                    <div class="flex items-center justify-between mb-2">
                        <div class="flex items-center">
                            <div class="w-8 h-8 bg-primary text-white rounded-full flex items-center justify-center mr-3">
                                ${user.charAt(2)}
                            </div>
                            <span class="font-medium">${user}</span>
                        </div>
                        <span class="text-sm text-neutral">${userUsage[user].sessions} 次</span>
                    </div>
                    <div class="flex justify-between items-end">
                        <div>
                            <div class="text-xs text-neutral mb-1">已使用</div>
                            <div class="text-lg font-bold text-accent">¥${userUsage[user].amount.toFixed(2)}</div>
                        </div>
                        <div class="text-right">
                            <div class="text-xs text-neutral mb-1">占比</div>
                            <div class="text-lg font-bold text-primary">
                                ${records.length > 0 ? Math.round((userUsage[user].amount / usedAmount) * 100) : 0}%
                            </div>
                        </div>
                    </div>
                `;
                
                personalStatsEl.appendChild(userEl);
            });
        }

        // 更新价格统计
        function updatePriceStats() {
            count55El.textContent = priceCounts[55];
            count45El.textContent = priceCounts[45];
            count35El.textContent = priceCounts[35];
            
            total55El.textContent = priceTotals[55].toFixed(2);
            total45El.textContent = priceTotals[45].toFixed(2);
            total35El.textContent = priceTotals[35].toFixed(2);
        }

        // 格式化日期
        function formatDate(dateString) {
            const date = new Date(dateString);
            return `${date.getMonth() + 1}月${date.getDate()}日`;
        }

        // 初始化UI
        updateUI();

        // 添加一些示例数据（可选）
        function addSampleData() {
            const sampleRecords = [
                { date: '2024-01-15', time: '16:00-17:00', price: 55, users: ['用户1', '用户2', '用户3'] },
                { date: '2024-01-16', time: '19:00-20:00', price: 45, users: ['用户4', '用户5'] },
                { date: '2024-01-18', time: '10:00-11:00', price: 35, users: ['用户1', '用户6'] }
            ];

            sampleRecords.forEach(recordData => {
                const record = {
                    id: Date.now() + Math.random(),
                    date: recordData.date,
                    time: recordData.time,
                    price: recordData.price,
                    users: recordData.users,
                    amountPerUser: Math.round((recordData.price / recordData.users.length) * 100) / 100
                };

                records.push(record);
                usedAmount += record.price;
                
                priceCounts[record.price]++;
                priceTotals[record.price] += record.price;

                record.users.forEach(user => {
                    userUsage[user].sessions++;
                    userUsage[user].amount += record.amountPerUser;
                });
            });

            updateUI();
        }

        // 取消注释下面的行可以添加示例数据
        // addSampleData();
    </script>
</body>
</html>

Welcome to the Shared-centralized-bookkeeping wiki!
 <!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>公元爱赛尔 (Gōngyuán Æthelred) 白皮书信息图</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@300;400;500;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Noto Sans SC', sans-serif;
            background-color: #F0F4F8; 
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
            height: 300px;
            max-height: 400px;
        }
        @media (min-width: 768px) {
            .chart-container {
                height: 350px;
            }
        }
        .gradient-text {
            background: linear-gradient(90deg, #1D4ED8, #3B82F6);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .pillar-card {
            background-color: #FFFFFF;
            border-radius: 0.75rem;
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
            padding: 1.5rem;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            height: 100%;
            display: flex;
            flex-direction: column;
        }
        .pillar-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
        }
        .flow-step {
            display: flex;
            align-items: center;
            margin-bottom: 1rem;
        }
        .flow-step-icon {
            width: 2.5rem;
            height: 2.5rem;
            border-radius: 9999px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #FFFFFF;
            font-weight: 700;
            margin-right: 1rem;
            flex-shrink: 0;
        }
        .flow-arrow {
            text-align: center;
            font-size: 1.5rem;
            line-height: 1;
            color: #9CA3AF;
            margin: 0.5rem 0;
        }
        .timeline-item {
            position: relative;
            padding-bottom: 2.5rem;
            padding-left: 2.5rem;
            border-left: 2px solid #3B82F6;
        }
        .timeline-dot {
            position: absolute;
            left: -0.7rem;
            top: 0;
            width: 1.25rem;
            height: 1.25rem;
            border-radius: 9999px;
            background-color: #1D4ED8;
            border: 4px solid #F0F4F8;
        }
    </style>
</head>
<body class="text-gray-700">

    <div class="container mx-auto p-4 md:p-8 max-w-7xl">

        <header class="text-center mb-16">
            <h1 class="text-4xl md:text-6xl font-bold mb-4 gradient-text">公元爱赛尔 (Gōngyuán Æthelred)</h1>
            <p class="text-lg md:text-xl text-gray-600 max-w-3xl mx-auto">一份关于终结稀缺与构建共鸣实在的宣言：可视化解读</p>
        </header>

        <section class="mb-20">
            <div class="bg-white rounded-lg shadow-md p-6 md:p-8 text-center">
                <h2 class="text-2xl md:text-3xl font-bold text-gray-800 mb-4">一场永恒的战争：两条道路的选择</h2>
                <p class="text-base md:text-lg text-gray-600 mb-6">世界历史是封闭与开放、集中与分散的持续斗争。公元爱赛尔旨在为“开放与光明”一方，提供决定性的武器。</p>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                    <div class="border-2 border-red-300 bg-red-50 p-6 rounded-lg">
                        <h3 class="text-xl font-bold text-red-700 mb-2">黑暗之路：暴力与控制</h3>
                        <p class="text-red-600">通过建立壁垒和强制力维持秩序，代价是自由的窒息、创新的枯萎和最终的崩溃。</p>
                    </div>
                    <div class="border-2 border-blue-300 bg-blue-50 p-6 rounded-lg">
                        <h3 class="text-xl font-bold text-blue-700 mb-2">光明之路：开放与精英管理</h3>
                        <p class="text-blue-600">相信最好的思想和行动者在公开透明的竞争与合作中脱颖而出，提升人类集体福祉。</p>
                    </div>
                </div>
            </div>
        </section>

        <section class="mb-20">
            <h2 class="text-2xl md:text-3xl font-bold text-center mb-8 text-gray-800">当前困境：旧范式与新混乱</h2>
            <p class="text-center text-gray-600 mb-12 max-w-3xl mx-auto">无论是中心化权威还是P2P区块链，都面临着无法克服的局限性，导致效率低下和权力滥用。公元系统提出了第三条道路：“共有中心”。</p>
            <div class="bg-white rounded-lg shadow-md p-6 md:p-8">
                <div class="chart-container mx-auto">
                    <canvas id="paradigmComparisonChart"></canvas>
                </div>
                <p class="text-center text-sm text-gray-500 mt-4">图表展示了中心化权威与P2P区块链在关键维度上的对比。两者都未能实现理想的平衡，而“共有中心”旨在结合二者优势，规避其劣势。</p>
            </div>
        </section>
        
        <section class="mb-20 text-center">
            <h2 class="text-2xl md:text-3xl font-bold text-gray-800 mb-4">核心突破：“公元”不是货币，而是价值尺度</h2>
            <p class="text-lg text-gray-600 max-w-3xl mx-auto">这是理解公元爱赛尔的关键。我们不创造基于稀缺的交换媒介，而是创造一个普适的、客观记录价值创造行为的“尺子”。</p>
        </section>

        <section class="mb-20">
            <h2 class="text-2xl md:text-3xl font-bold text-center mb-12 text-gray-800">三大支柱：构建共鸣实在的基石</h2>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">

                <div class="pillar-card">
                    <h3 class="text-xl font-bold text-blue-800 mb-4">支柱一：N式电子中心簿记</h3>
                    <p class="text-gray-600 mb-6 flex-grow">通过“事务突触”与“共鸣验证”，将价值的产生与分配“事务化”，从根本上废除“印钞权”。</p>
                    <div class="flow-step">
                        <div class="flow-step-icon bg-blue-500">1</div>
                        <p class="font-semibold">封装N方原子事务</p>
                    </div>
                    <div class="flow-arrow">↓</div>
                    <div class="flow-step">
                        <div class="flow-step-icon bg-blue-600">2</div>
                        <p class="font-semibold">逻辑锁定 (多方签名)</p>
                    </div>
                    <div class="flow-arrow">↓</div>
                    <div class="flow-step">
                        <div class="flow-step-icon bg-blue-700">3</div>
                        <p class="font-semibold">事务激活，达成共鸣共识</p>
                    </div>
                </div>

                <div class="pillar-card">
                    <h3 class="text-xl font-bold text-blue-800 mb-4">支柱二：生命周期信誉</h3>
                    <p class="text-gray-600 mb-6 flex-grow">通过“渐进式身份锚定”，构建动态可量化的社会资本，实现“信任内生于行为”。</p>
                    <div class="space-y-4">
                        <div class="bg-blue-100 p-4 rounded-lg text-center">
                            <p class="font-bold text-blue-800">L3: 生物锚定</p>
                            <p class="text-sm text-blue-700">唯一性与不可伪造性</p>
                        </div>
                        <div class="bg-blue-200 p-4 rounded-lg text-center">
                            <p class="font-bold text-blue-800">L2: 凭证锚定</p>
                            <p class="text-sm text-blue-700">专业信誉验证</p>
                        </div>
                        <div class="bg-blue-300 p-4 rounded-lg text-center">
                            <p class="font-bold text-blue-800">L1: 社交锚定</p>
                            <p class="text-sm text-blue-700">初始身份与基本信誉</p>
                        </div>
                    </div>
                </div>

                <div class="pillar-card">
                    <h3 class="text-xl font-bold text-blue-800 mb-4">支柱三：监护民主制</h3>
                    <p class="text-gray-600 mb-6 flex-grow">为“共有中心”设计的治理框架，确保权力属于所有贡献者，目标是“监护”而非“统治”。</p>
                     <div class="space-y-4">
                        <div class="flex items-center p-4 bg-blue-50 rounded-lg">
                            <span class="text-2xl mr-4">🔄</span>
                            <div>
                                <h4 class="font-semibold text-blue-900">流体民主</h4>
                                <p class="text-sm text-blue-800">决策权灵活授权与回收</p>
                            </div>
                        </div>
                        <div class="flex items-center p-4 bg-blue-50 rounded-lg">
                            <span class="text-2xl mr-4">🛡️</span>
                            <div>
                                <h4 class="font-semibold text-blue-900">监护理事会</h4>
                                <p class="text-sm text-blue-800">精英贡献者监督，防范权力滥用</p>
                            </div>
                        </div>
                    </div>
                </div>

            </div>
        </section>
        
        <section class="mb-20">
            <h2 class="text-2xl md:text-3xl font-bold text-center mb-12 text-gray-800">创世之路：从实践到共鸣</h2>
            <div class="max-w-2xl mx-auto">
                <div class="timeline-item">
                    <div class="timeline-dot"></div>
                    <h3 class="text-xl font-bold text-blue-800 mb-1">阶段一：星火 (Spark)</h3>
                    <p class="text-gray-600">核心协议开源，与全球伙伴进行测试与合作，验证协议的稳健性与兼容性。</p>
                </div>
                <div class="timeline-item">
                    <div class="timeline-dot"></div>
                    <h3 class="text-xl font-bold text-blue-800 mb-1">阶段二：引力 (Gravity)</h3>
                    <p class="text-gray-600">启动公共测试网，通过“创世贡献计划”激励早期建设者，吸引力量汇聚。</p>
                </div>
                <div class="timeline-item border-l-transparent">
                    <div class="timeline-dot"></div>
                    <h3 class="text-xl font-bold text-blue-800 mb-1">阶段三：共鸣 (Resonance)</h3>
                    <p class="text-gray-600">主网正式上线，成为完全开放、自我演进的全球性公共基础设施，开启富足丰饶的时代。</p>
                </div>
            </div>
        </section>
        
        <footer class="text-center pt-10 border-t border-gray-300">
            <h3 class="text-xl md:text-2xl font-bold text-gray-800 mb-4">我们的信念</h3>
            <div class="flex flex-col md:flex-row justify-center items-center space-y-4 md:space-y-0 md:space-x-8 text-lg text-blue-700 font-semibold">
                <span>价值基于贡献</span>
                <span class="hidden md:inline"> • </span>
                <span>信任内生于行为</span>
                <span class="hidden md:inline"> • </span>
                <span>协作近乎零成本</span>
            </div>
            <p class="mt-8 text-gray-500">我们邀请所有思想者、建设者和梦想家加入我们，共同开启一个属于所有人的光明时代。</p>
        </footer>

    </div>

    <script>
        function wrapLabels(label, maxLength) {
            if (typeof label !== 'string' || label.length <= maxLength) {
                return label;
            }
            const words = label.split(' ');
            const lines = [];
            let currentLine = '';
            for (const word of words) {
                if ((currentLine + word).length > maxLength) {
                    lines.push(currentLine.trim());
                    currentLine = '';
                }
                currentLine += word + ' ';
            }
            lines.push(currentLine.trim());
            return lines.filter(line => line.length > 0);
        }

        const tooltipTitleCallback = function(tooltipItems) {
            const item = tooltipItems[0];
            let label = item.chart.data.labels[item.dataIndex];
            if (Array.isArray(label)) {
                return label.join(' ');
            } else {
                return label;
            }
        };

        const originalLabels = ['中心化权威', 'P2P区块链 (虚假曙光)'];
        const wrappedLabels = originalLabels.map(label => wrapLabels(label, 16));

        const ctx = document.getElementById('paradigmComparisonChart').getContext('2d');
        const paradigmComparisonChart = new Chart(ctx, {
            type: 'bar',
            data: {
                labels: wrappedLabels,
                datasets: [{
                    label: '运行成本',
                    data: [85, 95],
                    backgroundColor: '#EF4444',
                    borderColor: '#DC2626',
                    borderWidth: 1
                }, {
                    label: '治理效率',
                    data: [90, 20],
                    backgroundColor: '#3B82F6',
                    borderColor: '#2563EB',
                    borderWidth: 1
                }, {
                    label: '权力中心化程度',
                    data: [100, 80],
                    backgroundColor: '#F97316',
                    borderColor: '#EA580C',
                    borderWidth: 1
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                indexAxis: 'y',
                scales: {
                    x: {
                        stacked: false,
                        beginAtZero: true,
                        max: 100,
                        ticks: {
                            callback: function(value) {
                                return value + '%'
                            }
                        }
                    },
                    y: {
                        stacked: false
                    }
                },
                plugins: {
                    title: {
                        display: true,
                        text: '现有经济范式对比 (概念性)',
                        font: {
                            size: 16
                        },
                        padding: {
                            top: 10,
                            bottom: 20
                        }
                    },
                    tooltip: {
                        callbacks: {
                            title: tooltipTitleCallback
                        }
                    }
                }
            }
        });
    </script>
</body>
</html>

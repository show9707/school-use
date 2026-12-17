# school-use
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>台灣公文 AI 自動生成系統</title>
    <!-- 引入 Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- 引入 Google Fonts: Noto Sans TC (現代介面) 與 Noto Serif TC (公文正式標楷/明體感) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;600;700&family=Noto+Serif+TC:wght@400;600;700&display=swap" rel="stylesheet">
    <!-- 引入 html2canvas 與 jsPDF (直接前端生成 A4 PDF 下載) -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Noto Sans TC"', '"Microsoft JhengHei"', 'sans-serif'],
                        doc: ['"Times New Roman"', '"DFKai-SB"', '"BiauKai"', '"Noto Serif TC"', 'serif'],
                    },
                    colors: {
                        brand: {
                            50: '#f0f4f8',
                            100: '#d9e2ec',
                            500: '#334e68',
                            600: '#243b53',
                            700: '#102a43',
                            800: '#0a1c2e',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #f3f4f6;
            color: #1f2937;
        }

        /* 依臺灣《政府文書格式參考規範》設定 A4 直式、楷書 + Times New Roman、純黑字體 */
        .doc-paper {
            font-family: "Times New Roman", "DFKai-SB", "BiauKai", "標楷體", "Noto Serif TC", serif;
            background-color: #ffffff;
            color: #000000;
            width: 100%;
            max-width: 210mm;
            min-height: 297mm;
            padding: 18mm 20mm 16mm 22mm;
            margin: 0 auto;
            position: relative;
            box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.08), 0 8px 10px -6px rgba(0, 0, 0, 0.04);
        }

        /* 預覽專用左側裝訂線 (距左緣 1.5cm)，匯出 PDF 時自動隱藏 */
        .binding-line {
            position: absolute;
            top: 15mm;
            bottom: 15mm;
            left: 12mm;
            border-left: 1px dashed #9ca3af;
            display: flex;
            flex-direction: column;
            justify-content: space-around;
            align-items: center;
            pointer-events: none;
        }
        .binding-line span {
            writing-mode: vertical-rl;
            font-size: 9pt;
            color: #6b7280;
            background: #ffffff;
            padding: 2px 0;
            letter-spacing: 0.2em;
        }

        /* 正式公文字級與緊湊行距（確保單頁 A4 完整呈現） */
        .doc-title-20 {
            font-size: 20pt;
            line-height: 30pt;
            letter-spacing: 0.08em;
        }
        .doc-body-16 {
            font-size: 16pt;
            line-height: 24pt;
        }
        .doc-meta-12 {
            font-size: 12pt;
            line-height: 16pt;
        }
        .doc-archive-10 {
            font-size: 10pt;
            line-height: 12pt;
        }

        /* 機關條戳樣式（比照範本藍色長條戳） */
        .org-stamp {
            display: inline-block;
            color: #1d4ed8;
            font-family: "DFKai-SB", "BiauKai", "標楷體", "Noto Serif TC", serif;
            font-size: 26pt;
            font-weight: 700;
            letter-spacing: 0.2em;
            line-height: 1.1;
            transform: scaleY(0.88);
            text-shadow: 0 0 1px rgba(29, 78, 216, 0.35);
            user-select: none;
        }

        .custom-scrollbar::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        .custom-scrollbar::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 3px;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }

        @keyframes pulse-glow {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.5; }
        }
        .ai-loading {
            animation: pulse-glow 1.2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col font-sans">

    <!-- 頂部導覽列 -->
    <header class="bg-brand-700 text-white shadow-md sticky top-0 z-30">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3.5 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
            <div class="flex items-center space-x-3">
                <div class="bg-white/10 p-2 rounded-lg">
                    <svg class="w-6 h-6 text-blue-200" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"></path>
                    </svg>
                </div>
                <div>
                    <h1 class="text-lg sm:text-xl font-bold tracking-wide">台灣公文 AI 自動生成系統</h1>
                    <p class="text-xs text-blue-200">依《政府文書格式參考規範》• 大學行政與社團專用</p>
                </div>
            </div>
            <div class="flex items-center space-x-2 text-xs bg-brand-800/60 px-3 py-1.5 rounded-full border border-white/10 w-fit">
                <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
                <span>純前端離線運作 • 資料不外流</span>
            </div>
        </div>
    </header>

    <!-- 主內容區 -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6">

        <!-- 功能分頁切換 -->
        <div class="flex flex-wrap gap-2 mb-5">
            <button id="tabBtnGenerate" onclick="switchTab('generate')"
                class="px-4 py-2 text-sm font-semibold rounded-lg bg-brand-600 text-white shadow-sm transition-all flex items-center gap-2">
                <span>AI 自動生成公文</span>
            </button>
            <button id="tabBtnAudit" onclick="switchTab('audit')"
                class="px-4 py-2 text-sm font-semibold rounded-lg bg-white text-gray-700 border border-gray-200 hover:bg-gray-50 transition-all flex items-center gap-2">
                <span>手動公文 AI 健檢與修改建議</span>
            </button>
        </div>

        <!-- ==================== 分頁一：AI 自動生成公文 ==================== -->
        <div id="tabGenerate">
            <!-- 快速範例帶入區 -->
            <section class="bg-white rounded-xl shadow-sm border border-gray-200 p-4 mb-6">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
                    <h2 class="text-sm font-semibold text-gray-700 flex items-center gap-1.5">
                        <svg class="w-4 h-4 text-brand-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path>
                        </svg>
                        快速帶入公文範例（點擊立即填入並生成預覽）
                    </h2>
                    <span class="text-xs text-gray-500">支援一鍵切換四種標準公文格式</span>
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-2.5">
                    <button onclick="loadPreset('parallel_letter')" class="text-left p-2.5 rounded-lg border border-gray-200 hover:border-brand-500 hover:bg-brand-50 transition-all group">
                        <div class="flex items-center justify-between mb-1">
                            <span class="text-xs font-semibold px-2 py-0.5 rounded bg-blue-100 text-blue-800">平行文 • 函</span>
                            <span class="text-gray-400 group-hover:text-brand-600 text-xs">帶入 →</span>
                        </div>
                        <p class="text-xs text-gray-600 font-medium truncate">跨單位 AI 與資安講座協辦</p>
                    </button>

                    <button onclick="loadPreset('internal_memo')" class="text-left p-2.5 rounded-lg border border-gray-200 hover:border-brand-500 hover:bg-brand-50 transition-all group">
                        <div class="flex items-center justify-between mb-1">
                            <span class="text-xs font-semibold px-2 py-0.5 rounded bg-amber-100 text-amber-800">內部簽呈</span>
                            <span class="text-gray-400 group-hover:text-brand-600 text-xs">帶入 →</span>
                        </div>
                        <p class="text-xs text-gray-600 font-medium truncate">活動經費請購與場地借用</p>
                    </button>

                    <button onclick="loadPreset('meeting_notice')" class="text-left p-2.5 rounded-lg border border-gray-200 hover:border-brand-500 hover:bg-brand-50 transition-all group">
                        <div class="flex items-center justify-between mb-1">
                            <span class="text-xs font-semibold px-2 py-0.5 rounded bg-emerald-100 text-emerald-800">開會通知單</span>
                            <span class="text-gray-400 group-hover:text-brand-600 text-xs">帶入 →</span>
                        </div>
                        <p class="text-xs text-gray-600 font-medium truncate">系學會期末檢討會議通知</p>
                    </button>

                    <button onclick="loadPreset('upward_letter')" class="text-left p-2.5 rounded-lg border border-gray-200 hover:border-brand-500 hover:bg-brand-50 transition-all group">
                        <div class="flex items-center justify-between mb-1">
                            <span class="text-xs font-semibold px-2 py-0.5 rounded bg-purple-100 text-purple-800">上行文 • 函</span>
                            <span class="text-gray-400 group-hover:text-brand-600 text-xs">帶入 →</span>
                        </div>
                        <p class="text-xs text-gray-600 font-medium truncate">檢送計畫成果報告書陳核</p>
                    </button>
                </div>
            </section>

            <!-- 左右並排工作區 -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">

                <!-- 左側：公文輸入表單區 -->
                <section class="lg:col-span-5 bg-white rounded-xl shadow-sm border border-gray-200 p-5">
                    <div class="flex items-center justify-between pb-3 mb-4 border-b border-gray-100">
                        <h2 class="text-base font-bold text-gray-800 flex items-center gap-2">
                            <span class="w-1.5 h-5 bg-brand-600 rounded-full"></span>
                            公文條件與指令輸入
                        </h2>
                        <button onclick="clearForm()" class="text-xs text-gray-500 hover:text-red-600 transition-colors flex items-center gap-1 px-2 py-1 rounded hover:bg-red-50">
                            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"></path>
                            </svg>
                            清空重填
                        </button>
                    </div>

                    <form id="docForm" class="space-y-4" onsubmit="event.preventDefault(); generateDocument(true);">
                        <!-- 學校 / 機關名稱 -->
                        <div>
                            <label class="block text-xs font-semibold text-gray-700 mb-1">學校 / 機關名稱 <span class="text-red-500">*</span></label>
                            <input type="text" id="orgName" value="大葉大學" placeholder="例：大葉大學"
                                class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg focus:ring-2 focus:ring-brand-500 outline-none">
                        </div>

                        <!-- 文別 & 速別 & 密等 -->
                        <div class="grid grid-cols-3 gap-2.5">
                            <div>
                                <label class="block text-xs font-semibold text-gray-700 mb-1">公文文別</label>
                                <select id="docType" onchange="toggleMeetingFields(); renderDocContent();" class="w-full px-2.5 py-2 text-sm border border-gray-300 rounded-lg focus:ring-2 focus:ring-brand-500 outline-none bg-white">
                                    <option value="函">函</option>
                                    <option value="書函">書函</option>
                                    <option value="開會通知單">開會通知單</option>
                                    <option value="內部簽呈">內部簽呈</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-gray-700 mb-1">速別</label>
                                <select id="urgency" onchange="renderDocContent();" class="w-full px-2.5 py-2 text-sm border border-gray-300 rounded-lg focus:ring-2 focus:ring-brand-500 outline-none bg-white">
                                    <option value="普通件">普通件</option>
                                    <option value="速件">速件</option>
                                    <option value="最速件">最速件</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-gray-700 mb-1">密等</label>
                                <select id="classification" onchange="renderDocContent();" class="w-full px-2.5 py-2 text-sm border border-gray-300 rounded-lg focus:ring-2 focus:ring-brand-500 outline-none bg-white">
                                    <option value="">（無）</option>
                                    <option value="密">密</option>
                                    <option value="機密">機密</option>
                                </select>
                            </div>
                        </div>

                        <!-- 行文方向 & 受文者 -->
                        <div class="grid grid-cols-1 sm:grid-cols-12 gap-3">
                            <div class="sm:col-span-5">
                                <label class="block text-xs font-semibold text-gray-700 mb-1">行文方向</label>
                                <select id="direction" onchange="renderDocContent();" class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg focus:ring-2 focus:ring-brand-500 outline-none bg-white">
                                    <option value="parallel">平行文 (平級)</option>
                                    <option value="upward">上行文 (對上級)</option>
                                    <option value="downward">下行文 (對下級)</option>
                                </select>
                            </div>
                            <div class="sm:col-span-7">
                                <label class="block text-xs font-semibold text-gray-700 mb-1">受文者 <span class="text-red-500">*</span></label>
                                <input type="text" id="recipient" placeholder="例：本校各學系、學務處"
                                    class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg focus:ring-2 focus:ring-brand-500 outline-none">
                            </div>
                        </div>

                        <!-- 開會通知單專屬欄位 -->
                        <div id="meetingFields" class="hidden bg-emerald-50/60 border border-emerald-200 rounded-lg p-3 space-y-2.5">
                            <div class="text-xs font-bold text-emerald-800">開會通知單專屬欄位</div>
                            <div class="grid grid-cols-2 gap-2.5">
                                <div>
                                    <label class="block text-[11px] font-semibold text-gray-700 mb-0.5">開會時間</label>
                                    <input type="text" id="meetingTime" placeholder="例：115年12月24日 14:00"
                                        class="w-full px-2.5 py-1.5 text-xs border border-gray-300 rounded bg-white outline-none">
                                </div>
                                <div>
                                    <label class="block text-[11px] font-semibold text-gray-700 mb-0.5">開會地點</label>
                                    <input type="text" id="meetingLocation" placeholder="例：管理大樓 B01"
                                        class="w-full px-2.5 py-1.5 text-xs border border-gray-300 rounded bg-white outline-none">
                                </div>
                                <div>
                                    <label class="block text-[11px] font-semibold text-gray-700 mb-0.5">主持人</label>
                                    <input type="text" id="meetingHost" placeholder="例：系學會長 王大明"
                                        class="w-full px-2.5 py-1.5 text-xs border border-gray-300 rounded bg-white outline-none">
                                </div>
                                <div>
                                    <label class="block text-[11px] font-semibold text-gray-700 mb-0.5">聯絡人及電話</label>
                                    <input type="text" id="meetingContact" placeholder="例：陳秘書 分機1234"
                                        class="w-full px-2.5 py-1.5 text-xs border border-gray-300 rounded bg-white outline-none">
                                </div>
                            </div>
                        </div>

                        <!-- 承辦人 / 電話 -->
                        <div class="grid grid-cols-2 gap-3">
                            <div>
                                <label class="block text-xs font-semibold text-gray-700 mb-1">承辦單位 / 承辦人</label>
                                <input type="text" id="senderUnit" placeholder="例：資訊工程學系 陳小明"
                                    class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg focus:ring-2 focus:ring-brand-500 outline-none">
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-gray-700 mb-1">聯絡電話 / 分機</label>
                                <input type="text" id="phone" placeholder="例：04-8511888#1234"
                                    class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg focus:ring-2 focus:ring-brand-500 outline-none">
                            </div>
                        </div>

                        <!-- 傳真 / 電子信箱 -->
                        <div class="grid grid-cols-2 gap-3">
                            <div>
                                <label class="block text-xs font-semibold text-gray-700 mb-1">傳真 (選填)</label>
                                <input type="text" id="fax" placeholder="例：04-8511889"
                                    class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg focus:ring-2 focus:ring-brand-500 outline-none">
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-gray-700 mb-1">電子信箱 (選填)</label>
                                <input type="text" id="email" placeholder="例：csie@mail.dyu.edu.tw"
                                    class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg focus:ring-2 focus:ring-brand-500 outline-none">
                            </div>
                        </div>

                        <!-- 檔號 & 保存年限 -->
                        <div class="grid grid-cols-2 gap-3">
                            <div>
                                <label class="block text-xs font-semibold text-gray-700 mb-1">檔號</label>
                                <input type="text" id="archiveCode" value="115/010201" placeholder="例：115/010201"
                                    class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg focus:ring-2 focus:ring-brand-500 outline-none">
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-gray-700 mb-1">保存年限</label>
                                <input type="text" id="retentionPeriod" value="5年" placeholder="例：5年"
                                    class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg focus:ring-2 focus:ring-brand-500 outline-none">
                            </div>
                        </div>

                        <!-- 機關地址 & 自訂發文字號 -->
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <div>
                                <label class="block text-xs font-semibold text-gray-700 mb-1">機關地址</label>
                                <input type="text" id="orgAddress" value="51591 彰化縣大村鄉學府路168號" placeholder="例：51591 彰化縣大村鄉學府路168號"
                                    class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg focus:ring-2 focus:ring-brand-500 outline-none">
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-gray-700 mb-1">發文字號 (留白自動產生)</label>
                                <input type="text" id="docNumber" placeholder="例：大葉字第1150001024號"
                                    class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg focus:ring-2 focus:ring-brand-500 outline-none">
                            </div>
                        </div>

                        <!-- 會辦單位 & 決行層級 (學校行政簽核用) -->
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <div>
                                <label class="block text-xs font-semibold text-gray-700 mb-1">會辦單位 (簽呈用，選填)</label>
                                <input type="text" id="coSignUnit" placeholder="例：教務處、會計室"
                                    class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg focus:ring-2 focus:ring-brand-500 outline-none">
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-gray-700 mb-1">決行層級 (簽呈用)</label>
                                <select id="approvalLevel" onchange="renderDocContent();" class="w-full px-2.5 py-2 text-sm border border-gray-300 rounded-lg focus:ring-2 focus:ring-brand-500 outline-none bg-white">
                                    <option value="依分層負責規定授權單位主管決行">授權單位主管決行</option>
                                    <option value="單位主管決行">單位主管決行</option>
                                    <option value="副校長決行">副校長決行</option>
                                    <option value="陳請校長核示">陳請校長核示</option>
                                </select>
                            </div>
                        </div>

                        <!-- 給 AI 的指令 / 核心主旨方向 -->
                        <div>
                            <label class="block text-xs font-semibold text-gray-700 mb-1">
                                給 AI 的指令 / 核心主旨方向 <span class="text-red-500">*</span>
                            </label>
                            <textarea id="aiInstruction" rows="2" placeholder="例：邀請各系師生參加 12/24 AI 與資安講座，並請協助公告宣導。"
                                class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg focus:ring-2 focus:ring-brand-500 outline-none resize-none"></textarea>
                        </div>

                        <!-- 詳細背景與內容要點 -->
                        <div>
                            <label class="block text-xs font-semibold text-gray-700 mb-1">
                                詳細背景與內容要點（每行一項，自動依 一、、(一) 分項）
                            </label>
                            <textarea id="details" rows="4" placeholder="時間：115年12月24日（星期四）下午2時至4時&#10;地點：本校管理大樓 B01 國際會議廳&#10;對象：全校對 AI 應用有興趣之師生"
                                class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg focus:ring-2 focus:ring-brand-500 outline-none custom-scrollbar"></textarea>
                        </div>

                        <!-- 附件 & 副本 -->
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <div>
                                <label class="block text-xs font-semibold text-gray-700 mb-1">附件名稱 (選填)</label>
                                <input type="text" id="attachment" placeholder="例：活動計畫書 1 份"
                                    class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg focus:ring-2 focus:ring-brand-500 outline-none">
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-gray-700 mb-1">副本受文者 (選填)</label>
                                <input type="text" id="ccRecipient" placeholder="例：教務處、秘書室"
                                    class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg focus:ring-2 focus:ring-brand-500 outline-none">
                            </div>
                        </div>

                        <!-- 操作按鈕 -->
                        <div class="pt-2 flex gap-2.5">
                            <button type="submit" id="generateBtn"
                                class="flex-1 bg-brand-600 hover:bg-brand-700 text-white font-semibold py-2.5 px-4 rounded-lg shadow-sm hover:shadow transition-all flex items-center justify-center gap-2">
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z"></path>
                                </svg>
                                <span>AI 生成正式公文</span>
                            </button>
                            <button type="button" onclick="saveDraft()"
                                class="px-3.5 py-2.5 text-sm font-semibold text-brand-700 bg-brand-50 hover:bg-brand-100 border border-brand-200 rounded-lg transition-colors flex items-center gap-1.5">
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7H5a2 2 0 00-2 2v9a2 2 0 002 2h14a2 2 0 002-2V9a2 2 0 00-2-2h-3m-1 4l-3 3m0 0l-3-3m3 3V4"></path>
                                </svg>
                                <span>存為草稿</span>
                            </button>
                        </div>
                    </form>

                    <!-- 本機行政草稿匣 -->
                    <div class="mt-5 pt-4 border-t border-gray-100">
                        <div class="flex items-center justify-between mb-2">
                            <h3 class="text-xs font-bold text-gray-700">本機行政草稿匣（自動保存於此瀏覽器）</h3>
                            <span id="draftCountBadge" class="text-[11px] font-semibold px-2 py-0.5 rounded-full bg-gray-100 text-gray-600">0 筆</span>
                        </div>
                        <div id="draftListEl" class="space-y-1.5 max-h-40 overflow-y-auto custom-scrollbar text-xs text-gray-500">
                            <div class="text-center py-2 text-gray-400">尚無已儲存的草稿</div>
                        </div>
                    </div>
                </section>

                <!-- 右側：A4 公文預覽與輸出區 -->
                <section class="lg:col-span-7 space-y-4">
                    <!-- 工具列 -->
                    <div class="flex flex-wrap items-center justify-between gap-3 bg-white rounded-xl shadow-sm border border-gray-200 px-4 py-3">
                        <div class="flex flex-wrap items-center gap-2">
                            <span class="w-2.5 h-2.5 rounded-full bg-emerald-500" id="statusDot"></span>
                            <span class="text-sm font-semibold text-gray-700" id="statusText">即時預覽就緒</span>
                            <span id="folderBadge" class="text-[11px] font-semibold px-2 py-0.5 rounded border border-gray-300 bg-white text-gray-700">公文夾：白色（普通件）</span>
                        </div>
                        <div class="flex items-center gap-2">
                            <button onclick="copyFullText()" class="px-3 py-1.5 text-xs font-medium text-brand-700 bg-brand-50 hover:bg-brand-100 border border-brand-200 rounded-lg transition-colors flex items-center gap-1.5">
                                <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z"></path>
                                </svg>
                                一鍵複製全文
                            </button>
                            <button onclick="downloadTXT()" class="px-3 py-1.5 text-xs font-medium text-gray-700 bg-white hover:bg-gray-50 border border-gray-300 rounded-lg transition-colors flex items-center gap-1.5">
                                <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"></path>
                                </svg>
                                下載 .TXT
                            </button>
                            <button id="downloadPdfBtn" onclick="downloadPDF()" class="px-3.5 py-1.5 text-xs font-semibold text-white bg-red-600 hover:bg-red-700 rounded-lg shadow-sm transition-colors flex items-center gap-1.5 disabled:opacity-60 disabled:cursor-not-allowed">
                                <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 10v6m0 0l-3-3m3 3l3-3m2 8H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"></path>
                                </svg>
                                直接下載 A4 PDF
                            </button>
                        </div>
                    </div>

                    <!-- A4 公文紙張預覽區 -->
                    <div class="overflow-x-auto pb-2">
                        <div id="docPreviewPaper" class="doc-paper rounded-sm">
                            <!-- 內容由 JavaScript 動態渲染 -->
                        </div>
                    </div>

                    <!-- 公文即時檢查小幫手 -->
                    <div class="bg-white rounded-xl shadow-sm border border-gray-200 p-4">
                        <h3 class="text-xs font-bold text-gray-700 mb-2">公文格式即時檢查清單</h3>
                        <ul id="checklistEl" class="grid grid-cols-1 sm:grid-cols-2 gap-1.5 text-xs text-gray-600"></ul>
                    </div>
                </section>
            </div>
        </div>

        <!-- ==================== 分頁二：手動公文 AI 健檢 ==================== -->
        <div id="tabAudit" class="hidden">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
                <!-- 左側：上傳或貼上公文草稿 -->
                <section class="lg:col-span-6 bg-white rounded-xl shadow-sm border border-gray-200 p-5 space-y-4">
                    <div class="flex flex-wrap items-center justify-between gap-2 pb-3 border-b border-gray-100">
                        <h2 class="text-base font-bold text-gray-800">上傳或貼上您的公文草稿</h2>
                        <button onclick="loadBadDraftExample()" class="text-xs font-medium text-amber-700 bg-amber-50 hover:bg-amber-100 border border-amber-200 px-2.5 py-1 rounded-lg transition-colors">
                            載入有錯誤的公文範例
                        </button>
                    </div>

                    <!-- 檔案上傳區 -->
                    <label class="block border-2 border-dashed border-gray-300 hover:border-brand-500 rounded-xl p-4 text-center cursor-pointer bg-gray-50 hover:bg-brand-50/40 transition-colors">
                        <input type="file" id="auditFileInput" accept=".txt,.md,.csv" class="hidden" onchange="handleAuditFileUpload(event)">
                        <div class="text-xs font-semibold text-gray-700">點擊上傳公文文字檔（.txt / .md / .csv）</div>
                        <div class="text-[11px] text-gray-500 mt-1">純前端解析，檔案不會上傳至外部伺服器</div>
                    </label>

                    <!-- 健檢行文方向設定 -->
                    <div class="grid grid-cols-2 gap-3">
                        <div>
                            <label class="block text-xs font-semibold text-gray-700 mb-1">預期公文文別</label>
                            <select id="auditDocType" class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg bg-white outline-none">
                                <option value="函">函</option>
                                <option value="書函">書函</option>
                                <option value="內部簽呈">內部簽呈</option>
                                <option value="開會通知單">開會通知單</option>
                            </select>
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-gray-700 mb-1">行文方向</label>
                            <select id="auditDirection" class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg bg-white outline-none">
                                <option value="parallel">平行文（請 查照）</option>
                                <option value="upward">上行文（請 核示/鑒核）</option>
                                <option value="downward">下行文（請 照辦/希 辦理）</option>
                            </select>
                        </div>
                    </div>

                    <!-- 草稿文字區 -->
                    <div>
                        <label class="block text-xs font-semibold text-gray-700 mb-1">公文草稿內容</label>
                        <textarea id="auditText" rows="10" placeholder="請在此貼上您寫好的公文內容..."
                            class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg focus:ring-2 focus:ring-brand-500 outline-none custom-scrollbar"></textarea>
                    </div>

                    <button onclick="runDocAudit()" class="w-full bg-brand-600 hover:bg-brand-700 text-white font-semibold py-2.5 px-4 rounded-lg shadow-sm transition-all">
                        開始 AI 公文健檢與提出修改建議
                    </button>
                </section>

                <!-- 右側：健檢結果與修正建議 -->
                <section class="lg:col-span-6 bg-white rounded-xl shadow-sm border border-gray-200 p-5 space-y-4">
                    <div class="flex items-center justify-between pb-3 border-b border-gray-100">
                        <h2 class="text-base font-bold text-gray-800">AI 健檢報告與修正對照</h2>
                        <span id="auditScoreBadge" class="text-xs font-bold px-2.5 py-1 rounded-full bg-gray-100 text-gray-600">尚未檢測</span>
                    </div>

                    <div id="auditResultArea" class="space-y-4 text-sm text-gray-600">
                        <div class="py-12 text-center text-gray-400">
                            請在左側貼上公文草稿或點擊「載入有錯誤的公文範例」，再按下開始健檢。
                        </div>
                    </div>
                </section>
            </div>
        </div>
    </main>

    <!-- Toast 提示訊息 -->
    <div id="toast" class="fixed bottom-5 right-5 bg-gray-900 text-white text-xs font-medium px-4 py-2.5 rounded-lg shadow-lg opacity-0 pointer-events-none transition-opacity duration-300 z-50"></div>

    <script>
        let lastRevisedDraft = '';

        // 四種標準公文預設範例
        const presets = {
            parallel_letter: {
                orgName: '大葉大學',
                docType: '函',
                urgency: '普通件',
                classification: '',
                direction: 'parallel',
                recipient: '本校各學系',
                senderUnit: '資訊工程學系 陳小明',
                phone: '04-8511888#1234',
                fax: '04-8511889',
                email: 'csie@mail.dyu.edu.tw',
                archiveCode: '115/010201',
                retentionPeriod: '5年',
                aiInstruction: '檢送本校「2026 校園資訊安全與 AI 應用講座」活動計畫書 1 份，敬請惠予協助公告宣導。',
                details: '時間：115年12月24日（星期四）下午2時至4時\n地點：本校管理大樓 B01 國際會議廳\n參與對象：全校對人工智慧及資訊安全議題有興趣之師生（名額限 120 人）\n報名方式：請於 115年12月20日前至校園活動報名系統完成線上報名',
                attachment: '活動計畫書及海報電子檔各 1 份',
                ccRecipient: '教務處、秘書室',
                meetingTime: '', meetingLocation: '', meetingHost: '', meetingContact: ''
            },
            internal_memo: {
                orgName: '大葉大學',
                docType: '內部簽呈',
                urgency: '速件',
                classification: '',
                direction: 'upward',
                recipient: '校長',
                senderUnit: '學生事務處課外活動組 林小華',
                phone: '04-8511888#2210',
                fax: '',
                email: 'osa@mail.dyu.edu.tw',
                archiveCode: '115/020305',
                retentionPeriod: '3年',
                aiInstruction: '為辦理「115學年度校慶社團聯合成果展」，擬請准予支用活動經費新臺幣 35,000 元整並借用體育館場地。',
                details: '依據本校社團活動補助要點辦理\n活動日期：115年12月30日（星期三）上午9時至下午5時\n經費來源：由學務處社團輔導業務費項下支應',
                attachment: '經費預算明細表及場地配置圖各 1 份',
                ccRecipient: '會計室、總務處事務組',
                meetingTime: '', meetingLocation: '', meetingHost: '', meetingContact: ''
            },
            meeting_notice: {
                orgName: '大葉大學',
                docType: '開會通知單',
                urgency: '普通件',
                classification: '',
                direction: 'parallel',
                recipient: '全體系學會幹部',
                senderUnit: '資訊工程學系系學會',
                phone: '04-8511888#1250',
                fax: '',
                email: '',
                archiveCode: '115/030102',
                retentionPeriod: '3年',
                aiInstruction: '召開「115學年度第1學期期末檢討暨下學期活動規劃會議」。',
                details: '請各組組長於會議前準備本學期工作報告電子檔\n本會議攸關下學期經費分配，請務必準時出席',
                attachment: '會議議程 1 份',
                ccRecipient: '系主任室',
                meetingTime: '115年12月28日（星期一）下午6時30分',
                meetingLocation: '本校工學院 H402 研討室',
                meetingHost: '系學會會長 王大明',
                meetingContact: '執行秘書 張小美（分機 1250）'
            },
            upward_letter: {
                orgName: '大葉大學',
                docType: '函',
                urgency: '普通件',
                classification: '',
                direction: 'upward',
                recipient: '教育部',
                senderUnit: '研究發展處計畫推動組 李大偉',
                phone: '04-8511888#1501',
                fax: '04-8511880',
                email: 'rd@mail.dyu.edu.tw',
                archiveCode: '115/040208',
                retentionPeriod: '10年',
                aiInstruction: '檢送本校執行「115年度大專校院數位轉型實務計畫」成果報告書 1 式 3 份，敬請核備。',
                details: '依大部 115年3月10日臺教資字第1150023456號函辦理\n本計畫已完成全校 12 門跨領域 AI 課程模組建置與師生工作坊\n經費收支結算表及原始憑證另案函送',
                attachment: '成果報告書 1 式 3 份及電子檔光碟 1 片',
                ccRecipient: '教務處、會計室',
                meetingTime: '', meetingLocation: '', meetingHost: '', meetingContact: ''
            }
        };

        // 切換分頁
        function switchTab(tab) {
            const genDiv = document.getElementById('tabGenerate');
            const auditDiv = document.getElementById('tabAudit');
            const btnGen = document.getElementById('tabBtnGenerate');
            const btnAudit = document.getElementById('tabBtnAudit');

            if (tab === 'generate') {
                genDiv.classList.remove('hidden');
                auditDiv.classList.add('hidden');
                btnGen.className = 'px-4 py-2 text-sm font-semibold rounded-lg bg-brand-600 text-white shadow-sm transition-all flex items-center gap-2';
                btnAudit.className = 'px-4 py-2 text-sm font-semibold rounded-lg bg-white text-gray-700 border border-gray-200 hover:bg-gray-50 transition-all flex items-center gap-2';
            } else {
                genDiv.classList.add('hidden');
                auditDiv.classList.remove('hidden');
                btnAudit.className = 'px-4 py-2 text-sm font-semibold rounded-lg bg-brand-600 text-white shadow-sm transition-all flex items-center gap-2';
                btnGen.className = 'px-4 py-2 text-sm font-semibold rounded-lg bg-white text-gray-700 border border-gray-200 hover:bg-gray-50 transition-all flex items-center gap-2';
            }
        }

        function escapeHtml(str) {
            if (!str) return '';
            return String(str).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;');
        }

        function getMinguoDate() {
            const now = new Date();
            const y = now.getFullYear() - 1911;
            const m = now.getMonth() + 1;
            const d = now.getDate();
            return `中華民國${y}年${m}月${d}日`;
        }

        function getEtiquette(direction, docType) {
            if (docType === '內部簽呈') return { title: '擬辦：', closing: '敬陳　核示。' };
            if (direction === 'upward') return { title: '辦法：', closing: '請　鑒核。' };
            if (direction === 'downward') return { title: '辦法：', closing: '希　切實辦理。' };
            return { title: '辦法：', closing: '請　查照。' };
        }

        function toggleMeetingFields() {
            const docType = document.getElementById('docType').value;
            const el = document.getElementById('meetingFields');
            if (docType === '開會通知單') {
                el.classList.remove('hidden');
            } else {
                el.classList.add('hidden');
            }
        }

        function updateFolderBadge(urgency, classification) {
            const badge = document.getElementById('folderBadge');
            if (!badge) return;
            if (classification) {
                badge.textContent = `公文夾：黃色（${classification}件）`;
                badge.className = 'text-[11px] font-semibold px-2 py-0.5 rounded border border-yellow-400 bg-yellow-100 text-yellow-900';
            } else if (urgency === '最速件') {
                badge.textContent = '公文夾：紅色（最速件）';
                badge.className = 'text-[11px] font-semibold px-2 py-0.5 rounded border border-red-400 bg-red-100 text-red-900';
            } else if (urgency === '速件') {
                badge.textContent = '公文夾：藍色（速件）';
                badge.className = 'text-[11px] font-semibold px-2 py-0.5 rounded border border-blue-400 bg-blue-100 text-blue-900';
            } else {
                badge.textContent = '公文夾：白色（普通件）';
                badge.className = 'text-[11px] font-semibold px-2 py-0.5 rounded border border-gray-300 bg-white text-gray-700';
            }
        }

        function loadPreset(key) {
            const data = presets[key];
            if (!data) return;
            Object.entries(data).forEach(([id, val]) => {
                const el = document.getElementById(id);
                if (el) el.value = val;
            });
            toggleMeetingFields();
            renderDocContent();
            showToast(`已帶入範例：${data.docType}`);
        }

        function clearForm() {
            ['recipient', 'senderUnit', 'phone', 'fax', 'email', 'aiInstruction', 'details', 'attachment', 'ccRecipient', 'meetingTime', 'meetingLocation', 'meetingHost', 'meetingContact'].forEach(id => {
                const el = document.getElementById(id);
                if (el) el.value = '';
            });
            renderDocContent();
            showToast('表單已清空');
        }

        function generateDocument(withAnimation) {
            const dot = document.getElementById('statusDot');
            const status = document.getElementById('statusText');
            const paper = document.getElementById('docPreviewPaper');

            if (withAnimation) {
                dot.className = 'w-2.5 h-2.5 rounded-full bg-amber-400 animate-ping';
                status.textContent = 'AI 排版生成中...';
                paper.classList.add('ai-loading');
                setTimeout(() => {
                    paper.classList.remove('ai-loading');
                    renderDocContent();
                    dot.className = 'w-2.5 h-2.5 rounded-full bg-emerald-500';
                    status.textContent = '已生成正式公文';
                    showToast('已依《政府文書格式參考規範》生成公文');
                }, 450);
            } else {
                renderDocContent();
            }
        }

        function renderDocContent() {
            const orgName = document.getElementById('orgName').value.trim() || '○○大學';
            const docType = document.getElementById('docType').value;
            const urgency = document.getElementById('urgency').value;
            const classification = document.getElementById('classification').value;
            const direction = document.getElementById('direction').value;
            const recipient = document.getElementById('recipient').value.trim() || '（受文者）';
            const senderUnit = document.getElementById('senderUnit').value.trim();
            const phone = document.getElementById('phone').value.trim();
            const fax = document.getElementById('fax').value.trim();
            const email = document.getElementById('email').value.trim();
            const archiveCode = document.getElementById('archiveCode').value.trim() || '115/010201';
            const retentionPeriod = document.getElementById('retentionPeriod').value.trim() || '5年';
            const orgAddress = document.getElementById('orgAddress')?.value.trim() || '51591 彰化縣大村鄉學府路168號';
            const customDocNo = document.getElementById('docNumber')?.value.trim() || '';
            const coSignUnit = document.getElementById('coSignUnit')?.value.trim() || '';
            const approvalLevel = document.getElementById('approvalLevel')?.value || '依分層負責規定授權單位主管決行';
            const instruction = document.getElementById('aiInstruction').value.trim();
            const rawDetails = document.getElementById('details').value.trim();
            const attachment = document.getElementById('attachment').value.trim();
            const ccRecipient = document.getElementById('ccRecipient').value.trim();

            const meetingTime = document.getElementById('meetingTime').value.trim();
            const meetingLocation = document.getElementById('meetingLocation').value.trim();
            const meetingHost = document.getElementById('meetingHost').value.trim();
            const meetingContact = document.getElementById('meetingContact').value.trim();

            updateFolderBadge(urgency, classification);

            const etiquette = getEtiquette(direction, docType);
            const dateStr = getMinguoDate();
            const minguoYear = new Date().getFullYear() - 1911;
            const docNoPrefix = customDocNo || (docType === '內部簽呈' ? `簽字第${minguoYear}0000123號` : `大葉字第${minguoYear}0001024號`);

            const chineseNums = ['一', '二', '三', '四', '五', '六', '七', '八', '九', '十'];
            const detailLines = rawDetails ? rawDetails.split('\n').map(l => l.trim()).filter(Boolean) : [];
            const subjectText = instruction
                ? (instruction.endsWith('。') ? instruction : instruction + '。')
                : `檢送相關業務辦理資料，${etiquette.closing}`;

            const detailsHTML = detailLines.length > 0
                ? detailLines.map((line, i) => `
                    <div class="flex items-start pl-[2em]">
                        <span class="shrink-0 mr-1">${chineseNums[i] || (i + 1)}、</span>
                        <span class="flex-1">${escapeHtml(line)}${line.endsWith('。') ? '' : '。'}</span>
                    </div>`).join('')
                : `<div class="pl-[2em]">一、依相關行政作業規定辦理。</div>`;

            // 右上角檔號與保存年限 (10pt)
            const archiveHTML = `
                <div class="doc-archive-10 flex justify-end mb-2">
                    <div class="text-left leading-tight">
                        <div>檔　　號：${escapeHtml(archiveCode)}</div>
                        <div>保存年限：${escapeHtml(retentionPeriod)}</div>
                    </div>
                </div>
            `;

            // 機關全銜與文別 (20pt)
            const headerTitle = docType === '內部簽呈'
                ? `${escapeHtml(orgName)}　簽`
                : `${escapeHtml(orgName)}　${escapeHtml(docType)}`;

            // 右側聯絡資訊區 (12pt，比照範本無橫線排版)
            const contactBlockHTML = `
                <div class="doc-meta-12 flex justify-end mt-2 mb-3">
                    <div class="text-left space-y-0.5 w-full sm:w-[48%]">
                        <div>地址：${escapeHtml(orgAddress)}</div>
                        <div>承辦人：${escapeHtml(senderUnit || '（未填寫）')}</div>
                        <div>電話：${escapeHtml(phone || '（未填寫）')}</div>
                        ${fax ? `<div>傳真：${escapeHtml(fax)}</div>` : ''}
                        ${email ? `<div>電子信箱：${escapeHtml(email)}</div>` : ''}
                    </div>
                </div>
            `;

            // 受文者與發文要件
            const docMetaHTML = `
                <div class="doc-body-16 font-normal mb-1">受文者：${escapeHtml(recipient)}</div>
                <div class="doc-meta-12 space-y-0.5 mb-3">
                    <div>發文日期：${dateStr}</div>
                    <div>發文字號：${docNoPrefix}</div>
                    <div>速別：${escapeHtml(urgency)}</div>
                    <div>密等及解密條件或保密期限：${classification ? escapeHtml(classification) : ''}</div>
                    <div>附件：${attachment ? escapeHtml(attachment) : '無'}</div>
                </div>
            `;

            // 開會通知單額外區塊
            const meetingHTML = docType === '開會通知單' ? `
                <div class="doc-body-16 space-y-0.5 mb-2 pl-1">
                    <div>開會時間：${escapeHtml(meetingTime || '（待填）')}</div>
                    <div>開會地點：${escapeHtml(meetingLocation || '（待填）')}</div>
                    <div>主持人：${escapeHtml(meetingHost || '（待填）')}</div>
                    <div>聯絡人及電話：${escapeHtml(meetingContact || phone || '（待填）')}</div>
                </div>
            ` : '';

            // 機關條戳 (藍色)
            const stampHTML = docType === '內部簽呈' ? '' : `
                <div class="mt-6 mb-2">
                    <span class="org-stamp">${escapeHtml(orgName)}</span>
                </div>
            `;

            // 正副本與決行區塊
            const footerHTML = docType === '內部簽呈' ? `
                <div class="mt-6">
                    <div class="doc-meta-12 grid grid-cols-2 gap-4 pt-2">
                        <div class="border border-black p-2">
                            <div class="mb-6">會辦單位</div>
                            <div class="text-[11pt]">${coSignUnit ? escapeHtml(coSignUnit) : '（如無免填）'}</div>
                        </div>
                        <div class="border border-black p-2">
                            <div class="mb-6">決行層級</div>
                            <div class="text-[11pt]">${escapeHtml(approvalLevel)}</div>
                        </div>
                    </div>
                    <div class="doc-archive-10 text-center mt-4">第1頁　共1頁</div>
                </div>
            ` : `
                <div class="mt-5">
                    <div class="doc-meta-12 space-y-0.5">
                        <div>正本：${escapeHtml(recipient)}</div>
                        <div>副本：${ccRecipient ? escapeHtml(ccRecipient) : ''}</div>
                    </div>
                    ${stampHTML}
                    <div class="doc-archive-10 text-center mt-3">第1頁　共1頁</div>
                </div>
            `;

            document.getElementById('docPreviewPaper').innerHTML = `
                <div class="binding-line" data-html2canvas-ignore="true">
                    <span>裝</span><span>訂</span><span>線</span>
                </div>
                ${archiveHTML}
                <div class="doc-title-20 text-center font-normal mb-2">${headerTitle}</div>
                ${contactBlockHTML}
                ${docMetaHTML}
                ${meetingHTML}
                <div class="doc-body-16 space-y-2">
                    <div class="flex items-start">
                        <span class="shrink-0 mr-1">主旨：</span>
                        <span class="flex-1">${escapeHtml(subjectText)}</span>
                    </div>
                    <div>
                        <div>說明：</div>
                        ${detailsHTML}
                    </div>
                    ${docType === '內部簽呈' ? `
                    <div class="flex items-start">
                        <span class="shrink-0 mr-1">${etiquette.title}</span>
                        <span class="flex-1">奉核後依說明段辦理，${etiquette.closing}</span>
                    </div>` : ''}
                </div>
                ${footerHTML}
            `;

            updateChecklist(instruction, attachment, recipient, direction);
        }

        function updateChecklist(instruction, attachment, recipient, direction) {
            const list = document.getElementById('checklistEl');
            if (!list) return;
            const checks = [
                { ok: instruction.length > 0 && instruction.length <= 65, text: `主旨精簡（目前 ${instruction.length} 字，建議 60 字內）` },
                { ok: recipient.length > 0, text: recipient ? '已填寫受文者' : '尚未填寫受文者' },
                { ok: !attachment || attachment.includes('份') || attachment.includes('片'), text: attachment ? '附件格式已標明數量單位' : '未填寫附件（顯示為無）' },
                { ok: true, text: `行文方向：${direction === 'upward' ? '上行文' : direction === 'downward' ? '下行文' : '平行文'}` }
            ];
            list.innerHTML = checks.map(c => `
                <li class="flex items-center gap-1.5">
                    <span class="${c.ok ? 'text-emerald-600' : 'text-amber-600'} font-bold">${c.ok ? '✓' : '!'}</span>
                    <span>${c.text}</span>
                </li>
            `).join('');
        }

        // 一鍵複製全文
        function copyFullText() {
            const textToCopy = document.getElementById('docPreviewPaper').innerText;
            const textarea = document.createElement('textarea');
            textarea.value = textToCopy;
            textarea.style.position = 'fixed';
            textarea.style.opacity = '0';
            document.body.appendChild(textarea);
            textarea.select();

            try {
                document.execCommand('copy');
                showToast('公文全文已複製到剪貼簿！');
            } catch (err) {
                showToast('複製失敗，請手動選取複製');
            } finally {
                document.body.removeChild(textarea);
            }
        }

        // 匯出純文字檔 (.txt) 方便貼入校內電子公文系統
        function downloadTXT() {
            const text = document.getElementById('docPreviewPaper').innerText;
            const docType = document.getElementById('docType').value || '公文';
            const today = new Date();
            const fileDate = `${today.getFullYear()}${String(today.getMonth() + 1).padStart(2, '0')}${String(today.getDate()).padStart(2, '0')}`;
            const blob = new Blob([text], { type: 'text/plain;charset=utf-8' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `${docType}_${fileDate}.txt`;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
            showToast('已下載純文字公文 (.txt)！');
        }

        // ==================== 本機行政草稿匣 ====================
        const DRAFT_STORAGE_KEY = 'tw_official_doc_drafts_v1';

        function getDrafts() {
            try {
                return JSON.parse(localStorage.getItem(DRAFT_STORAGE_KEY) || '[]');
            } catch {
                return [];
            }
        }

        function saveDraft() {
            const title = (document.getElementById('aiInstruction').value.trim() || '未命名公文').slice(0, 24);
            const docType = document.getElementById('docType').value;
            const draft = {
                id: Date.now(),
                title,
                docType,
                savedAt: new Date().toLocaleString('zh-TW', { hour12: false }),
                fields: {}
            };
            ['orgName', 'docType', 'urgency', 'classification', 'direction', 'recipient', 'senderUnit', 'phone', 'fax', 'email', 'archiveCode', 'retentionPeriod', 'orgAddress', 'docNumber', 'coSignUnit', 'approvalLevel', 'aiInstruction', 'details', 'attachment', 'ccRecipient', 'meetingTime', 'meetingLocation', 'meetingHost', 'meetingContact'].forEach(id => {
                const el = document.getElementById(id);
                if (el) draft.fields[id] = el.value;
            });

            const list = getDrafts();
            list.unshift(draft);
            localStorage.setItem(DRAFT_STORAGE_KEY, JSON.stringify(list.slice(0, 20)));
            renderDraftList();
            showToast('已儲存至本機行政草稿匣！');
        }

        function loadDraft(id) {
            const draft = getDrafts().find(d => d.id === id);
            if (!draft) return;
            Object.entries(draft.fields || {}).forEach(([fieldId, val]) => {
                const el = document.getElementById(fieldId);
                if (el) el.value = val;
            });
            toggleMeetingFields();
            renderDocContent();
            showToast(`已載入草稿：${draft.title}`);
        }

        function deleteDraft(id) {
            const list = getDrafts().filter(d => d.id !== id);
            localStorage.setItem(DRAFT_STORAGE_KEY, JSON.stringify(list));
            renderDraftList();
            showToast('已刪除草稿');
        }

        function renderDraftList() {
            const listEl = document.getElementById('draftListEl');
            const badge = document.getElementById('draftCountBadge');
            if (!listEl || !badge) return;
            const drafts = getDrafts();
            badge.textContent = `${drafts.length} 筆`;

            if (drafts.length === 0) {
                listEl.innerHTML = '<div class="text-center py-2 text-gray-400">尚無已儲存的草稿</div>';
                return;
            }

            listEl.innerHTML = drafts.map(d => `
                <div class="flex items-center justify-between gap-2 p-2 rounded-lg bg-gray-50 border border-gray-200 hover:border-brand-300">
                    <button type="button" onclick="loadDraft(${d.id})" class="text-left flex-1 min-w-0">
                        <div class="font-semibold text-gray-700 truncate">[${escapeHtml(d.docType)}] ${escapeHtml(d.title)}</div>
                        <div class="text-[10px] text-gray-400">${escapeHtml(d.savedAt)}</div>
                    </button>
                    <button type="button" onclick="deleteDraft(${d.id})" class="text-[11px] text-gray-400 hover:text-red-600 px-1.5 py-0.5 rounded hover:bg-red-50">刪除</button>
                </div>
            `).join('');
        }

        // 直接生成單頁 A4 PDF 下載（自動等比例縮放確保一頁內）
        async function downloadPDF() {
            const btn = document.getElementById('downloadPdfBtn');
            const paper = document.getElementById('docPreviewPaper');
            const docType = document.getElementById('docType').value || '公文';
            const today = new Date();
            const fileDate = `${today.getFullYear()}${String(today.getMonth() + 1).padStart(2, '0')}${String(today.getDate()).padStart(2, '0')}`;

            btn.disabled = true;
            const originalText = btn.innerHTML;
            btn.innerHTML = '<span>產生 PDF 中...</span>';

            try {
                const canvas = await html2canvas(paper, {
                    scale: 2,
                    useCORS: true,
                    backgroundColor: '#ffffff',
                    logging: false
                });

                const imgData = canvas.toDataURL('image/png');
                const { jsPDF } = window.jspdf;
                const pdf = new jsPDF({ orientation: 'portrait', unit: 'mm', format: 'a4' });

                const pageWidth = pdf.internal.pageSize.getWidth();
                const pageHeight = pdf.internal.pageSize.getHeight();
                const ratio = Math.min(pageWidth / canvas.width, pageHeight / canvas.height);
                const imgWidth = canvas.width * ratio;
                const imgHeight = canvas.height * ratio;
                const offsetX = (pageWidth - imgWidth) / 2;
                const offsetY = 0;

                pdf.addImage(imgData, 'PNG', offsetX, offsetY, imgWidth, imgHeight);
                pdf.save(`${docType}_${fileDate}.pdf`);
                showToast('單頁 A4 PDF 已下載完成！');
            } catch (err) {
                showToast('PDF 產生失敗，請稍後再試');
                console.error(err);
            } finally {
                btn.disabled = false;
                btn.innerHTML = originalText;
            }
        }

        // ==================== 手動公文 AI 健檢 ====================
        function handleAuditFileUpload(event) {
            const file = event.target.files?.[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = (e) => {
                document.getElementById('auditText').value = e.target?.result || '';
                showToast(`已載入檔案：${file.name}`);
            };
            reader.readAsText(file, 'utf-8');
        }

        function loadBadDraftExample() {
            document.getElementById('auditDocType').value = '函';
            document.getElementById('auditDirection').value = 'parallel';
            document.getElementById('auditText').value =
`受文者：全校各系
主旨：我們系上這個月月底要辦一場關於 AI 的超棒講座，希望各系可以幫我們多多宣傳一下，拜託各位了，請 核示。
說明：
1. 時間是在 12/24 下午 2 點。
2. 地點在 B01 會議廳。
3. 記得附上報名表喔，如附件。`;
            showToast('已載入包含常見錯誤的公文範例');
        }

        function runDocAudit() {
            const text = document.getElementById('auditText').value.trim();
            const direction = document.getElementById('auditDirection').value;
            const resultArea = document.getElementById('auditResultArea');
            const scoreBadge = document.getElementById('auditScoreBadge');

            if (!text) {
                showToast('請先輸入或上傳公文內容');
                return;
            }

            const issues = [];
            let score = 100;

            if (!text.includes('主旨')) {
                score -= 20;
                issues.push({ level: '高', title: '缺少「主旨」段', desc: '正式公文應包含「主旨：」作為全文核心摘要。' });
            }
            if (!text.includes('說明')) {
                score -= 10;
                issues.push({ level: '中', title: '缺少「說明」段', desc: '建議補充時間、地點、依據或聯絡資訊等背景說明。' });
            }

            const colloquialWords = ['我們', '超棒', '拜託', '一下', '記得', '喔', '哈囉'];
            const foundColloquial = colloquialWords.filter(w => text.includes(w));
            if (foundColloquial.length > 0) {
                score -= Math.min(25, foundColloquial.length * 6);
                issues.push({ level: '高', title: '包含口語或情緒化字眼', desc: `偵測到「${foundColloquial.join('、')}」，建議改為客觀正式行政用語。` });
            }

            if (direction === 'parallel' && text.includes('核示')) {
                score -= 15;
                issues.push({ level: '高', title: '期望語與行文方向不符', desc: '平行文應使用「請 查照」，而非上行文用的「請 核示」。' });
            } else if (direction === 'upward' && text.includes('照辦')) {
                score -= 15;
                issues.push({ level: '高', title: '期望語與行文方向不符', desc: '上行文應使用「請 核示」或「請 鑒核」，而非下行文用的「請 照辦」。' });
            }

            if (/^\s*1\.\s/m.test(text) && !text.includes('一、')) {
                score -= 10;
                issues.push({ level: '中', title: '分項標號格式不符規範', desc: '依《政府文書格式參考規範》，第一層分項應使用「一、」「二、」，而非「1.」。' });
            }

            // 檢查日期合理性（例如：12月66日、2月30日、4月31日、13月1日）
            const dateRegex = /(\d{1,2})\s*[月\/]\s*(\d{1,2})\s*[日號]?/g;
            const daysInMonth = { 1: 31, 2: 29, 3: 31, 4: 30, 5: 31, 6: 30, 7: 31, 8: 31, 9: 30, 10: 31, 11: 30, 12: 31 };
            let match;
            const invalidDates = [];
            while ((match = dateRegex.exec(text)) !== null) {
                const m = parseInt(match[1], 10);
                const d = parseInt(match[2], 10);
                if (m < 1 || m > 12 || d < 1 || d > (daysInMonth[m] || 31)) {
                    invalidDates.push(match[0]);
                }
            }
            if (invalidDates.length > 0) {
                score -= Math.min(30, invalidDates.length * 15);
                issues.push({
                    level: '高',
                    title: '偵測到不合理的日期',
                    desc: `內文出現無效日期「${[...new Set(invalidDates)].join('、')}」（超出合法月份或該月天數），請立即更正！`
                });
            }

            // 檢查口語「號」用於日期
            if (/\d{1,2}\s*月\s*\d{1,2}\s*號/.test(text)) {
                score -= 5;
                issues.push({
                    level: '低',
                    title: '日期用語建議改用「日」',
                    desc: '正式公文日期應使用「X月X日」，避免使用口語的「X月X號」。'
                });
            }

            if (text.includes('附件') && !text.includes('附件：')) {
                score -= 5;
                issues.push({ level: '低', title: '建議獨立列出「附件：」欄', desc: '內文有提及附件時，表頭應明確列出附件名稱與份數。' });
            }

            score = Math.max(0, score);
            scoreBadge.textContent = `健檢總分：${score} 分`;
            scoreBadge.className = `text-xs font-bold px-2.5 py-1 rounded-full ${score >= 85 ? 'bg-emerald-100 text-emerald-800' : score >= 65 ? 'bg-amber-100 text-amber-800' : 'bg-red-100 text-red-800'}`;

            let revised = text
                .replace(/我們系上|我們/g, '本系')
                .replace(/超棒/g, '重要')
                .replace(/拜託各位了|拜託/g, '敬請惠予協助')
                .replace(/多多宣傳一下/g, '協助公告宣導')
                .replace(/記得|喔/g, '')
                .replace(/^\s*1\.\s*/gm, '一、')
                .replace(/^\s*2\.\s*/gm, '二、')
                .replace(/^\s*3\.\s*/gm, '三、');

            if (direction === 'parallel') {
                revised = revised.replace(/請\s*核示/g, '請　查照');
            }
            lastRevisedDraft = revised;

            resultArea.innerHTML = `
                <div class="space-y-2">
                    <div class="text-xs font-bold text-gray-700">偵測到的問題清單（共 ${issues.length} 項）</div>
                    ${issues.length === 0 ? `<div class="p-3 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs">未偵測到明顯格式或用語問題，符合基本公文規範！</div>` : issues.map(i => `
                        <div class="p-2.5 rounded-lg border ${i.level === '高' ? 'bg-red-50 border-red-200' : i.level === '中' ? 'bg-amber-50 border-amber-200' : 'bg-blue-50 border-blue-200'}">
                            <div class="flex items-center gap-2 mb-0.5">
                                <span class="text-[10px] font-bold px-1.5 py-0.5 rounded bg-white border">${i.level}優先</span>
                                <span class="text-xs font-bold text-gray-800">${escapeHtml(i.title)}</span>
                            </div>
                            <p class="text-xs text-gray-600">${escapeHtml(i.desc)}</p>
                        </div>
                    `).join('')}
                </div>
                <div class="pt-2 space-y-2">
                    <div class="text-xs font-bold text-gray-700">AI 建議修正版草稿</div>
                    <pre class="whitespace-pre-wrap text-xs bg-gray-50 border border-gray-200 rounded-lg p-3 font-sans leading-relaxed">${escapeHtml(revised)}</pre>
                    <button onclick="applyRevisedDraft()" class="w-full py-2 text-xs font-semibold bg-emerald-600 hover:bg-emerald-700 text-white rounded-lg transition-colors">
                        一鍵套用至產生器預覽並準備下載 PDF
                    </button>
                </div>
            `;
        }

        function applyRevisedDraft() {
            if (!lastRevisedDraft) return;
            document.getElementById('aiInstruction').value = lastRevisedDraft.split('\n').find(l => l.includes('主旨'))?.replace(/^主旨[：:]\s*/, '') || '檢送相關活動資訊，請　查照。';
            const rest = lastRevisedDraft.split('\n').filter(l => !l.includes('主旨') && !l.includes('受文者') && l.trim() && l.trim() !== '說明：');
            document.getElementById('details').value = rest.join('\n').replace(/^[一二三四五六七八九十]、\s*/gm, '');
            switchTab('generate');
            renderDocContent();
            showToast('已套用修正版至 A4 預覽區');
        }

        function showToast(msg) {
            const toast = document.getElementById('toast');
            toast.textContent = msg;
            toast.classList.remove('opacity-0');
            toast.classList.add('opacity-100');
            setTimeout(() => {
                toast.classList.remove('opacity-100');
                toast.classList.add('opacity-0');
            }, 2200);
        }

        window.onload = function () {
            loadPreset('parallel_letter');
            renderDraftList();
        };
    </script>
</body>
</html>

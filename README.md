<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>深発見アプリ（臨書編）</title>
    <!-- html2canvasの読み込み -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
    <style>
        :root {
            --bg-main: #f0f4f8;
            --bg-card: #ffffff;
            --bg-intuition: #fdf2f4; /* ほのかなピンク */
            --bg-brush: #eef7f2;     /* ほのかなグリーン */
            --bg-shape: #fffdeb;     /* ほのかなイエロー */
            --accent-blue: #1a73e8;
            --accent-blue-hover: #1557b0;
            --accent-red: #d93025;
            --text-dark: #2d3142;
            --text-muted: #5f6368;
            --border-color: #dadce0;
            --border-active: #1a73e8;
        }

        body {
            font-family: "Helvetica Neue", Arial, "Hiragino Kaku Gothic ProN", "Hiragino Sans", Meiryo, sans-serif;
            background-color: #f7f9fc;
            color: var(--text-dark);
            margin: 0;
            padding: 2px 4px; /* 縦の余白を極限まで最適化し一画面化を徹底 */
            line-height: 1.25;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
            box-sizing: border-box;
        }

        .container {
            width: 100%;
            max-width: 1420px; /* 横幅を広げて左右のスペースを最大限活用 */
            margin: 0 auto;
            display: flex;
            flex-direction: column;
            gap: 2px;
        }

        /* 共通非表示設定 */
        .hidden { display: none !important; }

        /* 教師用ツール・マニュアル */
        .manual-area, .utility-area {
            background: #ffffff;
            padding: 4px 10px;
            border-radius: 6px;
            border: 1px solid var(--border-color);
            font-size: 11px;
            box-shadow: 0 1px 2px rgba(0,0,0,0.05);
        }
        .utility-area {
            background: #fffde7;
            border: 2px dashed #fbc02d;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 4px;
        }

        .manual-title {
            font-weight: bold;
            font-size: 12px;
            color: #1565c0;
            display: flex;
            align-items: center;
            gap: 4px;
            margin-bottom: 1px;
        }

        /* 保存エリア */
        .save-load-area {
            background: #e1f5fe;
            padding: 2px 10px;
            border-radius: 20px;
            display: inline-flex;
            gap: 6px;
            align-items: center;
            border: 1px solid #4fc3f7;
            font-size: 10px;
            box-shadow: 0 1px 2px rgba(0,0,0,0.05);
            width: fit-content;
        }

        .btn-sm {
            padding: 3px 8px;
            border-radius: 12px;
            border: none;
            cursor: pointer;
            font-weight: bold;
            font-size: 10px;
            transition: background-color 0.2s, transform 0.1s;
        }
        .btn-sm:active {
            transform: scale(0.97);
        }
        .btn-save { background: #0288d1; color: white; }
        .btn-save:hover { background: #01579b; }
        .btn-load { background: #2e7d32; color: white; }
        .btn-load:hover { background: #1b5e20; }
        .btn-export { background: #fbc02d; color: #202124; }
        .btn-export:hover { background: #f9a825; }

        /* メインレポートエリア */
        #report-area {
            background-color: #eef4f8;
            padding: 8px 12px;
            border-radius: 8px;
            border: 1px solid #d0e1f9;
            box-shadow: 0 1px 6px rgba(0,0,0,0.05);
            width: 100%;
            box-sizing: border-box;
            position: relative;
        }

        header {
            text-align: center;
            margin-bottom: 4px;
        }
        header h1 {
            margin: 0 0 2px 0;
            color: #1565c0;
            font-size: 1.25rem;
            font-weight: 800;
            letter-spacing: 0.5px;
        }

        .info-inputs {
            display: flex;
            justify-content: center;
            gap: 6px;
            flex-wrap: wrap;
        }
        .info-inputs input {
            padding: 3px 8px;
            border: 1.5px solid #bdc1c6;
            border-radius: 4px;
            font-size: 12px;
            font-weight: bold;
            background: white;
            outline: none;
            transition: border-color 0.2s;
        }
        .info-inputs input:focus {
            border-color: var(--accent-blue);
            box-shadow: 0 0 0 2px rgba(26,115,232,0.1);
        }

        /* レイアウト構造 */
        .main-layout {
            display: flex;
            flex-direction: column;
            gap: 6px;
        }
        .top-row {
            display: grid;
            grid-template-columns: 1fr 1fr 1.5fr; /* 左右のバランスを最適化 */
            gap: 6px;
        }

        @media (max-width: 900px) {
            .top-row {
                grid-template-columns: 1fr;
            }
        }

        .image-card {
            background: var(--bg-card);
            border-radius: 8px;
            padding: 6px;
            position: relative;
            box-shadow: 0 1px 3px rgba(0,0,0,0.03);
            border: 3px solid transparent;
            cursor: pointer;
            display: flex;
            flex-direction: column;
            transition: border-color 0.2s, box-shadow 0.2s;
        }
        .image-card.active {
            border-color: var(--accent-blue);
            box-shadow: 0 2px 6px rgba(26,115,232,0.15);
        }

        .image-preview {
            width: 100%;
            height: 240px; /* 320pxから240pxに変更。Googleサイト埋め込み時にiPadの全画面スクショにピッタリ収まる黄金比 */
            background: #f8f9fa;
            border: 2px dashed #dadce0;
            border-radius: 6px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            overflow: hidden;
            margin-top: 3px;
            position: relative;
            transition: background-color 0.2s, border-color 0.2s;
        }
        .image-preview.dragover {
            background-color: #e8f0fe;
            border-color: var(--accent-blue);
        }
        .image-preview img {
            max-width: 100%;
            max-height: 100%;
            object-fit: contain;
        }
        .image-preview span {
            color: var(--text-muted);
            font-size: 11px;
            font-weight: bold;
            text-align: center;
            padding: 0 6px;
        }
        .image-preview .sub-text {
            font-size: 9px;
            color: #9aa0a6;
            margin-top: 1px;
        }

        .section-box {
            padding: 4px 8px;
            border-radius: 6px;
            border: 1px solid rgba(0,0,0,0.06);
            box-shadow: 0 1px 2px rgba(0,0,0,0.02);
        }
        .section-title {
            font-weight: bold;
            font-size: 12px;
            margin-bottom: 2px;
            color: #1a237e;
            display: flex;
            align-items: center;
            gap: 6px; /* アイコンとの隙間を程よく設定 */
        }
        
        /* 独自SVGアイコンの定義 */
        .title-icon {
            width: 18px;
            height: 18px;
            display: inline-block;
            vertical-align: middle;
        }

        /* ワードカードエリア：3列設定 */
        .word-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 3px;
        }

        .word-card {
            padding: 5px 2px;
            text-align: center;
            background: white;
            border: 1px solid #dadce0;
            border-radius: 4px;
            font-size: 17px; /* 17pxで見やすいサイズ感を維持 */
            cursor: pointer;
            user-select: none;
            font-weight: 800; /* 極太フォント */
            transition: all 0.1s ease;
            box-shadow: 0 1px 2px rgba(0,0,0,0.03);
            display: flex;
            align-items: center;
            justify-content: center;
            white-space: nowrap; /* テキスト折り返しを防止 */
        }
        .word-card:hover {
            background: #f1f3f4;
            border-color: #bdc1c6;
        }
        .word-card.selected {
            background: var(--accent-blue);
            color: white;
            border-color: var(--accent-blue);
            box-shadow: 0 1px 3px rgba(26,115,232,0.4);
            transform: translateY(-1px);
        }

        /* 下段入力欄 */
        .bottom-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 6px;
        }
        @media (max-width: 768px) {
            .bottom-row {
                grid-template-columns: 1fr;
            }
        }
        textarea {
            width: 100%;
            padding: 4px 8px;
            border: 2px solid #dadce0;
            border-radius: 6px;
            resize: none;
            font-size: 12px;
            font-weight: bold;
            height: 68px; /* 入力しやすさと一画面化を両立 */
            box-sizing: border-box;
            line-height: 1.25;
            font-family: inherit;
            outline: none;
            transition: border-color 0.2s, box-shadow 0.2s;
        }
        textarea:focus {
            border-color: var(--accent-blue);
            box-shadow: 0 0 0 2px rgba(26,115,232,0.1);
        }

        .controls {
            margin-top: 2px;
            text-align: center;
            padding-bottom: 2px;
        }
        .btn {
            padding: 6px 26px;
            border-radius: 20px;
            font-size: 0.95rem;
            font-weight: bold;
            cursor: pointer;
            border: none;
            transition: background-color 0.2s, transform 0.1s, box-shadow 0.2s;
            box-shadow: 0 1px 3px rgba(0,0,0,0.1);
        }
        .btn-primary {
            background: #ff9800;
            color: white;
        }
        .btn-primary:hover:not(:disabled) {
            background: #f57c00;
            box-shadow: 0 2px 6px rgba(245,124,0,0.2);
        }
        .btn-primary:active:not(:disabled) {
            transform: scale(0.98);
        }
        .btn:disabled {
            background: #bdc1c6;
            color: #ffffff;
            cursor: not-allowed;
            box-shadow: none;
        }

        .btn-delete {
            position: absolute;
            top: 4px;
            right: 4px;
            background: var(--accent-red);
            color: white;
            border: none;
            width: 20px;
            height: 20px;
            border-radius: 50%;
            cursor: pointer;
            display: none;
            font-size: 12px;
            font-weight: bold;
            z-index: 10;
            align-items: center;
            justify-content: center;
            transition: background-color 0.2s;
            box-shadow: 0 1px 3px rgba(0,0,0,0.2);
        }
        .btn-delete:hover {
            background: #b31412;
        }
        .has-image .btn-delete { display: flex; }

        /* キャプチャ画像生成用の置換スタイル */
        .capture-text-replacement, .textarea-replacement {
            display: none;
            background: white;
            border: 1.5px solid #dadce0;
            border-radius: 6px;
            padding: 4px 8px;
            font-weight: bold;
            white-space: pre-wrap;
            font-size: 12px;
            min-height: 16px;
            color: var(--text-dark);
        }
        .capturing input, .capturing textarea, .capturing .no-capture-ui {
            display: none !important;
        }
        .capturing .capture-text-replacement, .capturing .textarea-replacement {
            display: block !important;
        }

        /* 独自デザインのカスタムモーダル/ダイアログ */
        .modal-overlay {
            position: fixed;
            top: 0; left: 0; right: 0; bottom: 0;
            background: rgba(0, 0, 0, 0.4);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 1000;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.25s ease;
        }
        .modal-overlay.active {
            opacity: 1;
            pointer-events: auto;
        }
        .modal-content {
            background: white;
            border-radius: 8px;
            padding: 16px;
            max-width: 360px;
            width: 85%;
            box-shadow: 0 6px 16px rgba(0,0,0,0.15);
            transform: scale(0.9);
            transition: transform 0.25s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            text-align: center;
        }
        .modal-overlay.active .modal-content {
            transform: scale(1);
        }
        .modal-title-text {
            font-size: 15px;
            font-weight: bold;
            margin-bottom: 8px;
            color: #1565c0;
        }
        .modal-body {
            font-size: 12px;
            color: var(--text-dark);
            margin-bottom: 14px;
            line-height: 1.4;
        }
        .modal-btn {
            background: var(--accent-blue);
            color: white;
            border: none;
            padding: 5px 16px;
            border-radius: 4px;
            font-weight: bold;
            cursor: pointer;
            transition: background-color 0.2s;
        }
        .modal-btn:hover {
            background: var(--accent-blue-hover);
        }

        /* トースト通知用 */
        #toast-container {
            position: fixed;
            bottom: 12px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 1100;
            display: flex;
            flex-direction: column;
            gap: 4px;
            pointer-events: none;
        }
        .toast {
            background: #323232;
            color: #ffffff;
            padding: 6px 12px;
            border-radius: 4px;
            font-size: 11px;
            font-weight: bold;
            opacity: 0;
            transform: translateY(12px);
            transition: transform 0.3s, opacity 0.3s;
            box-shadow: 0 1px 4px rgba(0,0,0,0.16);
        }
        .toast.show {
            opacity: 1;
            transform: translateY(0);
        }
    </style>
</head>
<body>

<div class="container">
    <!-- マニュアル・教師ツール（配布時は自動非表示） -->
    <div class="manual-area" id="app-manual">
        <span class="manual-title">📘 活用マニュアル</span>
        <div style="font-size: 11px; line-height: 1.35;">
            先生がお手本を左の「古典」枠にセットして<strong>「お手本を固定して配布用ファイルを保存」</strong>を実行すると、生徒用の画面が自動生成されます。その配布ファイルでは、このマニュアルや先生用メニューは自動的に非表示になります。
        </div>
        <button class="btn-sm" onclick="document.getElementById('app-manual').classList.add('hidden')" style="margin-top:3px; background:#f1f3f4; color:#333;">マニュアルを閉じる</button>
    </div>

    <div class="utility-area" id="teacher-tools">
        <span><strong>🎓 教科担任用メニュー：</strong> お手本画像をアップロード後に、生徒へ配布するファイルを作成できます。</span>
        <button class="btn-sm btn-export" onclick="exportAppWithImage()">お手本を固定して配布用ファイルを保存</button>
    </div>

    <div class="save-load-area" id="student-save-area">
        <span>💾 <strong>生徒用の作業保存：</strong></span>
        <button class="btn-sm btn-save" onclick="saveToLocal()">一時保存する</button>
        <button class="btn-sm btn-load" onclick="loadFromLocal()">続きから再開</button>
    </div>

    <div id="report-area">
        <header>
            <h1>深発見アプリ（臨書編）</h1>
            <div class="info-inputs">
                <input type="date" id="doc-date">
                <div id="replace-date" class="capture-text-replacement" style="min-width: 90px;"></div>
                
                <input type="text" id="doc-unit" placeholder="単元名（例：九成宮醴泉銘）">
                <div id="replace-unit" class="capture-text-replacement" style="min-width: 180px;"></div>
                
                <input type="text" id="doc-name" placeholder="氏名">
                <div id="replace-name" class="capture-text-replacement" style="min-width: 100px;"></div>
            </div>
        </header>

        <div class="main-layout">
            <div class="top-row">
                <!-- 古典（お手本） -->
                <div class="image-card" id="card-koten" onclick="setActiveCard('koten')">
                    <button class="btn-delete" onclick="removeImage(event, 'koten')">×</button>
                    <span class="section-title">
                        <!-- 自作SVG 毛筆（ふで）アイコン -->
                        <svg class="title-icon" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <!-- 筆軸 (竹色/茶色) -->
                            <rect x="29" y="4" width="6" height="34" rx="2" fill="#8B5A2B"/>
                            <!-- 筆の繋ぎ目 (金/黒) -->
                            <rect x="28" y="38" width="8" height="6" fill="#1C1C1C"/>
                            <rect x="28" y="40" width="8" height="2" fill="#D4AF37"/>
                            <!-- 穂先（白毛・羊毛、グラデーション風） -->
                            <path d="M32 60C35.5 52 36 44 36 44H28C28 44 28.5 52 32 60Z" fill="#EAEAEA"/>
                            <path d="M32 60C33.5 53 34 44 34 44H30C30 44 30.5 53 32 60Z" fill="#D3D3D3"/>
                        </svg>
                        古典（お手本）
                    </span>
                    <div class="image-preview" id="preview-koten">
                        <span>クリックしてお手本を選択<br><span style="font-weight: normal; font-size: 10px;">(画像をドロップ/ペーストでもOK)</span></span>
                    </div>
                    <div class="no-capture-ui" id="ui-koten" style="text-align:center; margin-top:3px;">
                        <input type="file" id="input-koten" accept="image/*" style="display:none">
                        <button class="btn-sm" style="background:#f1f3f4; color:#333;" onclick="event.stopPropagation(); document.getElementById('input-koten').click()">画像を選択する</button>
                    </div>
                </div>

                <!-- 自分の作品 -->
                <div class="image-card active" id="card-self" onclick="setActiveCard('self')">
                    <button class="btn-delete" onclick="removeImage(event, 'self')">×</button>
                    <span class="section-title">
                        <!-- 自作SVG 書道作品（半紙とダイナミックな一筆、赤い落款）アイコン -->
                        <svg class="title-icon" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <!-- 半紙の影 -->
                            <rect x="17" y="7" width="32" height="52" rx="2" fill="#D0D5DD"/>
                            <!-- 半紙（白） -->
                            <rect x="15" y="5" width="32" height="52" rx="2" fill="#FFFFFF" stroke="#98A2B3" stroke-width="1.5"/>
                            <!-- 書道作品の墨文字表現（抽象的で勢いのある草書・行書風アートライン） -->
                            <path d="M22 16 C25 14, 37 13, 41 15 C33 17, 24 19, 21 21 C28 21, 38 19, 42 21" stroke="#1D2939" stroke-width="2.5" stroke-linecap="round"/>
                            <path d="M31 15 C31 23, 28 35, 20 42 C26 39, 34 37, 41 43" stroke="#1D2939" stroke-width="2.5" stroke-linecap="round"/>
                            <path d="M24 28 C29 27, 34 27, 39 28 M22 34 C28 33, 33 33, 40 34" stroke="#1D2939" stroke-width="1.8" stroke-linecap="round"/>
                            <!-- 落款（朱肉のハンコ、赤色の小さな四角） -->
                            <rect x="36" y="44" width="6" height="6" fill="#D93025" rx="0.5"/>
                            <rect x="37.5" y="45.5" width="3" height="3" fill="#FFFFFF" rx="0.2"/>
                        </svg>
                        自分の作品
                    </span>
                    <div class="image-preview" id="preview-self">
                        <span>枠を選択して画像をアップロード<br><span style="font-weight: normal; font-size: 10px;">(画像をドロップ/ペーストでもOK)</span></span>
                    </div>
                    <div class="no-capture-ui" style="text-align:center; margin-top:3px;">
                        <input type="file" id="input-self" accept="image/*" style="display:none">
                        <button class="btn-sm" style="background:#f1f3f4; color:#333;" onclick="event.stopPropagation(); document.getElementById('input-self').click()">画像を選択する</button>
                    </div>
                </div>

                <!-- 鑑賞選択（ワード選択） -->
                <div class="analysis-stack" style="display:flex; flex-direction:column; gap:3px;">
                    <!-- 直感的鑑賞：オノマトペ -->
                    <div class="section-box" style="background-color: var(--bg-intuition);">
                        <span class="section-title">✨ 直感的鑑賞（オノマトペ）</span>
                        <div id="words-intuition" class="word-grid"></div>
                    </div>
                    <!-- 分析的：筆遣い -->
                    <div class="section-box" style="background-color: var(--bg-brush);">
                        <span class="section-title">📐 分析的鑑賞（筆遣い）</span>
                        <div id="words-brush" class="word-grid"></div>
                    </div>
                    <!-- 分析的：字形 -->
                    <div class="section-box" style="background-color: var(--bg-shape);">
                        <span class="section-title">📐 分析的鑑賞（字形）</span>
                        <div id="words-shape" class="word-grid"></div>
                    </div>
                </div>
            </div>

            <div class="bottom-row">
                <!-- 発見したこと のタイトルを「深発見したこと」に変更 -->
                <div class="section-box" style="background: white;">
                    <span class="section-title">📝 深発見したこと</span>
                    <textarea id="text-analysis" placeholder="具体的に書きましょう（例：縦画と横画の太さの違い、余白の広さ、古典ならではの形の特徴など）。"></textarea>
                    <div id="replace-analysis" class="textarea-replacement"></div>
                </div>
                <div class="section-box" style="background: white; border: 3px solid var(--accent-blue);">
                    <span class="section-title">💡 振り返り（次に活かすこと）</span>
                    <textarea id="text-self-eval" placeholder="今回の学びを活かして、次はどのように筆を動かしたいですか。次の行動に繋がる目標を書きましょう。"></textarea>
                    <div id="replace-self-eval" class="textarea-replacement"></div>
                </div>
            </div>
        </div>
    </div>

    <div class="controls">
        <button id="btn-download" class="btn btn-primary" disabled>📸 画像として保存して提出</button>
    </div>
</div>

<!-- カスタムモーダル用HTML -->
<div class="modal-overlay" id="custom-modal">
    <div class="modal-content">
        <div class="modal-title-text" id="modal-title">お知らせ</div>
        <div class="modal-body" id="modal-body-content">メッセージが入ります。</div>
        <button class="modal-btn" onclick="closeModal()">閉じる</button>
    </div>
</div>

<!-- トースト用コンテナ -->
<div id="toast-container"></div>

<script>
    // 埋め込みお手本データ用の変数
    let embeddedModelImage = null;
    let isDistributionMode = false;

    // 単語リスト
    const onomatopoeias = ["くねくね", "どんどん", "すかすか", "すらっと", "へなへな", "ひらひら", "ぽかぽか", "すらすら", "きりっと", "ゆらゆら", "がんがん", "あっさり", "ふわっと", "びしっと", "まるまる", "かるがる", "とげとげ", "ギザギザ"];
    const brushWords = ["太い", "細い", "直線的", "曲線的", "角ばった", "丸みのある", "露鋒", "蔵鋒"];
    const shapeWords = ["縦長", "横長", "背勢", "向勢"];

    let activeCard = 'self';
    let imageData = { koten: null, self: null };

    // --- カスタム通知機能 ---
    function showModal(title, text) {
        document.getElementById('modal-title').innerText = title;
        document.getElementById('modal-body-content').innerText = text;
        document.getElementById('custom-modal').classList.add('active');
    }
    function closeModal() {
        document.getElementById('custom-modal').classList.remove('active');
    }
    function showToast(message) {
        const container = document.getElementById('toast-container');
        const toast = document.createElement('div');
        toast.className = 'toast';
        toast.innerText = message;
        container.appendChild(toast);
        
        setTimeout(() => toast.classList.add('show'), 50);
        setTimeout(() => {
            toast.classList.remove('show');
            setTimeout(() => toast.remove(), 300);
        }, 3000);
    }

    // --- 初期ロード処理 ---
    window.onload = () => {
        document.getElementById('words-intuition').innerHTML = '';
        document.getElementById('words-brush').innerHTML = '';
        document.getElementById('words-shape').innerHTML = '';

        // ワードカードの生成
        renderWords('words-intuition', onomatopoeias, 'intuition');
        renderWords('words-brush', brushWords, 'brush');
        renderWords('words-shape', shapeWords, 'shape');

        // 今日の日付をセット
        document.getElementById('doc-date').value = new Date().toISOString().split('T')[0];

        // 読み込み時にお手本セット
        if (embeddedModelImage) {
            updateImageDisplay('koten', embeddedModelImage);
            document.getElementById('ui-koten').classList.add('hidden');
            const deleteBtn = document.getElementById('card-koten').querySelector('.btn-delete');
            if (deleteBtn) deleteBtn.classList.add('hidden');
        }
        
        if (isDistributionMode) {
            const tools = document.getElementById('teacher-tools');
            const manual = document.getElementById('app-manual');
            if (tools) tools.classList.add('hidden');
            if (manual) manual.classList.add('hidden');
        }

        setupDragAndDrop('card-koten', 'koten');
        setupDragAndDrop('card-self', 'self');
    };

    // --- ワード描画処理 ---
    function renderWords(containerId, words, category) {
        const container = document.getElementById(containerId);
        words.forEach(w => {
            const div = document.createElement('div');
            div.className = 'word-card';
            div.innerText = w;
            div.onclick = (e) => {
                e.stopPropagation();
                div.classList.toggle('selected');
                checkValidation();
            };
            container.appendChild(div);
        });
    }

    // --- 画像の表示更新 ---
    function updateImageDisplay(type, src) {
        imageData[type] = src;
        const previewEl = document.getElementById(`preview-${type}`);
        previewEl.innerHTML = `<img src="${src}">`;
        document.getElementById(`card-${type}`).classList.add('has-image');
        checkValidation();
    }

    // --- ファイル変更イベントリスナー ---
    document.getElementById('input-koten').addEventListener('change', e => {
        handleFileSelect(e.target.files[0], 'koten');
    });

    document.getElementById('input-self').addEventListener('change', e => {
        handleFileSelect(e.target.files[0], 'self');
    });

    function handleFileSelect(file, type) {
        if (file && file.type.startsWith('image/')) {
            const reader = new FileReader();
            reader.onload = f => updateImageDisplay(type, f.target.result);
            reader.readAsDataURL(file);
        } else if (file) {
            showModal("エラー", "画像ファイルを選択してください。");
        }
    }

    // --- ドラッグ＆ドロップ設定 ---
    function setupDragAndDrop(cardId, type) {
        const card = document.getElementById(cardId);
        const preview = document.getElementById(`preview-${type}`);

        card.addEventListener('dragover', (e) => {
            e.preventDefault();
            preview.classList.add('dragover');
        });

        card.addEventListener('dragleave', () => {
            preview.classList.remove('dragover');
        });

        card.addEventListener('drop', (e) => {
            e.preventDefault();
            preview.classList.remove('dragover');
            const file = e.dataTransfer.files[0];
            handleFileSelect(file, type);
        });
    }

    // --- アクティブカード変更 ---
    function setActiveCard(type) {
        activeCard = type;
        document.getElementById('card-koten').classList.toggle('active', type==='koten');
        document.getElementById('card-self').classList.toggle('active', type==='self');
        showToast((type === 'koten' ? '「古典」' : '「自分の作品」') + 'のカードが選択されました。貼り付け(Ctrl+V)可能です。');
    }

    // --- 画像削除 ---
    function removeImage(e, type) {
        e.stopPropagation();
        imageData[type] = null;
        document.getElementById(`preview-${type}`).innerHTML = `<span>枠を選択して貼り付け<br><span style="font-weight: normal; font-size: 11px;">(画像ドロップ・選択も可能)</span></span>`;
        document.getElementById(`card-${type}`).classList.remove('has-image');
        checkValidation();
    }

    // --- バリデーションチェック ---
    const fields = ['doc-unit', 'doc-name', 'text-analysis', 'text-self-eval'];
    fields.forEach(id => document.getElementById(id).addEventListener('input', checkValidation));

    function checkValidation() {
        const filled = fields.every(id => document.getElementById(id).value.trim() !== "");
        const images = imageData.koten && imageData.self;
        const selectedCards = document.querySelectorAll('.word-card.selected').length > 0;
        document.getElementById('btn-download').disabled = !(filled && images && selectedCards);
    }

    // --- 教師用：お手本つき配布ファイル保存 ---
    function exportAppWithImage() {
        if (!imageData.koten) {
            showModal("お手本がありません", "最初にお手本の画像をセットしてください。");
            return;
        }
        
        document.getElementById('words-intuition').innerHTML = '';
        document.getElementById('words-brush').innerHTML = '';
        document.getElementById('words-shape').innerHTML = '';
        
        let newHtml = document.documentElement.outerHTML
            .replace("let embeddedModelImage = null;", `let embeddedModelImage = "${imageData.koten}";`)
            .replace("let isDistributionMode = false;", "let isDistributionMode = true;");
        
        const blob = new Blob([newHtml], { type: "text/html" });
        const link = document.createElement('a');
        link.href = URL.createObjectURL(blob);
        link.download = "shodo_learning_distributed.html";
        link.click();
        
        renderWords('words-intuition', onomatopoeias, 'intuition');
        renderWords('words-brush', brushWords, 'brush');
        renderWords('words-shape', shapeWords, 'shape');

        showModal("書き出し成功", "お手本付きの生徒用配布ファイルを保存しました。ダウンロードフォルダをご確認ください。");
    }

    // --- 生徒用：ローカル一時保存 ---
    function saveToLocal() {
        const selectedWords = [];
        document.querySelectorAll('.word-card.selected').forEach(card => selectedWords.push(card.innerText));
        const data = {
            date: document.getElementById('doc-date').value,
            unit: document.getElementById('doc-unit').value,
            name: document.getElementById('doc-name').value,
            analysis: document.getElementById('text-analysis').value,
            selfEval: document.getElementById('text-self-eval').value,
            words: selectedWords,
            images: imageData
        };
        localStorage.setItem('shodo_app_save', JSON.stringify(data));
        showModal("一時保存しました", "現在の状態をブラウザに保存しました。\n次回「続きから再開」を押すと復元できます。");
    }

    // --- 生徒用：ローカル一時保存からの再開 ---
    function loadFromLocal() {
        const savedData = localStorage.getItem('shodo_app_save');
        if (!savedData) {
            showModal("データが見つかりません", "保存された一時データが見つかりません。");
            return;
        }
        const data = JSON.parse(savedData);
        document.getElementById('doc-date').value = data.date;
        document.getElementById('doc-unit').value = data.unit;
        document.getElementById('doc-name').value = data.name;
        document.getElementById('text-analysis').value = data.analysis;
        document.getElementById('text-self-eval').value = data.selfEval;
        
        document.querySelectorAll('.word-card').forEach(card => {
            card.classList.toggle('selected', data.words.includes(card.innerText));
        });
        
        if (data.images.koten) updateImageDisplay('koten', data.images.koten);
        if (data.images.self) updateImageDisplay('self', data.images.self);
        checkValidation();
        showToast("作業状態を復元しました。");
    }

    // --- レポートを画像(PNG)にして保存 ---
    document.getElementById('btn-download').addEventListener('click', async () => {
        const area = document.getElementById('report-area');
        
        document.getElementById('replace-date').innerText = document.getElementById('doc-date').value;
        document.getElementById('replace-unit').innerText = document.getElementById('doc-unit').value;
        document.getElementById('replace-name').innerText = document.getElementById('doc-name').value;
        
        document.getElementById('replace-analysis').innerText = document.getElementById('text-analysis').value;
        document.getElementById('replace-self-eval').innerText = document.getElementById('text-self-eval').value;

        const hideTargets = document.querySelectorAll('.no-capture-ui, .btn-delete, .save-load-area, #app-manual, .utility-area');
        hideTargets.forEach(el => el.style.visibility = 'hidden');
        
        area.classList.add('capturing');

        try {
            const canvas = await html2canvas(area, {
                scale: 2,
                backgroundColor: '#e3f2fd',
                logging: false,
                useCORS: true
            });
            
            const link = document.createElement('a');
            const studentName = document.getElementById('doc-name').value || '未入力';
            link.download = `臨書レポート_${studentName}.png`;
            link.href = canvas.toDataURL('image/png');
            link.click();
            showToast("レポートをPNG画像として保存しました！");
        } catch (e) {
            showModal("エラー", "画像の保存に失敗しました。お使いのブラウザ環境をご確認ください。");
        } finally {
            hideTargets.forEach(el => el.style.visibility = 'visible');
            area.classList.remove('capturing');
        }
    });

    // --- クリップボード貼り付け(Paste)サポート ---
    document.addEventListener('paste', (e) => {
        const items = (e.clipboardData || e.originalEvent.clipboardData).items;
        let imageFound = false;
        
        for (let index in items) {
            const item = items[index];
            if (item.kind === 'file' && item.type.startsWith('image/')) {
                imageFound = true;
                const blob = item.getAsFile();
                const reader = new FileReader();
                reader.onload = function(event) {
                    updateImageDisplay(activeCard, event.target.result);
                    showToast((activeCard === 'koten' ? '古典' : '自分の作品') + "に画像を貼り付けました。");
                };
                reader.readAsDataURL(blob);
            }
        }
        
        if (!imageFound) {
            showToast("クリップボードに画像データがありませんでした。");
        }
    });
</script>
</body>
</html>

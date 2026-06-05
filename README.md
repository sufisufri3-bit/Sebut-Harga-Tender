<!DOCTYPE html>
<html lang="ms">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sistem Pengurusan Tender - Corporate Hero</title>
    <style>
        /* CSS Variables - KL/Sunway Velocity Theme */
        :root {
            --primary-color: #1a2a3a; /* Midnight Blue */
            --accent-color: #f39c12; /* Velocity Gold */
            --bg-color: #f4f7f6;
            --text-color: #333;
            --white: #ffffff;
            --border-color: #ddd;
            --success-color: #27ae60;
            --danger-color: #c0392b;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            margin: 0;
            padding: 0;
        }

        /* Header & Navigation */
        header {
            background-color: var(--primary-color);
            color: var(--white);
            padding: 20px 40px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 4px solid var(--accent-color);
        }

        .logo-section h1 {
            margin: 0;
            font-size: 24px;
            letter-spacing: 1px;
        }

        .logo-section p {
            margin: 5px 0 0 0;
            font-size: 14px;
            color: #bdc3c7;
        }

        nav button {
            background: none;
            border: 2px solid transparent;
            color: var(--white);
            font-size: 16px;
            margin-left: 10px;
            padding: 8px 16px;
            cursor: pointer;
            border-radius: 4px;
            transition: all 0.3s ease;
        }

        nav button:hover, nav button.active {
            border-color: var(--accent-color);
            background-color: rgba(243, 156, 18, 0.1);
        }

        /* Container & Sections */
        .container {
            max-width: 1200px;
            margin: 30px auto;
            padding: 0 20px;
        }

        .page-section {
            display: none;
            background: var(--white);
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
        }

        .page-section.active {
            display: block;
        }

        .section-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 2px solid var(--bg-color);
            padding-bottom: 15px;
            margin-bottom: 20px;
        }

        .section-header h2 {
            margin: 0;
            color: var(--primary-color);
        }

        /* Buttons */
        .btn {
            padding: 10px 20px;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-weight: bold;
            transition: 0.3s;
        }

        .btn-primary { background-color: var(--primary-color); color: var(--white); }
        .btn-primary:hover { background-color: #2c3e50; }
        
        .btn-accent { background-color: var(--accent-color); color: var(--white); }
        .btn-accent:hover { background-color: #e67e22; }

        .btn-edit { background-color: #2980b9; color: var(--white); padding: 6px 12px; font-size: 12px; }
        .btn-edit:hover { background-color: #3498db; }
        .btn-edit:disabled { background-color: #95a5a6; cursor: not-allowed; }

        /* Tables */
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
        }

        th, td {
            padding: 15px;
            text-align: left;
            border-bottom: 1px solid var(--border-color);
        }

        th {
            background-color: var(--primary-color);
            color: var(--white);
            font-weight: 500;
        }

        tr:hover { background-color: #f9f9f9; }

        /* Forms */
        .form-group {
            margin-bottom: 15px;
        }

        .form-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
            color: var(--primary-color);
        }

        .form-group input, .form-group select, .form-group textarea {
            width: 100%;
            padding: 10px;
            border: 1px solid var(--border-color);
            border-radius: 4px;
            box-sizing: border-box;
            font-family: inherit;
        }

        /* Modal / Popup */
        .modal {
            display: none;
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background-color: rgba(0,0,0,0.5);
            justify-content: center;
            align-items: center;
            z-index: 1000;
        }

        .modal-content {
            background-color: var(--white);
            padding: 30px;
            border-radius: 8px;
            width: 500px;
            max-width: 90%;
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
        }

        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }

        .close-btn {
            font-size: 24px;
            cursor: pointer;
            color: #7f8c8d;
        }
        
        .status-badge {
            padding: 4px 8px;
            border-radius: 12px;
            font-size: 12px;
            font-weight: bold;
            color: white;
        }
        .status-menang { background-color: var(--success-color); }
        .status-masuk { background-color: #f1c40f; color: #333; }
    </style>
</head>
<body>

    <header>
        <div class="logo-section">
            <h1>Sistem Pengurusan Tender - Corporate Hero Century</h1>
            <p>Ibu Pejabat Sunway Velocity, Kuala Lumpur</p>
        </div>
        <nav>
            <button class="active" onclick="switchPage('senarai-tender', this)">Senarai Masuk & Menang</button>
            <button onclick="switchPage('tender-baru', this)">Penilaian Tender Baru</button>
        </nav>
    </header>

    <div class="container">
        
        <section id="senarai-tender" class="page-section active">
            <div class="section-header">
                <h2>Rekod Sebut Harga & Tender (ePerolehan / eP@UKM)</h2>
                <button class="btn btn-accent" onclick="openModal()">+ Tambah Rekod Masuk</button>
            </div>
            
            <table id="tenderTable">
                <thead>
                    <tr>
                        <th>Bil</th>
                        <th>Syarikat / Agensi</th>
                        <th>Tajuk Tender</th>
                        <th>Tarikh Tutup</th>
                        <th>Harga Masuk (RM)</th>
                        <th>Harga Indikatif (RM)</th>
                        <th>Status</th>
                        <th>Tindakan</th>
                    </tr>
                </thead>
                <tbody id="tenderTableBody">
                    <tr><td colspan="8" style="text-align: center; padding: 30px;">Memuat turun data dari pangkalan...</td></tr>
                </tbody>
            </table>
        </section>

        <section id="tender-baru" class="page-section">
            <div class="section-header">
                <h2>Daftar Sebut Harga / Tender Baru Dibuka</h2>
            </div>
            <p style="color: #7f8c8d; margin-bottom: 25px;">Sila isi maklumat tender yang baru diiklankan untuk memudahkan pihak pengurusan membuat keputusan penyertaan.</p>
            
            <form id="newTenderForm">
                <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 20px;">
                    <div class="form-group">
                        <label>Nama Agensi / Klien</label>
                        <input type="text" id="baruSyarikat" required placeholder="Contoh: KPM / Universiti Awam">
                    </div>
                    <div class="form-group">
                        <label>Tarikh Tutup Iklan</label>
                        <input type="date" id="baruTarikh" required>
                    </div>
                </div>

                <div class="form-group">
                    <label>Tajuk Projek / Sebut Harga</label>
                    <input type="text" id="baruTajuk" required placeholder="Contoh: Membekal T-shirt Korporat dan Cenderamata">
                </div>

                <div class="form-group">
                    <label>Sumber / Platform</label>
                    <select id="baruSumber">
                        <option value="ePerolehan">ePerolehan</option>
                        <option value="eP@UKM">eP@UKM</option>
                        <option value="FinEProcurement">FinEProcurement Plus</option>
                        <option value="Lain-lain">Lain-lain Portal</option>
                    </select>
                </div>

                <div class="form-group">
                    <label>Keputusan Penyertaan</label>
                    <select id="baruKeputusan">
                        <option value="Dalam Pertimbangan">Masih Dalam Pertimbangan</option>
                        <option value="Sertai">Sertai Tender Ini</option>
                        <option value="Tolak">Tidak Berminat</option>
                    </select>
                </div>

                <button type="button" class="btn btn-primary" onclick="submitNewTender()">Simpan Penilaian Projek</button>
            </form>
        </section>

    </div>

    <div id="tenderModal" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h3 id="modalTitle" style="margin:0; color: var(--primary-color);">Tambah Rekod Bidaan</h3>
                <span class="close-btn" onclick="closeModal()">&times;</span>
            </div>
            
            <form id="manualForm">
                <div class="form-group">
                    <label>Syarikat / Agensi</label>
                    <input type="text" id="modalSyarikat" required>
                </div>
                <div class="form-group">
                    <label>Tajuk Pembekalan</label>
                    <input type="text" id="modalTajuk" required>
                </div>
                <div class="form-group">
                    <label>Tarikh Tutup Bidaan</label>
                    <input type="date" id="modalTarikh" required>
                </div>
                <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 15px;">
                    <div class="form-group">
                        <label>Harga Masuk (RM)</label>
                        <input type="text" id="modalHargaMasuk" required>
                    </div>
                    <div class="form-group">
                        <label>Harga Indikatif (RM)</label>
                        <input type="text" id="modalHargaIndikatif" required>
                    </div>
                </div>
                <div class="form-group">
                    <label>Status</label>
                    <select id="modalStatus">
                        <option value="Telah Masuk">Telah Masuk (Menunggu)</option>
                        <option value="Menang">Berjaya / Menang</option>
                    </select>
                </div>
                <button type="button" id="btnSimpanAwan" class="btn btn-accent" style="width: 100%;" onclick="saveManualRecord()">Hantar ke Pangkalan Data</button>
            </form>
        </div>
    </div>

    <script>
        // ==========================================
        // PENTING: GANTIKAN URL DI BAWAH DENGAN WEB APP URL ANDA
        // ==========================================
        const WEB_APP_URL = "TAMPAL_URL_WEB_APP_ANDA_DI_SINI"; 
        
        let tenderData = [];

        // Muat turun data dari Google Sheets semasa page dibuka
        async function loadData() {
            if(WEB_APP_URL === "TAMPAL_URL_WEB_APP_ANDA_DI_SINI") {
                document.getElementById('tenderTableBody').innerHTML = '<tr><td colspan="8" style="text-align:center; color: red;"><b>Sila masukkan Web App URL Google Apps Script pada baris kod 260.</b></td></tr>';
                return;
            }

            try {
                const response = await fetch(WEB_APP_URL);
                tenderData = await response.json();
                renderTable();
            } catch (error) {
                console.error("Ralat sambungan:", error);
                document.getElementById('tenderTableBody').innerHTML = '<tr><td colspan="8" style="text-align:center; color: red;">Gagal memuat turun data. Pastikan URL Web App tepat.</td></tr>';
            }
        }

        // Navigasi Tab
        function switchPage(pageId, btnElement) {
            document.querySelectorAll('.page-section').forEach(section => section.classList.remove('active'));
            document.querySelectorAll('nav button').forEach(btn => btn.classList.remove('active'));
            
            document.getElementById(pageId).classList.add('active');
            btnElement.classList.add('active');
        }

        // Render Jadual
        function renderTable() {
            const tbody = document.getElementById('tenderTableBody');
            tbody.innerHTML = '';
            
            if(tenderData.length === 0) {
                tbody.innerHTML = '<tr><td colspan="8" style="text-align:center;">Tiada rekod dijumpai dalam pangkalan data.</td></tr>';
                return;
            }

            tenderData.forEach((tender, index) => {
                let badgeClass = tender.status === 'Menang' ? 'status-menang' : 'status-masuk';
                
                let row = `<tr>
                    <td>${index + 1}</td>
                    <td><strong>${tender.syarikat}</strong></td>
                    <td>${tender.tajuk}</td>
                    <td>${tender.tarikh}</td>
                    <td>RM ${tender.hargaMasuk}</td>
                    <td>RM ${tender.hargaIndikatif}</td>
                    <td><span class="status-badge ${badgeClass}">${tender.status}</span></td>
                    <td><button class="btn btn-edit" disabled title="Sila kemaskini terus dari Google Sheets buat masa ini">Edit</button></td>
                </tr>`;
                tbody.innerHTML +=

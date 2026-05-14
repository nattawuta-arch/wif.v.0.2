<!DOCTYPE html>
<html lang="th">
<head>
  <base target="_top">
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
  <title>NANGSYTECH Smart Check-in</title>
  
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
  <link href="https://fonts.googleapis.com/css2?family=Sarabun:wght@300;400;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css">
  
  <script src="https://unpkg.com/html5-qrcode" type="text/javascript"></script>
  <script src="https://cdn.jsdelivr.net/npm/jsbarcode@3.11.5/dist/JsBarcode.all.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/sweetalert2@11"></script>
  <script src="https://cdn.sheetjs.com/xlsx-0.20.0/package/dist/xlsx.full.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/pdfmake/0.2.7/pdfmake.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/pdfmake/0.2.7/vfs_fonts.js"></script>
  <style>
    body { font-family: 'Sarabun', sans-serif; background-color: #f4f6f9; }
    
    /* Login */
    #loginSection { height: 100vh; display: flex; align-items: center; justify-content: center; background: linear-gradient(135deg, #0d6efd 0%, #0099ff 100%); }
    
    /* Scanner */
    .scan-wrapper { position: relative; background: #000; border-radius: 12px; overflow: hidden; margin: 0 auto; width: 100%; max-width: 600px; box-shadow: 0 4px 10px rgba(0,0,0,0.2); }
    #reader video { width: 100% !important; height: auto !important; object-fit: cover !important; border-radius: 12px; }
    
    /* Class Card */
    .class-card { cursor: pointer; transition: 0.2s; border: none; border-left: 6px solid #0d6efd; background: white; }
    .class-card:hover { transform: translateY(-3px); box-shadow: 0 10px 20px rgba(0,0,0,0.1); }
    
    /* Loading */
    #loadingOverlay { position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(255,255,255,0.9);z-index:9999;display:none;justify-content:center;align-items:center; flex-direction: column;}
    
.card-print { 
        /* จัด 3 คอลัมน์ (100% / 3 = 33.33% เราเผื่อ Margin ไว้หน่อยเป็น 30%) */
        width: 30%; 
        
        /* จัดวาง */
        display: inline-block; 
        vertical-align: middle;
        
        /* ระยะห่างเพื่อให้ได้ประมาณ 5 แถวต่อหน้า */
        margin: 10px 1.5%; 
        padding: 10px 0;
        
        /* เอาเส้นขอบและสีพื้นหลังออก */
        border: none; 
        background: transparent;
        
        text-align: center; 
        
        /* ห้ามตัดแบ่ง */
        page-break-inside: avoid; 
        break-inside: avoid;
    }
    
    /* ปรับขนาดบาร์โค้ดให้ใหญ่เต็มตา */
    .print-img-barcode { 
        width: 100%; 
        height: auto; 
    }
    
    /* ปรับขนาด QR Code (เผื่อกดเลือก QR) */
    .print-img-qr { width: 120px; height: 120px; }
    
    .print-img-barcode { 
        width: 95%; 
        height: auto; 
        display: block; 
        margin: 0 auto 5px auto; /* เว้นระยะห่างด้านล่างบาร์โค้ด */
    }

    /* ล้างค่า @media print เดิมทิ้ง เพราะเราใช้ html2pdf แล้ว ไม่ต้องซ่อน body */
@media print {
      /* 1. บังคับให้หน้าเว็บยืดความสูงตามเนื้อหาจริง (แก้ปัญหา Chrome ตัดหน้า) */
      html, body {
        height: auto !important;
        min-height: 100% !important;
        overflow: visible !important;
        margin: 0 !important;
        padding: 0 !important;
      }

      /* 2. ซ่อนทุกอย่างในหน้าเว็บ */
      body * {
        visibility: hidden; 
      }

      /* 3. สั่งให้ Container หลัก ไม่จำกัดความสูง (สำคัญมาก) */
      #appSection, .tab-content, .tab-pane {
        height: auto !important;
        overflow: visible !important;
        display: block !important;
        position: static !important;
      }

      /* 4. แสดงเฉพาะ #printArea และลูกๆ ของมัน */
      #printArea, #printArea * {
        visibility: visible !important;
      }

      /* 5. ดึง #printArea มาแปะทับที่มุมซ้ายบนสุดของกระดาษ */
      #printArea {
        position: absolute !important;
        left: 0 !important;
        top: 0 !important;
        width: 100% !important;
        height: auto !important; /* ให้ยืดตามเนื้อหา */
        margin: 0 !important;
        background-color: white;
        z-index: 9999;
        
        /* แก้ปัญหาการตัดหน้าเพิ่มเติม */
        display: block !important;
      }

      /* ซ่อน UI อื่นๆ ให้ชัวร์ */
      .no-print, .btn, .nav, .header {
        display: none !important;
      }
    }
  </style>
</head>
<body>

<div id="loadingOverlay">
  <div class="spinner-border text-primary" style="width: 3rem; height: 3rem;"></div>
  <div class="mt-2 fw-bold text-primary">กรุณารอสักครู่...</div>
</div>

<!-- 1. LOGIN -->
<div id="loginSection">
  <div class="bg-white p-4 rounded-4 shadow-lg text-center" style="width:90%;max-width:400px;">
    <h3 class="fw-bold text-primary mb-4"><i class="bi bi-qr-code-scan"></i> NANGSYTECH Smart Check-in</h3>
    <input type="text" class="form-control mb-3 py-2" id="loginUser" placeholder="ชื่อผู้ใช้งาน">
    <input type="password" class="form-control mb-3 py-2" id="loginPass" placeholder="รหัสผ่าน">
    <button class="btn btn-primary w-100 py-2 fw-bold rounded-pill" onclick="doLogin()">เข้าสู่ระบบ</button>
    <div class="mt-3 text-muted small">NANGSYTECH © 2025</div>
  </div>
</div>

<!-- APP CONTAINER -->
<div id="appSection" class="container py-3" style="display:none;">
  
  <!-- Header Navbar -->
  <div class="d-flex justify-content-between align-items-center mb-4 bg-white p-3 rounded shadow-sm no-print">
    <div class="d-flex align-items-center">
       <button id="btnBackDashboard" class="btn btn-outline-secondary btn-sm me-3 d-none" onclick="backToDashboard()"><i class="bi bi-arrow-left"></i> กลับหน้ารวม</button>
       <h5 class="fw-bold text-primary m-0" id="appTitle">🏫 รายชื่อห้องเรียน</h5>
    </div>
    <div>
       <span class="badge bg-light text-dark border me-1" id="userBadge">Guest</span>
       <button class="btn btn-sm btn-danger rounded-circle" onclick="doLogout()">
  <i class="bi bi-power"></i>
</button>
    </div>
  </div>
  
  <!-- VIEW 1: DASHBOARD (Class List) -->
  <div id="view-dashboard">
    <div class="d-flex justify-content-between align-items-center mb-3">
      <span class="text-muted">เลือกห้องเรียนเพื่อเริ่มทำงาน</span>
      <button class="btn btn-primary btn-sm rounded-pill px-3" onclick="addNewClass()">+ เพิ่มห้องเรียน</button>
    </div>
    <div class="row g-3" id="classListContainer"></div>
  </div>

  <!-- VIEW 2: ROOM ACTION (Tabs inside a room) -->
  <div id="view-room" class="d-none">
    
    <!-- Tabs Navigation -->
    <ul class="nav nav-pills nav-fill mb-3 bg-white p-1 rounded shadow-sm no-print">
      <li class="nav-item"><button class="nav-link active" data-bs-toggle="pill" data-bs-target="#pills-scan">📷 สแกน</button></li>
      <li class="nav-item"><button class="nav-link" data-bs-toggle="pill" data-bs-target="#pills-list" onclick="loadStudentsInClass()">📝 รายชื่อ</button></li>
      <li class="nav-item"><button class="nav-link" data-bs-toggle="pill" data-bs-target="#pills-print">🖨️ พิมพ์บาร์โค้ดนักเรียน</button></li>
      <li class="nav-item"><button class="nav-link" data-bs-toggle="pill" data-bs-target="#pills-report" onclick="initReportTab()">📊 สรุป</button></li>
    </ul>

    <div class="tab-content" id="pills-tabContent">
      
      <!-- TAB 1: SCAN -->
      <div class="tab-pane fade show active no-print" id="pills-scan">
        <div class="row justify-content-center">
          <div class="col-md-8 col-lg-6">
            <div class="card border-0 shadow-sm">
              <div class="card-body">
                <label class="fw-bold mb-1 text-primary">📌 เลือกกิจกรรม:</label>
                <div class="input-group mb-3">
                  <select id="activitySelect" class="form-select bg-light" onchange="clearHistory()"></select>
                  <button class="btn btn-outline-secondary" onclick="manageActivities()"><i class="bi bi-gear"></i></button>
                </div>
                
                <!-- Scanner -->
                <div class="scan-wrapper mb-3">
                  <div id="reader"></div>
                </div>
                <!-- ปุ่มเปิดปิดกล้อง (อยู่นอกกรอบ) -->
                <div class="text-center mb-3">
                   <button id="btnCamToggle" class="btn btn-lg btn-danger rounded-pill px-5 shadow" onclick="toggleCamera()">🔴 ปิดกล้อง</button>
                </div>
                
                <div class="input-group mb-3">
                   <input type="text" id="manualInput" class="form-control" placeholder="พิมพ์รหัสแทนการสแกน...">
                   <button class="btn btn-secondary" onclick="handleManualInput()">ตกลง</button>
                </div>

                <!-- History -->
                <div class="card bg-light border-0">
                  <div class="card-body p-2">
                    <h6 class="text-muted small fw-bold mb-2">🕒 ล่าสุดในห้องนี้ (5 รายการ)</h6>
                    <div id="scanHistoryList" class="text-muted text-center small">ยังไม่มีการสแกน</div>
                  </div>
                </div>

              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- TAB 2: LIST (CRUD Student) -->
      <div class="tab-pane fade no-print" id="pills-list">
        <div class="d-flex justify-content-end mb-2">
           <button class="btn btn-success btn-sm me-1" onclick="openAddStudentModal()">+ เพิ่มรายคน</button>
           <button class="btn btn-primary btn-sm me-1" onclick="openExcelImportModal()">📥 นำเข้าโดย Excel</button>
           <button class="btn btn-danger btn-sm" onclick="deleteCurrentClass()"><i class="bi bi-trash"></i> ลบห้องนี้</button>
        </div>
        <div class="card border-0 shadow-sm">
          <div class="table-responsive" style="max-height:60vh;">
            <table class="table table-hover mb-0 table-sm align-middle">
              <thead class="table-light sticky-top"><tr><th>รหัส</th><th>ชื่อ-สกุล</th><th>เลขที่</th><th>ลบ</th></tr></thead>
              <tbody id="studentTableBody"></tbody>
            </table>
          </div>
        </div>
      </div>

      <!-- TAB 3: PRINT -->
      <div class="tab-pane fade" id="pills-print">
        <div class="card border-0 shadow-sm mb-3 no-print">
          <div class="card-body">
            <h5 class="text-primary fw-bold mb-3">พิมพ์บาร์โค้ดนักเรียน (เฉพาะห้องนี้)</h5>
            <div class="row g-2">
               <div class="col-md-6"><select id="codeType" class="form-select"><option value="BAR">Barcode</option></select></div>
               <div class="col-md-6"><button class="btn btn-primary w-100" onclick="generateCards()">บันทึกเป็นไฟล์ PDF</button></div>
            </div>
          </div>
        </div>
        <div id="printArea" class="clearfix"></div>
      </div>

      <!-- TAB 4: REPORT -->
      <div class="tab-pane fade no-print" id="pills-report">
        <div class="card border-0 shadow-sm mb-3">
          <div class="card-body">
            <h5 class="text-primary fw-bold mb-3">สรุปผล (เฉพาะห้องนี้)</h5>
            <div class="row g-2">
              <div class="col-5"><select id="reportType" class="form-select" onchange="toggleReportFilter()"><option value="activity">รายกิจกรรม</option><option value="student">รายบุคคล</option></select></div>
              <div class="col-5"><select id="reportActivitySelect" class="form-select"></select><input type="text" id="reportStudentInput" class="form-control d-none" placeholder="รหัสนักเรียน..."></div>
              <div class="col-2"><button class="btn btn-info text-white w-100" onclick="loadReport()">🔍</button></div>
            </div>
          </div>
        </div>
        <div id="reportContent"></div>
      </div>
</div>
  </div>
</div>

<div class="modal fade" id="excelModal" tabindex="-1">
  <div class="modal-dialog">
    <div class="modal-content">
      
      <!-- ส่วนหัว (Header) -->
      <div class="modal-header">
        <h6 class="modal-title">นำเข้า Excel</h6>
        <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
      </div> <!-- ปิด Header ตรงนี้ -->

      <!-- ส่วนเนื้อหา (Body) ต้องมีอันนี้ครอบครับ -->
      <div class="modal-body">
          <!-- 1. เลือกไฟล์ -->
          <div class="mb-3">
            <label class="form-label">1. เลือกไฟล์ Excel</label>
            <input type="file" id="excelFile" class="form-control" accept=".xlsx, .xls, .csv" onchange="parseExcel()">
          </div>

          <!-- 2. เลือกหน้าชีท -->
          <div id="sheetSection" class="mb-3 d-none">
            <label class="form-label">2. เลือกหน้าชีท (Sheet)</label>
            <select id="sheetSelect" class="form-select" onchange="loadSheetData()"></select>
          </div>

          <!-- 3. จับคู่คอลัมน์ -->
          <div id="mapSection" class="d-none small bg-light p-3 rounded border">
            <h6 class="fw-bold mb-3">3. จับคู่หัวตาราง</h6>
            <div class="row mb-2 align-items-center">
                <div class="col-4 text-end">รหัส :</div>
                <div class="col-8"><select id="mapId" class="form-select form-select-sm"></select></div>
            </div>
            <div class="row mb-2 align-items-center">
                <div class="col-4 text-end">ชื่อ :</div>
                <div class="col-8"><select id="mapName" class="form-select form-select-sm"></select></div>
            </div>
            <div class="row align-items-center">
                <div class="col-4 text-end">เลขที่ :</div>
                <div class="col-8"><select id="mapNum" class="form-select form-select-sm"></select></div>
            </div>
          </div>
      </div> <!-- ปิด Body ตรงนี้ -->
      
      <!-- ส่วนท้าย (Footer) -->
      <div class="modal-footer">
        <button class="btn btn-primary" id="btnImport" onclick="executeImport()" disabled>บันทึก</button>
      </div>

    </div>
  </div>
</div>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
<script>
  // STATE
  let currentClass = "";
  let allStudentsInSchool = []; // เอาไว้เช็คตอน scan
  let html5QrCode, isCameraOn, scanHistoryData=[];
  let excelData = [];
  let currentWorkbook = null; 

  // --- LOGIN ---
  function doLogin() {
    const u=document.getElementById('loginUser').value, p=document.getElementById('loginPass').value;
    if(!u||!p) return Swal.fire('Error','กรอกข้อมูลให้ครบ','error');
    toggleLoading(true);
    google.script.run.withSuccessHandler(res=>{
      toggleLoading(false);
      if(res.status==='success'){
        document.getElementById('loginSection').style.display='none';
        document.getElementById('appSection').style.display='block';
        document.getElementById('userBadge').innerText=res.name;
        initializeApp();
      }else Swal.fire('Error','รหัสผิด','error');
    }).checkLogin(u,p);
  }

const audioCtx = new (window.AudioContext || window.webkitAudioContext)();

function playBip() {
  if (audioCtx.state === 'suspended') audioCtx.resume();
  const osc = audioCtx.createOscillator();
  const gain = audioCtx.createGain();
  osc.connect(gain);
  gain.connect(audioCtx.destination);
  osc.frequency.value = 1000;
  gain.gain.value = 0.1;
  osc.start();
  osc.stop(audioCtx.currentTime + 0.1);
}

// --- เพิ่มฟังก์ชันนี้เข้าไปครับ ---
  function doLogout() {
    // 1. ปิดกล้องก่อน (ถ้าเปิดอยู่) เพื่อประหยัดแบต
    if(isCameraOn && html5QrCode) {
       html5QrCode.stop().then(() => {
          isCameraOn = false;
          document.getElementById('btnCamToggle').innerText = "🔴 ปิดกล้อง";
          document.getElementById('btnCamToggle').classList.replace('btn-danger', 'btn-success');
       }).catch(err => console.log(err));
    }

    // 2. ล้างค่ารหัสผ่าน เพื่อความปลอดภัย
    document.getElementById('loginPass').value = '';
    
    // 3. รีเซ็ตหน้าจอกลับไป Dashboard (เผื่อเขาเปิดหน้าห้องค้างไว้)
    backToDashboard();

    // 4. สลับหน้าจอ: ซ่อน App -> แสดง Login
    document.getElementById('appSection').style.display = 'none';
    
    // ต้องกำหนดเป็น flex เพื่อให้มันจัดกึ่งกลางสวยงามเหมือนตอนแรก
    document.getElementById('loginSection').style.display = 'flex'; 
  }

  function initializeApp() {
    loadClasses();
    google.script.run.withSuccessHandler(d=>{ allStudentsInSchool=d; }).getAllStudents(); // Preload for global scan check
    initScannerObj();
    document.getElementById('manualInput').addEventListener('keypress',e=>{if(e.key==='Enter')handleManualInput()});
  }

  function toggleLoading(s) { document.getElementById('loadingOverlay').style.display = s ? 'flex' : 'none'; }

  // --- NAVIGATION FLOW ---
  function loadClasses() {
    toggleLoading(true);
    google.script.run.withSuccessHandler(classes => {
      toggleLoading(false);
      const c = document.getElementById('classListContainer');
      c.innerHTML = classes.length ? '' : '<div class="text-center text-muted mt-5">ยังไม่มีห้องเรียน</div>';
      classes.forEach(name => {
        const div = document.createElement('div');
        div.className = 'col-6 col-md-4 col-lg-3';
        div.innerHTML = `<div class="card class-card h-100 shadow-sm p-3 text-center" onclick="openClass('${name}')"><h5 class="fw-bold text-dark mb-0">${name}</h5><small class="text-muted">คลิกเพื่อเข้าห้อง</small></div>`;
        c.appendChild(div);
      });
    }).getClasses();
  }

  function openClass(name) {
    currentClass = name;
    document.getElementById('appTitle').innerHTML = `🏫 ห้อง ${currentClass}`;
    document.getElementById('view-dashboard').classList.add('d-none');
    document.getElementById('view-room').classList.remove('d-none');
    document.getElementById('btnBackDashboard').classList.remove('d-none');
    
    // Load Activities & Students for this room context
    loadActivities();
    // Default to Scan tab
    const triggerFirstTabEl = document.querySelector('#pills-tabContent button[data-bs-target="#pills-scan"]');
    // startScanner(); // Optional: Start camera automatically
  }

  function backToDashboard() {
    if(isCameraOn) toggleCamera(); // Stop camera
    currentClass = "";
    document.getElementById('appTitle').innerHTML = `🏫 รายชื่อห้องเรียน`;
    document.getElementById('view-dashboard').classList.remove('d-none');
    document.getElementById('view-room').classList.add('d-none');
    document.getElementById('btnBackDashboard').classList.add('d-none');
    loadClasses(); // Refresh list
  }

  function addNewClass() {
    Swal.fire({title:'เพิ่มห้องเรียน',input:'text',inputPlaceholder:'เช่น ป.1/1',showCancelButton:true}).then(r=>{
      if(r.value) { toggleLoading(true); google.script.run.withSuccessHandler(res=>{toggleLoading(false); if(res==="Duplicate")Swal.fire('ซ้ำ'); else loadClasses();}).addClass(r.value); }
    });
  }
  
  function deleteCurrentClass() {
    Swal.fire({title:`ลบห้อง ${currentClass}?`,icon:'warning',showCancelButton:true,confirmButtonColor:'#d33'}).then(r=>{
      if(r.isConfirmed){toggleLoading(true); google.script.run.withSuccessHandler(backToDashboard).deleteClass(currentClass);}
    });
  }

  // --- ACTIVITIES ---
function loadActivities() {
  toggleLoading(true);
  // ส่ง currentClass ไปด้วย เพื่อบอกว่าขอของห้องนี้
  google.script.run.withSuccessHandler(d=>{
    let h=''; 
    d.forEach(a=>h+=`<option value="${a}">${a}</option>`);
    
    // อัปเดต Dropdown หน้าสแกน
    document.getElementById('activitySelect').innerHTML = '<option value="" disabled selected>-- เลือกกิจกรรม --</option>' + h;
    
    // อัปเดต Dropdown หน้าสรุปผล (Report)
    document.getElementById('reportActivitySelect').innerHTML = h;
  toggleLoading(false);
  }).getActivities(currentClass); // <--- ใส่ currentClass ตรงนี้
}

  function manageActivities() {
  Swal.fire({
    title: 'จัดการกิจกรรม (ห้อง ' + currentClass + ')', // โชว์ชื่อห้องหน่อย
    showDenyButton: true,
    showCancelButton: true,
    confirmButtonText: '+ เพิ่มใหม่',
    denyButtonText: '- ลบกิจกรรมที่เลือก',
    denyButtonColor: '#d33'
  }).then((result) => {
    if (result.isConfirmed) {
      // กรณีเพิ่ม
      Swal.fire({title:'ชื่อกิจกรรมใหม่',input:'text',showCancelButton:true}).then(r=>{
         if(r.value) {
            // ส่ง r.value (ชื่อกิจกรรม) และ currentClass (ชื่อห้อง)
            google.script.run.withSuccessHandler(()=>{
              loadActivities();
              Swal.fire('Saved');
            }).addActivity(r.value, currentClass); 
         }
      });
    } else if (result.isDenied) {
      // กรณีลบ
      const val = document.getElementById('activitySelect').value;
      if(!val) return Swal.fire('เลือกกิจกรรมในช่อง Dropdown ก่อนกดลบ');
      Swal.fire({title:`ลบ "${val}"?`,icon:'warning',showCancelButton:true}).then(r=>{
         if(r.isConfirmed) {
            // ส่ง val (ชื่อกิจกรรม) และ currentClass (ชื่อห้อง)
            google.script.run.withSuccessHandler(()=>{
              loadActivities();
              Swal.fire('Deleted');
            }).deleteActivity(val, currentClass);
         }
      });
    }
  });
}

  // --- SCANNER ---
  function initScannerObj() { html5QrCode = new Html5Qrcode("reader"); }
  
  function startScanner() {
    const qrboxFunction = (w, h) => { let s = Math.min(w,h)*0.7; return { width: s, height: s }; };
    html5QrCode.start({ facingMode: "environment" }, { fps: 10, qrbox: qrboxFunction, aspectRatio: 1.0 }, handleScan, {})
    .then(()=>{ isCameraOn=true; const b=document.getElementById('btnCamToggle'); b.innerText="🔴 ปิดกล้อง"; b.classList.replace('btn-success','btn-danger'); })
    .catch(err=>console.log(err));
  }
  
  function toggleCamera() {
     const btn=document.getElementById('btnCamToggle');
     if(isCameraOn) { html5QrCode.stop().then(()=>{ isCameraOn=false; btn.innerText="🟢 เปิดกล้อง"; btn.classList.replace('btn-danger','btn-success'); }); }
     else startScanner();
  }
  
  function handleManualInput() { const v=document.getElementById('manualInput').value; if(v){ handleScan(v); document.getElementById('manualInput').value=''; } }
  
  function handleScan(id) {
    const act = document.getElementById('activitySelect').value;
    if(!act) return Swal.fire('เตือน','เลือกกิจกรรมก่อน','warning');
    
    // --- จุดที่แก้ไข (1): เช็คว่ากล้องเปิดอยู่ไหม ค่อยสั่ง Pause ---
    if(isCameraOn && html5QrCode) {
        try { html5QrCode.pause(); } catch(e) { console.log(e); }
    }
    // -------------------------------------------------------

    // เล่นเสียง
    playBip();

    Swal.showLoading();
    
    google.script.run.withSuccessHandler(res=>{
      // --- จุดที่แก้ไข (2): เช็คว่ากล้องเปิดอยู่ไหม ค่อยสั่ง Resume ---
      if(isCameraOn && html5QrCode) {
          try { html5QrCode.resume(); } catch(e) { console.log(e); }
      }
      // --------------------------------------------------------
      
      if(res.status==='not_found') {
        Swal.fire({icon:'error',title:'ไม่พบข้อมูล',timer:1000,showConfirmButton:false});
      } else {
         if(res.student.class !== currentClass) {
            Swal.fire({icon:'warning', title:'ผิดห้อง!', text:`${res.student.name} อยู่ห้อง ${res.student.class} (คุณอยู่ห้อง ${currentClass})`});
         } else if(res.status==='duplicate') {
            Swal.fire({icon:'info',title:'ซ้ำ',text:`${res.student.name} บันทึกแล้ว`,timer:1000,showConfirmButton:false});
         } else {
            Swal.fire({icon:'success',title:res.student.name,text:'บันทึกแล้ว',timer:1000,showConfirmButton:false}); 
            addToHistory(res.student);
         }
      }
    }).processScan(id, act);
  }

  function clearHistory(){scanHistoryData=[];renderHistory();}
  function addToHistory(s){const t=new Date().toLocaleTimeString('th-TH',{hour:'2-digit',minute:'2-digit'});scanHistoryData.unshift({name:s.name,time:t});if(scanHistoryData.length>5)scanHistoryData.pop();renderHistory();}
  function renderHistory(){const c=document.getElementById('scanHistoryList');if(!scanHistoryData.length){c.innerHTML='รอสแกน...';return;}let h='';scanHistoryData.forEach(i=>h+=`<div class="d-flex justify-content-between border-bottom py-1"><span>${i.name}</span><span class="small">${i.time}</span></div>`);c.innerHTML=h;}

  // --- LIST & CRUD STUDENT ---
  function loadStudentsInClass() {

    toggleLoading(true);
    google.script.run.withSuccessHandler(data => {
      let h = '';
      if(!data.length) h = '<tr><td colspan="4" class="text-center text-muted">ไม่มีนักเรียน</td></tr>';
      data.forEach(s => h += `<tr><td>${s.id}</td><td>${s.name}</td><td>${s.number||'-'}</td><td><button class="btn btn-sm text-danger" onclick="delStudent('${s.id}')"><i class="bi bi-trash"></i></button></td></tr>`);
      document.getElementById('studentTableBody').innerHTML = h;
toggleLoading(false);

    }).getStudentsByClass(currentClass);
  }
  function openAddStudentModal() {
    Swal.fire({
      title: 'เพิ่มนักเรียน',
      html: `<input id="sw-id" class="swal2-input" placeholder="รหัส"><input id="sw-name" class="swal2-input" placeholder="ชื่อ"><input id="sw-num" class="swal2-input" placeholder="เลขที่">`,
      preConfirm:()=>{return{id:document.getElementById('sw-id').value,name:document.getElementById('sw-name').value,number:document.getElementById('sw-num').value}}
    }).then(r=>{ if(r.isConfirmed && r.value.id) google.script.run.withSuccessHandler(()=>{loadStudentsInClass();Swal.fire('Saved');}).saveStudentBatch([r.value],currentClass); });
  }
  function delStudent(id) { if(confirm('ลบ?')) google.script.run.withSuccessHandler(loadStudentsInClass).deleteStudent(id); }

  // --- REPORT ---
  function initReportTab(){if(!document.getElementById('reportActivitySelect').value)loadActivities();}
  function toggleReportFilter(){const t=document.getElementById('reportType').value;document.getElementById('reportActivitySelect').classList.toggle('d-none',t!=='activity');document.getElementById('reportStudentInput').classList.toggle('d-none',t!=='student');}
  function loadReport(){
    const t=document.getElementById('reportType').value;
    const v=t==='activity'?document.getElementById('reportActivitySelect').value:document.getElementById('reportStudentInput').value;
    if(!v)return;
    document.getElementById('reportContent').innerHTML='Loading...';
    // Send currentClass as filter
    google.script.run.withSuccessHandler(d=>{
      const div=document.getElementById('reportContent');
      if(d.type==='activity'){
         const p=d.present, a=d.absent;
         div.innerHTML=`<div class="row text-center mt-3"><div class="col-6 bg-success text-white p-2 rounded">มา ${p.length}</div><div class="col-6 bg-danger text-white p-2 rounded">ขาด ${a.length}</div></div>
         <div class="mt-3"><ul class="nav nav-tabs"><li class="nav-item"><a class="nav-link active" data-bs-toggle="tab" href="#tabMissing">คนขาด (${a.length})</a></li><li class="nav-item"><a class="nav-link" data-bs-toggle="tab" href="#tabPresent">คนมา (${p.length})</a></li></ul>
         <div class="tab-content bg-white border border-top-0 p-2"><div class="tab-pane active" id="tabMissing"><table class="table table-sm"><tbody>${a.map(x=>`<tr><td class="text-danger">${x.name}</td></tr>`).join('')}</tbody></table></div>
<div class="tab-pane" id="tabPresent">
    <table class="table table-sm">
        <thead>
            <tr class="table-light">
                <th>วัน-เวลา</th>
                <th>ชื่อ-สกุล</th>
            </tr>
        </thead>
        <tbody>
            ${p.map(x => `<tr>
                <td style="font-size:0.9rem;">${x.time}</td>
                <td class="text-success">${x.name}</td>
            </tr>`).join('')}
        </tbody>
    </table>
</div></div></div>`;
      } else {
         div.innerHTML=`<div class="bg-white p-3 mt-3 shadow-sm"><h5>ประวัติ: ${d.history.length} ครั้ง</h5><ul>${d.history.map(h=>`<li>${h.date} - ${h.activity}</li>`).join('')}</ul></div>`;
      }
    }).getReportData(t, v, currentClass);
  }

 // ตัวแปรเก็บสถานะฟอนต์
  let isFontLoaded = false;

  // ฟังก์ชันช่วยโหลดฟอนต์ภาษาไทย (Sarabun) จาก Google Fonts
  async function loadThaiFont() {
    if(isFontLoaded) return true;
    try {
      // ดึงไฟล์ฟอนต์ .ttf
      const response = await fetch('https://raw.githubusercontent.com/google/fonts/main/ofl/sarabun/Sarabun-Regular.ttf');
      const blob = await response.blob();
      const reader = new FileReader();
      
      return new Promise((resolve) => {
        reader.onloadend = () => {
          // ใส่ฟอนต์ลงในระบบ VFS ของ pdfmake
          const base64data = reader.result.split(',')[1];
          window.pdfMake.vfs["Sarabun-Regular.ttf"] = base64data;
          
          // ตั้งค่าฟอนต์
          window.pdfMake.fonts = {
            Sarabun: {
              normal: 'Sarabun-Regular.ttf',
              bold: 'Sarabun-Regular.ttf', // ใช้ตัวธรรมดาแทนตัวหนาไปก่อนเพื่อประหยัดการโหลด
              italics: 'Sarabun-Regular.ttf',
              bolditalics: 'Sarabun-Regular.ttf'
            },
            Roboto: {
              normal: 'Roboto-Regular.ttf',
              bold: 'Roboto-Medium.ttf',
              italics: 'Roboto-Italic.ttf',
              bolditalics: 'Roboto-MediumItalic.ttf'
            }
          };
          isFontLoaded = true;
          resolve(true);
        };
        reader.readAsDataURL(blob);
      });
    } catch(e) {
      console.error(e);
      Swal.fire('Error', 'โหลดฟอนต์ภาษาไทยไม่สำเร็จ กรุณาเช็คอินเทอร์เน็ต', 'error');
      return false;
    }
  }

  // ฟังก์ชันช่วยสร้างรูปบาร์โค้ด (Base64)
  function textToBase64Barcode(text) {
    const canvas = document.createElement("canvas");
    JsBarcode(canvas, text, { 
        format: "CODE128", 
        displayValue: false, // ไม่เอาตัวเลขของ Library (เราจะใส่เองใน PDF)
        margin: 0, 
        width: 2, 
        height: 50 
    });
    return canvas.toDataURL("image/png");
  }

   async function generateCards() {
     // 1. แสดง Loading ทันทีที่กดปุ่ม (ไม่ต้องรอ Server)
     toggleLoading(true);

     const type = document.getElementById('codeType').value;
     
     // เรียกข้อมูลจาก Google Sheets
     google.script.run.withSuccessHandler(async (data) => {
        if(data.length === 0) {
            toggleLoading(false); // ปิด Loading ถ้านักเรียนว่างเปล่า
            return Swal.fire('ข้อมูลว่างเปล่า', 'ห้องนี้ไม่มีรายชื่อนักเรียน', 'warning');
        }
        
        // 2. โหลดฟอนต์ (ถ้ายังไม่โหลด)
        await loadThaiFont();

        const pdfContent = [];
        let currentRow = [];

        // 3. วนลูปสร้างข้อมูล PDF
        data.forEach((s, index) => {
           // ... (ส่วนการจัด Layout เหมือนเดิม) ...
           const cardContent = [
             { text: '', margin: [0, 5] } 
           ];

           if(type === 'QR') {
             cardContent.push({ qr: s.id, fit: 100, alignment: 'center' });
             cardContent.push({ text: s.id, fontSize: 14, bold: true, alignment: 'center', margin: [0, 5, 0, 0] });
           } else {
cardContent.push({ 
    image: textToBase64Barcode(s.id), 
    width: 130, 
    height: 40, // <--- เพิ่มตรงนี้! บังคับให้สูง 40 เท่ากันทุกใบ
    alignment: 'center' 
});
             cardContent.push({ text: s.id, fontSize: 8, bold: true, alignment: 'center', margin: [0, 2, 0, 0] });
           }

           cardContent.push({ text: s.name, fontSize: 10, alignment: 'center', margin: [0, 2] });
           cardContent.push({ text: `ห้อง ${s.class} เลขที่ ${s.number}`, fontSize: 9, alignment: 'center', color: '#555' });
           
           currentRow.push({
             stack: cardContent,
             margin: [0, 0, 0, 20]
           });

           if (currentRow.length === 3 || index === data.length - 1) {
             while(currentRow.length < 3) {
               currentRow.push({ text: '', width: '*' });
             }
             pdfContent.push({
               columns: currentRow,
               columnGap: 7
             });
             currentRow = [];
           }
        });

        // 4. ตั้งค่า PDF
        const docDefinition = {
          content: pdfContent,
          defaultStyle: {
            font: 'Sarabun'
          },
          pageSize: 'A4',
          pageMargins: [20, 20, 20, 20],
          info: {
            title: `Barcodes_${currentClass || 'All'}`,
            author: 'NANGSYTECH'
          }
        };

        // 5. สั่งดาวน์โหลด และปิด Loading เมื่อเสร็จ
        // ใช้ callback function () => { toggleLoading(false); } เพื่อให้ปิดตอนโหลดเสร็จจริงๆ
        pdfMake.createPdf(docDefinition).download(`Barcodes_${currentClass || 'All'}.pdf`, () => {
            toggleLoading(false);
        });

     }).withFailureHandler((error) => {
        // กรณี Server Error ให้ปิด Loading ด้วย
        toggleLoading(false);
        Swal.fire('เกิดข้อผิดพลาด', error.message, 'error');
     }).getStudentsByClass(currentClass);
  }

  function openExcelImportModal(){ 
      document.getElementById('excelFile').value=''; 
      document.getElementById('sheetSection').classList.add('d-none'); // ซ่อนเลือกชีท
      document.getElementById('mapSection').classList.add('d-none');   // ซ่อนจับคู่
      document.getElementById('btnImport').disabled=true; 
      new bootstrap.Modal(document.getElementById('excelModal')).show(); 
  }


 function parseExcel() {
    const file = document.getElementById('excelFile').files[0];
    if(!file) return;

    // ซ่อนส่วนจับคู่ไปก่อน เผื่อไฟล์ใหม่
    document.getElementById('sheetSection').classList.add('d-none');
    document.getElementById('mapSection').classList.add('d-none');
    document.getElementById('btnImport').disabled = true;

    const reader = new FileReader();
    reader.onload = function(e) {
      const data = new Uint8Array(e.target.result);
      currentWorkbook = XLSX.read(data, {type: 'array'});
      
      const sheetSelect = document.getElementById('sheetSelect');
      sheetSelect.innerHTML = '';
      
      // วนลูปเอาชื่อชีททั้งหมด มาใส่ Dropdown
      currentWorkbook.SheetNames.forEach((name, index) => {
         const option = document.createElement('option');
         option.value = name;
         option.text = name;
         sheetSelect.appendChild(option);
      });

      // แสดงช่องเลือกชีท และโหลดข้อมูลชีทแรกทันที
      document.getElementById('sheetSection').classList.remove('d-none');
      if(currentWorkbook.SheetNames.length > 0) {
         loadSheetData(); 
      }
    };
    reader.readAsArrayBuffer(file);
  }

 function loadSheetData() {
      const sheetName = document.getElementById('sheetSelect').value;
      if(!sheetName || !currentWorkbook) return;

      const worksheet = currentWorkbook.Sheets[sheetName];
      // แปลงข้อมูลในชีทนั้นเป็น JSON
      excelData = XLSX.utils.sheet_to_json(worksheet, {defval: ""});
      
      if(excelData.length > 0) {
        // ดึงหัวข้อคอลัมน์มาใส่ Dropdown
        const headers = Object.keys(excelData[0]);
        
        ['mapId','mapName','mapNum'].forEach(id => {
           const sel = document.getElementById(id);
           sel.innerHTML = '<option value="">-- เลือก --</option>';
           headers.forEach(h => sel.innerHTML += `<option value="${h}">${h}</option>`);
        });
        
        // Auto Select (ถ้าชื่อตรงเป๊ะๆ)
        if(headers.includes('รหัสประจำตัว')) document.getElementById('mapId').value = 'รหัสประจำตัว';
        if(headers.includes('ชื่อ-นามสกุล')) document.getElementById('mapName').value = 'ชื่อ-นามสกุล';
        if(headers.includes('เลขที่')) document.getElementById('mapNum').value = 'เลขที่';

        // แสดงส่วนจับคู่
        document.getElementById('mapSection').classList.remove('d-none');
        document.getElementById('btnImport').disabled = false;
      } else {
        Swal.fire('ชีทว่างเปล่า', 'ไม่พบข้อมูลในหน้านี้', 'warning');
        document.getElementById('mapSection').classList.add('d-none');
      }
  }

  function executeImport(){
     const mid=document.getElementById('mapId').value, mnm=document.getElementById('mapName').value, mnu=document.getElementById('mapNum').value;
     if(!mid||!mnm)return Swal.fire('จับคู่คอลัมน์ก่อน');
     const list = excelData.map(r=>({id:String(r[mid]).trim(),name:String(r[mnm]).trim(),number:mnu?String(r[mnu]).trim():''})).filter(x=>x.id);
     toggleLoading(true); google.script.run.withSuccessHandler(()=>{toggleLoading(false); bootstrap.Modal.getInstance(document.getElementById('excelModal')).hide(); loadStudentsInClass(); Swal.fire('เรียบร้อย');}).saveStudentBatch(list, currentClass);
  }
</script>

</body>
</html>

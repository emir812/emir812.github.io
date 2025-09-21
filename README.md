<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Student Progress Tracker</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .container {
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
            width: 95%;
            max-width: 1200px;
            min-height: 90vh;
            overflow: hidden;
        }

        .login-screen {
            display: flex;
            align-items: center;
            justify-content: center;
            min-height: 90vh;
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
        }

        .login-form {
            background: white;
            padding: 40px;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            width: 400px;
            text-align: center;
        }

        .login-form h2 {
            color: #333;
            margin-bottom: 30px;
            font-size: 28px;
        }

        .form-group {
            margin-bottom: 20px;
            text-align: left;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            color: #555;
            font-weight: 500;
        }

        .form-group input {
            width: 100%;
            padding: 12px;
            border: 2px solid #e0e0e0;
            border-radius: 8px;
            font-size: 16px;
            transition: border-color 0.3s;
        }

        .form-group input:focus {
            outline: none;
            border-color: #667eea;
        }

        .btn {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 12px 30px;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            cursor: pointer;
            transition: transform 0.2s;
            width: 100%;
        }

        .btn:hover {
            transform: translateY(-2px);
        }

        .main-app {
            display: none;
        }

        .header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .header h1 {
            font-size: 24px;
        }

        .nav-tabs {
            display: flex;
            background: #f8f9fa;
            border-bottom: 2px solid #e0e0e0;
        }

        .nav-tab {
            padding: 15px 25px;
            cursor: pointer;
            border: none;
            background: none;
            font-size: 16px;
            transition: all 0.3s;
        }

        .nav-tab.active {
            background: white;
            border-bottom: 3px solid #667eea;
            color: #667eea;
            font-weight: 600;
        }

        .tab-content {
            display: none;
            padding: 30px;
        }

        .tab-content.active {
            display: block;
        }

        .student-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }

        .student-card {
            background: white;
            border: 1px solid #e0e0e0;
            border-radius: 10px;
            padding: 20px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            transition: transform 0.2s;
        }

        .student-card:hover {
            transform: translateY(-2px);
        }

        .student-name {
            font-size: 18px;
            font-weight: 600;
            margin-bottom: 15px;
            color: #333;
        }

        .tracking-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin: 10px 0;
            padding: 8px;
            background: #f8f9fa;
            border-radius: 5px;
        }

        .checkbox-group {
            display: flex;
            gap: 10px;
            align-items: center;
        }

        .checkbox-group input[type="checkbox"] {
            transform: scale(1.2);
            margin-right: 5px;
        }

        .status-good { color: #28a745; }
        .status-warning { color: #ffc107; }
        .status-bad { color: #dc3545; }

        .add-student-form {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 10px;
            margin-bottom: 30px;
        }

        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }

        .remarks-section {
            margin-top: 15px;
        }

        .remarks-section textarea {
            width: 100%;
            padding: 10px;
            border: 1px solid #e0e0e0;
            border-radius: 5px;
            resize: vertical;
            min-height: 60px;
        }

        .report {
            background: white;
            padding: 40px;
            border-radius: 10px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            margin: 20px 0;
        }

        .report-header {
            text-align: center;
            border-bottom: 2px solid #667eea;
            padding-bottom: 20px;
            margin-bottom: 30px;
        }

        .report-header h2 {
            color: #333;
            font-size: 24px;
        }

        .report-stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin: 30px 0;
        }

        .stat-card {
            text-align: center;
            padding: 20px;
            border: 1px solid #e0e0e0;
            border-radius: 8px;
        }

        .stat-number {
            font-size: 32px;
            font-weight: bold;
            color: #667eea;
        }

        .stat-label {
            color: #666;
            margin-top: 5px;
        }

        .student-report-section {
            margin: 30px 0;
            padding: 20px;
            border: 1px solid #e0e0e0;
            border-radius: 8px;
        }

        .student-report-header {
            font-size: 18px;
            font-weight: 600;
            margin-bottom: 15px;
            color: #333;
        }

        .report-item {
            display: flex;
            justify-content: space-between;
            padding: 5px 0;
            border-bottom: 1px solid #f0f0f0;
        }

        .logout-btn {
            background: rgba(255,255,255,0.2);
            color: white;
            border: 1px solid white;
        }

        .logout-btn:hover {
            background: white;
            color: #667eea;
        }

        @media print {
            .container {
                box-shadow: none;
                border-radius: 0;
            }
            
            .header, .nav-tabs, .nav-tab {
                display: none !important;
            }
            
            .tab-content.active {
                display: block !important;
            }
            
            body {
                background: white;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Login Screen -->
        <div id="loginScreen" class="login-screen">
            <div class="login-form">
                <h2>Teacher Login</h2>
                <div class="form-group">
                    <label>Username</label>
                    <input type="text" id="username" placeholder="Enter your username">
                </div>
                <div class="form-group">
                    <label>Password</label>
                    <input type="password" id="password" placeholder="Enter your password">
                </div>
                <button class="btn" onclick="login()">Login</button>
                <div style="margin-top: 20px; font-size: 14px; color: #666;">
                    Default: username = "teacher", password = "password"
                </div>
            </div>
        </div>

        <!-- Main Application -->
        <div id="mainApp" class="main-app">
            <div class="header">
                <h1>Student Progress Tracker</h1>
                <div>
                    <span id="teacherName">Welcome, Teacher</span>
                    <button class="btn logout-btn" onclick="logout()" style="margin-left: 15px; width: auto;">Logout</button>
                </div>
            </div>

            <div class="nav-tabs">
                <button class="nav-tab active" onclick="showTab('students')">Students</button>
                <button class="nav-tab" onclick="showTab('tracking')">Daily Tracking</button>
                <button class="nav-tab" onclick="showTab('reports')">Reports</button>
                <button class="nav-tab" onclick="showTab('settings')">Settings</button>
            </div>

            <!-- Students Tab -->
            <div id="studentsTab" class="tab-content active">
                <h2>Student Management</h2>
                
                <div class="add-student-form">
                    <h3>Add New Student</h3>
                    <div class="form-row">
                        <div class="form-group">
                            <label>Voornaam (First Name)</label>
                            <input type="text" id="newStudentFirstName" placeholder="Enter first name">
                        </div>
                        <div class="form-group">
                            <label>Achternaam (Last Name)</label>
                            <input type="text" id="newStudentLastName" placeholder="Enter last name">
                        </div>
                    </div>
                    <button class="btn" onclick="addStudent()" style="width: auto;">Add Student</button>
                </div>

                <div id="studentsList">
                    <!-- Students will be populated here -->
                </div>
            </div>

            <!-- Daily Tracking Tab -->
            <div id="trackingTab" class="tab-content">
                <h2>Daily Tracking - <span id="currentDate"></span></h2>
                <div id="trackingGrid" class="student-grid">
                    <!-- Tracking cards will be populated here -->
                </div>
            </div>

            <!-- Reports Tab -->
            <div id="reportsTab" class="tab-content">
                <h2>Progress Reports</h2>
                <div style="margin-bottom: 20px;">
                    <label>Report Period: </label>
                    <select id="reportPeriod">
                        <option value="30">Last 30 days</option>
                        <option value="60" selected>Last 60 days</option>
                        <option value="90">Last 90 days</option>
                    </select>
                    <button class="btn" onclick="generateReport()" style="margin-left: 10px; width: auto;">Generate Report</button>
                    <button class="btn" onclick="showPDFOptions()" style="margin-left: 10px; width: auto; background: #28a745;">Download PDF</button>
                    <button class="btn" onclick="printReport()" style="margin-left: 10px; width: auto;">Print Report</button>
                </div>
                
                <!-- PDF Download Modal -->
                <div id="pdfModal" style="display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.5); z-index: 1000;">
                    <div style="position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); background: white; padding: 30px; border-radius: 15px; width: 400px; max-height: 80vh; overflow-y: auto;">
                        <h3 style="margin-bottom: 20px; color: #333;">Select Students for PDF Report</h3>
                        
                        <div style="margin-bottom: 20px;">
                            <button class="btn" onclick="selectAllStudents()" style="width: auto; margin-right: 10px; font-size: 14px;">Select All</button>
                            <button class="btn" onclick="deselectAllStudents()" style="width: auto; background: #6c757d; font-size: 14px;">Deselect All</button>
                        </div>
                        
                        <div id="studentCheckboxes" style="max-height: 300px; overflow-y: auto; border: 1px solid #e0e0e0; border-radius: 8px; padding: 15px;">
                            <!-- Student checkboxes will be populated here -->
                        </div>
                        
                        <div style="margin-top: 20px; display: flex; justify-content: flex-end; gap: 10px;">
                            <button class="btn" onclick="closePDFModal()" style="background: #6c757d; width: auto;">Cancel</button>
                            <button class="btn" onclick="generateSelectedPDF()" style="background: #28a745; width: auto;">Generate PDF</button>
                        </div>
                    </div>
                </div>
                <div id="reportContent"></div>
            </div>

            <!-- Settings Tab -->
            <div id="settingsTab" class="tab-content">
                <h2>Settings</h2>
                <div class="add-student-form">
                    <h3>Change Login Credentials</h3>
                    <div class="form-group">
                        <label>New Username</label>
                        <input type="text" id="newUsername" placeholder="Enter new username">
                    </div>
                    <div class="form-group">
                        <label>New Password</label>
                        <input type="password" id="newPassword" placeholder="Enter new password">
                    </div>
                    <button class="btn" onclick="updateCredentials()" style="width: auto;">Update Credentials</button>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Data Storage
        let students = JSON.parse(localStorage.getItem('students') || '[]');
        let dailyRecords = JSON.parse(localStorage.getItem('dailyRecords') || '{}');
        let credentials = JSON.parse(localStorage.getItem('credentials') || '{"username": "teacher", "password": "password"}');

        // Initialize
        document.addEventListener('DOMContentLoaded', function() {
            if (students.length === 0) {
                // Add your actual students
                students = [
                    {firstName: 'Damin', lastName: 'El Mahdi'},
                    {firstName: 'Karam', lastName: 'Jebbari'},
                    {firstName: 'Hatim', lastName: 'Alhtita'},
                    {firstName: 'Anas', lastName: 'Lahboub'},
                    {firstName: 'Salim Abd-Al Rahman', lastName: 'Amri'},
                    {firstName: 'Wassim', lastName: 'Dadda'},
                    {firstName: 'Safouan', lastName: 'Elbay'},
                    {firstName: 'Amir', lastName: 'El Kharroubi'},
                    {firstName: 'Souheyb', lastName: 'El Markouchi'},
                    {firstName: 'Reyhan', lastName: 'Durrani'},
                    {firstName: 'Youssef', lastName: 'Chhiti'},
                    {firstName: 'Amin', lastName: 'Hitachi'},
                    {firstName: 'Safouan', lastName: 'El Mouhidi'},
                    {firstName: 'Ayman', lastName: 'el Bark'},
                    {firstName: 'Junaid', lastName: 'Sahmi'},
                    {firstName: 'Ayoub', lastName: 'El Mane'},
                    {firstName: 'Louay', lastName: 'Aghbal'}
                ];
                saveData();
            }
            updateCurrentDate();
            renderStudents();
            renderTracking();
        });

        function updateCurrentDate() {
            const today = new Date().toLocaleDateString('en-US', {
                weekday: 'long',
                year: 'numeric',
                month: 'long',
                day: 'numeric'
            });
            document.getElementById('currentDate').textContent = today;
        }

        function login() {
            const username = document.getElementById('username').value;
            const password = document.getElementById('password').value;
            
            if (username === credentials.username && password === credentials.password) {
                document.getElementById('loginScreen').style.display = 'none';
                document.getElementById('mainApp').style.display = 'block';
                document.getElementById('teacherName').textContent = `Welcome, ${username}`;
            } else {
                alert('Invalid credentials. Try username: "teacher", password: "password"');
            }
        }

        function logout() {
            document.getElementById('loginScreen').style.display = 'flex';
            document.getElementById('mainApp').style.display = 'none';
            document.getElementById('username').value = '';
            document.getElementById('password').value = '';
        }

        function showTab(tabName) {
            // Hide all tabs
            document.querySelectorAll('.tab-content').forEach(tab => {
                tab.classList.remove('active');
            });
            document.querySelectorAll('.nav-tab').forEach(btn => {
                btn.classList.remove('active');
            });

            // Show selected tab
            document.getElementById(tabName + 'Tab').classList.add('active');
            event.target.classList.add('active');
        }

        function addStudent() {
            const firstName = document.getElementById('newStudentFirstName').value.trim();
            const lastName = document.getElementById('newStudentLastName').value.trim();

            if (firstName && lastName) {
                students.push({firstName, lastName});
                saveData();
                renderStudents();
                renderTracking();
                
                // Clear form
                document.getElementById('newStudentFirstName').value = '';
                document.getElementById('newStudentLastName').value = '';
            } else {
                alert('Please enter both first and last name');
            }
        }

        function renderStudents() {
            const container = document.getElementById('studentsList');
            container.innerHTML = '';

            students.forEach((student, index) => {
                const card = document.createElement('div');
                card.className = 'student-card';
                card.innerHTML = `
                    <div class="student-name">${student.firstName} ${student.lastName}</div>
                    <button class="btn" onclick="removeStudent(${index})" style="background: #dc3545; width: auto;">Remove</button>
                `;
                container.appendChild(card);
            });
        }

        function removeStudent(studentIndex) {
            if (confirm('Are you sure you want to remove this student?')) {
                students.splice(studentIndex, 1);
                saveData();
                renderStudents();
                renderTracking();
            }
        }

        function renderTracking() {
            const container = document.getElementById('trackingGrid');
            const today = new Date().toDateString();
            container.innerHTML = '';

            students.forEach((student, index) => {
                const studentData = dailyRecords[today]?.[index] || {
                    present: false,
                    homeworkDone: false,
                    hasMaterials: false,
                    remarks: ''
                };

                const card = document.createElement('div');
                card.className = 'student-card';
                card.innerHTML = `
                    <div class="student-name">${student.firstName} ${student.lastName}</div>
                    
                    <div class="tracking-item">
                        <span>Present</span>
                        <div class="checkbox-group">
                            <input type="checkbox" ${studentData.present ? 'checked' : ''} 
                                   onchange="updateTracking(${index}, 'present', this.checked)">
                            <span class="${studentData.present ? 'status-good' : 'status-bad'}">
                                ${studentData.present ? '✓ Present' : '✗ Absent'}
                            </span>
                        </div>
                    </div>

                    <div class="tracking-item">
                        <span>Homework</span>
                        <div class="checkbox-group">
                            <input type="checkbox" ${studentData.homeworkDone ? 'checked' : ''} 
                                   onchange="updateTracking(${index}, 'homeworkDone', this.checked)">
                            <span class="${studentData.homeworkDone ? 'status-good' : 'status-bad'}">
                                ${studentData.homeworkDone ? '✓ Done' : '✗ Missing'}
                            </span>
                        </div>
                    </div>

                    <div class="tracking-item">
                        <span>Materials</span>
                        <div class="checkbox-group">
                            <input type="checkbox" ${studentData.hasMaterials ? 'checked' : ''} 
                                   onchange="updateTracking(${index}, 'hasMaterials', this.checked)">
                            <span class="${studentData.hasMaterials ? 'status-good' : 'status-bad'}">
                                ${studentData.hasMaterials ? '✓ Has Materials' : '✗ Missing Materials'}
                            </span>
                        </div>
                    </div>

                    <div class="remarks-section">
                        <label>Behavior Remarks:</label>
                        <textarea placeholder="Add remarks about behavior..." 
                                  onchange="updateTracking(${index}, 'remarks', this.value)">${studentData.remarks}</textarea>
                    </div>
                `;
                container.appendChild(card);
            });
        }

        function updateTracking(studentIndex, field, value) {
            const today = new Date().toDateString();
            
            if (!dailyRecords[today]) {
                dailyRecords[today] = {};
            }
            if (!dailyRecords[today][studentIndex]) {
                dailyRecords[today][studentIndex] = {
                    present: false,
                    homeworkDone: false,
                    hasMaterials: false,
                    remarks: ''
                };
            }

            dailyRecords[today][studentIndex][field] = value;
            saveData();
            renderTracking(); // Re-render to update status colors
        }

        function generateReport() {
            const days = parseInt(document.getElementById('reportPeriod').value);
            const endDate = new Date();
            const startDate = new Date(endDate - (days * 24 * 60 * 60 * 1000));

            let reportHTML = `
                <div class="report">
                    <div class="report-header">
                        <h2>Student Progress Report</h2>
                        <p>Period: ${startDate.toLocaleDateString()} - ${endDate.toLocaleDateString()}</p>
                        <p>Generated on: ${new Date().toLocaleDateString()}</p>
                    </div>
            `;

            // Calculate overall statistics
            let totalPresent = 0;
            let totalAbsent = 0;
            let totalHomeworkDone = 0;
            let totalHomeworkMissing = 0;
            let totalHasMaterials = 0;
            let totalMissingMaterials = 0;

            students.forEach((student, index) => {
                let studentPresent = 0;
                let studentAbsent = 0;
                let studentHomeworkDone = 0;
                let studentHomeworkMissing = 0;
                let studentHasMaterials = 0;
                let studentMissingMaterials = 0;
                let remarks = [];

                // Check each day in the period
                for (let d = new Date(startDate); d <= endDate; d.setDate(d.getDate() + 1)) {
                    const dateStr = d.toDateString();
                    const dayData = dailyRecords[dateStr]?.[index];
                    
                    if (dayData) {
                        if (dayData.present) studentPresent++; else studentAbsent++;
                        if (dayData.homeworkDone) studentHomeworkDone++; else studentHomeworkMissing++;
                        if (dayData.hasMaterials) studentHasMaterials++; else studentMissingMaterials++;
                        if (dayData.remarks) remarks.push(`${d.toLocaleDateString()}: ${dayData.remarks}`);
                    }
                }

                totalPresent += studentPresent;
                totalAbsent += studentAbsent;
                totalHomeworkDone += studentHomeworkDone;
                totalHomeworkMissing += studentHomeworkMissing;
                totalHasMaterials += studentHasMaterials;
                totalMissingMaterials += studentMissingMaterials;

                reportHTML += `
                    <div class="student-report-section">
                        <div class="student-report-header">${student.firstName} ${student.lastName}</div>
                        <div class="report-stats">
                            <div class="stat-card">
                                <div class="stat-number">${studentPresent}</div>
                                <div class="stat-label">Days Present</div>
                            </div>
                            <div class="stat-card">
                                <div class="stat-number">${studentAbsent}</div>
                                <div class="stat-label">Days Absent</div>
                            </div>
                            <div class="stat-card">
                                <div class="stat-number">${studentHomeworkDone}</div>
                                <div class="stat-label">Homework Done</div>
                            </div>
                            <div class="stat-card">
                                <div class="stat-number">${studentMissingMaterials}</div>
                                <div class="stat-label">Materials Missing</div>
                            </div>
                        </div>
                        ${remarks.length > 0 ? `
                            <h4>Behavior Remarks:</h4>
                            <ul>
                                ${remarks.map(remark => `<li>${remark}</li>`).join('')}
                            </ul>
                        ` : ''}
                    </div>
                `;
            });

            // Overall statistics
            reportHTML = reportHTML.replace('<div class="report-header">', `
                <div class="report-header">
            `) + `
                    <div style="margin-top: 30px;">
                        <h3>Class Overview</h3>
                        <div class="report-stats">
                            <div class="stat-card">
                                <div class="stat-number">${totalPresent}</div>
                                <div class="stat-label">Total Present</div>
                            </div>
                            <div class="stat-card">
                                <div class="stat-number">${totalAbsent}</div>
                                <div class="stat-label">Total Absent</div>
                            </div>
                            <div class="stat-card">
                                <div class="stat-number">${totalHomeworkDone}</div>
                                <div class="stat-label">Homework Done</div>
                            </div>
                            <div class="stat-card">
                                <div class="stat-number">${totalMissingMaterials}</div>
                                <div class="stat-label">Materials Missing</div>
                            </div>
                        </div>
                    </div>
                </div>
            `;

            document.getElementById('reportContent').innerHTML = reportHTML;
        }

        function printReport() {
            window.print();
        }

        function showPDFOptions() {
            const modal = document.getElementById('pdfModal');
            const checkboxContainer = document.getElementById('studentCheckboxes');
            
            // Clear previous checkboxes
            checkboxContainer.innerHTML = '';
            
            // Create checkboxes for each student
            students.forEach((student, index) => {
                const checkboxDiv = document.createElement('div');
                checkboxDiv.style.cssText = 'margin: 10px 0; padding: 8px; border-radius: 5px; background: #f8f9fa;';
                checkboxDiv.innerHTML = `
                    <label style="display: flex; align-items: center; cursor: pointer;">
                        <input type="checkbox" value="${index}" style="margin-right: 10px; transform: scale(1.2);">
                        <span style="font-weight: 500;">${student.firstName} ${student.lastName}</span>
                    </label>
                `;
                checkboxContainer.appendChild(checkboxDiv);
            });
            
            modal.style.display = 'block';
        }

        function closePDFModal() {
            document.getElementById('pdfModal').style.display = 'none';
        }

        function selectAllStudents() {
            const checkboxes = document.querySelectorAll('#studentCheckboxes input[type="checkbox"]');
            checkboxes.forEach(cb => cb.checked = true);
        }

        function deselectAllStudents() {
            const checkboxes = document.querySelectorAll('#studentCheckboxes input[type="checkbox"]');
            checkboxes.forEach(cb => cb.checked = false);
        }

        function generateSelectedPDF() {
            const checkedBoxes = document.querySelectorAll('#studentCheckboxes input[type="checkbox"]:checked');
            const selectedIndices = Array.from(checkedBoxes).map(cb => parseInt(cb.value));
            
            if (selectedIndices.length === 0) {
                alert('Please select at least one student.');
                return;
            }
            
            generatePDF(selectedIndices);
            closePDFModal();
        }

        function generatePDF(selectedStudentIndices = null) {
            const { jsPDF } = window.jspdf;
            const doc = new jsPDF();
            const days = parseInt(document.getElementById('reportPeriod').value);
            const endDate = new Date();
            const startDate = new Date(endDate - (days * 24 * 60 * 60 * 1000));

            // If no specific students selected, use all students
            const studentsToInclude = selectedStudentIndices ? 
                students.filter((student, index) => selectedStudentIndices.includes(index)) : 
                students;

            // Set up fonts and colors
            doc.setFontSize(20);
            doc.setTextColor(102, 126, 234); // Blue color
            
            // Header
            const reportTitle = selectedStudentIndices && selectedStudentIndices.length === 1 ? 
                'Individual Student Progress Report' : 'Student Progress Report';
            doc.text(reportTitle, 105, 20, { align: 'center' });
            
            doc.setFontSize(12);
            doc.setTextColor(0, 0, 0);
            doc.text(`Period: ${startDate.toLocaleDateString()} - ${endDate.toLocaleDateString()}`, 105, 30, { align: 'center' });
            doc.text(`Generated on: ${new Date().toLocaleDateString()}`, 105, 36, { align: 'center' });
            
            // Add a line separator
            doc.setDrawColor(102, 126, 234);
            doc.setLineWidth(0.5);
            doc.line(20, 42, 190, 42);

            let yPosition = 55;

            // If multiple students selected, show class overview
            if (!selectedStudentIndices || selectedStudentIndices.length > 1) {
                // Calculate overall statistics for selected students
                let totalPresent = 0;
                let totalAbsent = 0;
                let totalHomeworkDone = 0;
                let totalHomeworkMissing = 0;
                let totalHasMaterials = 0;
                let totalMissingMaterials = 0;

                studentsToInclude.forEach((student, originalIndex) => {
                    const studentIndex = selectedStudentIndices ? 
                        students.findIndex(s => s.firstName === student.firstName && s.lastName === student.lastName) : 
                        originalIndex;
                        
                    let studentPresent = 0;
                    let studentAbsent = 0;
                    let studentHomeworkDone = 0;
                    let studentHomeworkMissing = 0;
                    let studentHasMaterials = 0;
                    let studentMissingMaterials = 0;

                    // Check each day in the period
                    for (let d = new Date(startDate); d <= endDate; d.setDate(d.getDate() + 1)) {
                        const dateStr = d.toDateString();
                        const dayData = dailyRecords[dateStr]?.[studentIndex];
                        
                        if (dayData) {
                            if (dayData.present) studentPresent++; else studentAbsent++;
                            if (dayData.homeworkDone) studentHomeworkDone++; else studentHomeworkMissing++;
                            if (dayData.hasMaterials) studentHasMaterials++; else studentMissingMaterials++;
                        }
                    }

                    totalPresent += studentPresent;
                    totalAbsent += studentAbsent;
                    totalHomeworkDone += studentHomeworkDone;
                    totalHomeworkMissing += studentHomeworkMissing;
                    totalHasMaterials += studentHasMaterials;
                    totalMissingMaterials += studentMissingMaterials;
                });

                // Class Overview Section
                doc.setFontSize(16);
                doc.setTextColor(102, 126, 234);
                doc.text(`Overview (${studentsToInclude.length} student${studentsToInclude.length > 1 ? 's' : ''})`, 20, yPosition);
                yPosition += 10;

                // Overall statistics box
                doc.setFillColor(248, 249, 250);
                doc.rect(20, yPosition, 170, 25, 'F');
                doc.setDrawColor(224, 224, 224);
                doc.rect(20, yPosition, 170, 25, 'S');

                doc.setFontSize(12);
                doc.setTextColor(0, 0, 0);
                doc.text(`Total Present: ${totalPresent}`, 25, yPosition + 8);
                doc.text(`Total Absent: ${totalAbsent}`, 25, yPosition + 16);
                doc.text(`Homework Done: ${totalHomeworkDone}`, 105, yPosition + 8);
                doc.text(`Materials Missing: ${totalMissingMaterials}`, 105, yPosition + 16);

                yPosition += 35;
            }

            // Individual Student Reports
            doc.setFontSize(16);
            doc.setTextColor(102, 126, 234);
            const sectionTitle = selectedStudentIndices && selectedStudentIndices.length === 1 ? 
                'Student Report' : 'Individual Student Reports';
            doc.text(sectionTitle, 20, yPosition);
            yPosition += 10;

            studentsToInclude.forEach((student) => {
                // Find the original index of this student
                const studentIndex = students.findIndex(s => s.firstName === student.firstName && s.lastName === student.lastName);
                
                // Check if we need a new page
                if (yPosition > 250) {
                    doc.addPage();
                    yPosition = 20;
                }

                let studentPresent = 0;
                let studentAbsent = 0;
                let studentHomeworkDone = 0;
                let studentHomeworkMissing = 0;
                let studentHasMaterials = 0;
                let studentMissingMaterials = 0;
                let remarks = [];

                // Check each day in the period
                for (let d = new Date(startDate); d <= endDate; d.setDate(d.getDate() + 1)) {
                    const dateStr = d.toDateString();
                    const dayData = dailyRecords[dateStr]?.[studentIndex];
                    
                    if (dayData) {
                        if (dayData.present) studentPresent++; else studentAbsent++;
                        if (dayData.homeworkDone) studentHomeworkDone++; else studentHomeworkMissing++;
                        if (dayData.hasMaterials) studentHasMaterials++; else studentMissingMaterials++;
                        if (dayData.remarks && dayData.remarks.trim()) {
                            remarks.push(`${d.toLocaleDateString()}: ${dayData.remarks}`);
                        }
                    }
                }

                // Student name
                doc.setFontSize(14);
                doc.setTextColor(51, 51, 51);
                doc.text(`${student.firstName} ${student.lastName}`, 20, yPosition);
                yPosition += 8;

                // Student statistics box
                doc.setFillColor(255, 255, 255);
                doc.rect(20, yPosition, 170, 20, 'F');
                doc.setDrawColor(224, 224, 224);
                doc.rect(20, yPosition, 170, 20, 'S');

                doc.setFontSize(10);
                doc.setTextColor(0, 0, 0);
                doc.text(`Present: ${studentPresent}`, 25, yPosition + 6);
                doc.text(`Absent: ${studentAbsent}`, 25, yPosition + 12);
                doc.text(`Homework: ${studentHomeworkDone}`, 70, yPosition + 6);
                doc.text(`Missing HW: ${studentHomeworkMissing}`, 70, yPosition + 12);
                doc.text(`Has Materials: ${studentHasMaterials}`, 125, yPosition + 6);
                doc.text(`Missing Mat: ${studentMissingMaterials}`, 125, yPosition + 12);

                yPosition += 25;

                // Behavior remarks
                if (remarks.length > 0) {
                    doc.setFontSize(11);
                    doc.setTextColor(102, 126, 234);
                    doc.text('Behavior Remarks:', 20, yPosition);
                    yPosition += 6;

                    doc.setFontSize(9);
                    doc.setTextColor(51, 51, 51);
                    
                    remarks.forEach(remark => {
                        // Check if we need a new page for remarks
                        if (yPosition > 280) {
                            doc.addPage();
                            yPosition = 20;
                        }
                        
                        // Split long remarks into multiple lines
                        const lines = doc.splitTextToSize(remark, 170);
                        lines.forEach(line => {
                            doc.text(`• ${line}`, 25, yPosition);
                            yPosition += 4;
                        });
                        yPosition += 2;
                    });
                } else {
                    doc.setFontSize(10);
                    doc.setTextColor(128, 128, 128);
                    doc.text('No behavioral remarks recorded for this period.', 25, yPosition);
                    yPosition += 8;
                }

                yPosition += 10; // Space between students
            });

            // Footer
            const pageCount = doc.internal.getNumberOfPages();
            for (let i = 1; i <= pageCount; i++) {
                doc.setPage(i);
                doc.setFontSize(8);
                doc.setTextColor(128, 128, 128);
                doc.text(`Page ${i} of ${pageCount}`, 105, 290, { align: 'center' });
                doc.text('Generated by Student Progress Tracker', 105, 295, { align: 'center' });
            }

            // Generate filename based on selection
            let filename;
            if (selectedStudentIndices && selectedStudentIndices.length === 1) {
                const student = studentsToInclude[0];
                filename = `${student.firstName}_${student.lastName}_Progress_Report_${startDate.toISOString().split('T')[0]}_to_${endDate.toISOString().split('T')[0]}.pdf`;
            } else {
                filename = `Student_Progress_Report_${startDate.toISOString().split('T')[0]}_to_${endDate.toISOString().split('T')[0]}.pdf`;
            }

            // Save the PDF
            doc.save(filename);
        }

        function updateCredentials() {
            const newUsername = document.getElementById('newUsername').value.trim();
            const newPassword = document.getElementById('newPassword').value.trim();

            if (newUsername && newPassword) {
                credentials.username = newUsername;
                credentials.password = newPassword;
                localStorage.setItem('credentials', JSON.stringify(credentials));
                
                document.getElementById('newUsername').value = '';
                document.getElementById('newPassword').value = '';
                
                alert('Credentials updated successfully! Please login again.');
                logout();
            } else {
                alert('Please enter both username and password');
            }
        }

        function saveData() {
            localStorage.setItem('students', JSON.stringify(students));
            localStorage.setItem('dailyRecords', JSON.stringify(dailyRecords));
        }
    </script>
</body>
</html>

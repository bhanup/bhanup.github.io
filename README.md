<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Material Library - BOM Management</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary-color: #2563eb;
            --primary-hover: #1d4ed8;
            --success-color: #10b981;
            --danger-color: #ef4444;
            --warning-color: #f59e0b;
            --bg-color: #f8fafc;
            --card-bg: #ffffff;
            --text-primary: #1e293b;
            --text-secondary: #64748b;
            --border-color: #e2e8f0;
            --shadow: 0 1px 3px 0 rgb(0 0 0 / 0.1);
            --shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1);
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
            color: var(--text-primary);
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
        }

        .header {
            background: var(--card-bg);
            padding: 30px;
            border-radius: 12px;
            margin-bottom: 20px;
            box-shadow: var(--shadow-lg);
        }

        .header h1 {
            font-size: 32px;
            margin-bottom: 8px;
            color: var(--primary-color);
        }

        .header p {
            color: var(--text-secondary);
            font-size: 16px;
        }

        .config-section {
            background: #fff3cd;
            border: 2px solid var(--warning-color);
            padding: 20px;
            border-radius: 8px;
            margin-bottom: 20px;
        }

        .config-section h3 {
            color: var(--warning-color);
            margin-bottom: 10px;
        }

        .config-form {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }

        .main-grid {
            display: grid;
            grid-template-columns: 1fr 2fr;
            gap: 20px;
            margin-bottom: 20px;
        }

        @media (max-width: 1024px) {
            .main-grid {
                grid-template-columns: 1fr;
            }
        }

        .card {
            background: var(--card-bg);
            padding: 30px;
            border-radius: 12px;
            box-shadow: var(--shadow-lg);
        }

        .card h2 {
            font-size: 24px;
            margin-bottom: 20px;
            color: var(--text-primary);
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            color: var(--text-primary);
            font-size: 14px;
        }

        .form-group input,
        .form-group select,
        .form-group textarea {
            width: 100%;
            padding: 12px;
            border: 2px solid var(--border-color);
            border-radius: 8px;
            font-size: 14px;
            transition: all 0.3s;
            font-family: inherit;
        }

        .form-group input:focus,
        .form-group select:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--primary-color);
            box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.1);
        }

        .form-group textarea {
            resize: vertical;
            min-height: 80px;
        }

        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
        }

        @media (max-width: 768px) {
            .form-row {
                grid-template-columns: 1fr;
            }
        }

        .btn {
            padding: 12px 24px;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            justify-content: center;
        }

        .btn-primary {
            background: var(--primary-color);
            color: white;
        }

        .btn-primary:hover {
            background: var(--primary-hover);
            transform: translateY(-2px);
            box-shadow: var(--shadow-lg);
        }

        .btn-primary:disabled {
            background: var(--text-secondary);
            cursor: not-allowed;
            transform: none;
        }

        .btn-success {
            background: var(--success-color);
            color: white;
        }

        .btn-block {
            width: 100%;
        }

        .search-box {
            position: relative;
            margin-bottom: 20px;
        }

        .search-box input {
            width: 100%;
            padding: 14px 45px 14px 45px;
            border: 2px solid var(--border-color);
            border-radius: 8px;
            font-size: 16px;
        }

        .search-box::before {
            content: "🔍";
            position: absolute;
            left: 15px;
            top: 50%;
            transform: translateY(-50%);
            font-size: 18px;
        }

        .filter-section {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }

        .filter-section select {
            padding: 10px 15px;
            border: 2px solid var(--border-color);
            border-radius: 8px;
            font-size: 14px;
            background: white;
            cursor: pointer;
        }

        .materials-list {
            max-height: 600px;
            overflow-y: auto;
        }

        .material-item {
            background: var(--bg-color);
            padding: 20px;
            border-radius: 8px;
            margin-bottom: 15px;
            border: 2px solid var(--border-color);
            transition: all 0.3s;
        }

        .material-item:hover {
            border-color: var(--primary-color);
            box-shadow: var(--shadow);
        }

        .material-header {
            display: flex;
            justify-content: space-between;
            align-items: start;
            margin-bottom: 12px;
        }

        .material-id {
            font-weight: 700;
            color: var(--primary-color);
            font-size: 16px;
        }

        .material-name {
            font-weight: 600;
            font-size: 18px;
            margin-bottom: 8px;
            color: var(--text-primary);
        }

        .material-details {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 10px;
            color: var(--text-secondary);
            font-size: 14px;
        }

        .material-detail-item {
            display: flex;
            gap: 5px;
        }

        .material-detail-label {
            font-weight: 600;
        }

        .badge {
            display: inline-block;
            padding: 4px 12px;
            border-radius: 12px;
            font-size: 12px;
            font-weight: 600;
        }

        .badge-category {
            background: #dbeafe;
            color: #1e40af;
        }

        .alert {
            padding: 16px;
            border-radius: 8px;
            margin-bottom: 20px;
            font-weight: 500;
        }

        .alert-success {
            background: #d1fae5;
            color: #065f46;
            border: 2px solid var(--success-color);
        }

        .alert-error {
            background: #fee2e2;
            color: #991b1b;
            border: 2px solid var(--danger-color);
        }

        .alert-info {
            background: #dbeafe;
            color: #1e40af;
            border: 2px solid var(--primary-color);
        }

        .loading {
            display: inline-block;
            width: 16px;
            height: 16px;
            border: 3px solid rgba(255,255,255,.3);
            border-radius: 50%;
            border-top-color: white;
            animation: spin 1s ease-in-out infinite;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        .stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 15px;
            margin-bottom: 20px;
        }

        .stat-card {
            background: linear-gradient(135deg, var(--primary-color), var(--primary-hover));
            color: white;
            padding: 20px;
            border-radius: 8px;
            text-align: center;
        }

        .stat-value {
            font-size: 32px;
            font-weight: 700;
            margin-bottom: 5px;
        }

        .stat-label {
            font-size: 14px;
            opacity: 0.9;
        }

        .empty-state {
            text-align: center;
            padding: 60px 20px;
            color: var(--text-secondary);
        }

        .empty-state svg {
            width: 100px;
            height: 100px;
            margin-bottom: 20px;
            opacity: 0.5;
        }

        .required {
            color: var(--danger-color);
        }

        .btn-icon {
            background: none;
            border: none;
            cursor: pointer;
            padding: 8px;
            border-radius: 4px;
            transition: all 0.2s;
        }

        .btn-icon:hover {
            background: var(--border-color);
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>📦 Material Library</h1>
            <p>Bill of Materials Management System</p>
        </div>

        <!-- Configuration Section -->
        <div class="config-section" id="configSection">
            <h3>⚙️ Setup Required</h3>
            <p style="margin-bottom: 15px;">Enter your Google Apps Script Web App URL to connect to Google Sheets:</p>
            <div class="config-form">
                <input 
                    type="text" 
                    id="scriptUrl" 
                    placeholder="https://script.google.com/macros/s/YOUR_SCRIPT_ID/exec"
                    style="flex: 1; min-width: 300px;"
                />
                <button class="btn btn-success" onclick="saveConfig()">Save Configuration</button>
                <button class="btn btn-primary" onclick="testCORS()">Test CORS</button>
            </div>
        </div>

        <div id="alertContainer"></div>

        <div class="main-grid">
            <!-- Create Material Form -->
            <div class="card">
                <h2>➕ Create Material</h2>
                <form id="materialForm">
                    <div class="form-group">
                        <label>Material ID / Part Number <span class="required">*</span></label>
                        <input type="text" id="materialId" required placeholder="e.g., MAT-001">
                    </div>

                    <div class="form-group">
                        <label>Material Name <span class="required">*</span></label>
                        <input type="text" id="materialName" required placeholder="e.g., Steel Plate">
                    </div>

                    <div class="form-group">
                        <label>Category <span class="required">*</span></label>
                        <select id="category" required>
                            <option value="">Select Category</option>
                            <option value="Raw Materials">Raw Materials</option>
                            <option value="Components">Components</option>
                            <option value="Fasteners">Fasteners</option>
                            <option value="Electronics">Electronics</option>
                            <option value="Packaging">Packaging</option>
                            <option value="Consumables">Consumables</option>
                            <option value="Tools">Tools</option>
                            <option value="Other">Other</option>
                        </select>
                    </div>

                    <div class="form-row">
                        <div class="form-group">
                            <label>Unit of Measure <span class="required">*</span></label>
                            <select id="unitOfMeasure" required>
                                <option value="">Select Unit</option>
                                <option value="EA">EA (Each)</option>
                                <option value="PC">PC (Piece)</option>
                                <option value="KG">KG (Kilogram)</option>
                                <option value="G">G (Gram)</option>
                                <option value="M">M (Meter)</option>
                                <option value="CM">CM (Centimeter)</option>
                                <option value="L">L (Liter)</option>
                                <option value="ML">ML (Milliliter)</option>
                                <option value="FT">FT (Feet)</option>
                                <option value="IN">IN (Inch)</option>
                                <option value="BOX">BOX</option>
                                <option value="SET">SET</option>
                            </select>
                        </div>

                        <div class="form-group">
                            <label>Unit Price</label>
                            <input type="number" id="unitPrice" step="0.01" min="0" placeholder="0.00">
                        </div>
                    </div>

                    <div class="form-group">
                        <label>Supplier</label>
                        <input type="text" id="supplier" placeholder="e.g., ABC Corporation">
                    </div>

                    <div class="form-group">
                        <label>Specifications</label>
                        <textarea id="specifications" placeholder="Enter material specifications, dimensions, or other details..."></textarea>
                    </div>

                    <div class="form-group">
                        <label>Notes</label>
                        <textarea id="notes" placeholder="Additional notes or comments..."></textarea>
                    </div>

                    <button type="submit" class="btn btn-primary btn-block">
                        <span>Add Material</span>
                    </button>
                </form>
            </div>

            <!-- Materials List -->
            <div class="card">
                <h2>📋 Materials Database</h2>
                
                <div class="stats" id="statsContainer">
                    <div class="stat-card">
                        <div class="stat-value" id="totalMaterials">0</div>
                        <div class="stat-label">Total Materials</div>
                    </div>
                    <div class="stat-card" style="background: linear-gradient(135deg, #10b981, #059669);">
                        <div class="stat-value" id="categoriesCount">0</div>
                        <div class="stat-label">Categories</div>
                    </div>
                </div>

                <div class="search-box">
                    <input 
                        type="text" 
                        id="searchInput" 
                        placeholder="Search materials by ID, name, or supplier..." 
                        oninput="filterMaterials()"
                    />
                </div>

                <div class="filter-section">
                    <select id="categoryFilter" onchange="filterMaterials()">
                        <option value="">All Categories</option>
                        <option value="Raw Materials">Raw Materials</option>
                        <option value="Components">Components</option>
                        <option value="Fasteners">Fasteners</option>
                        <option value="Electronics">Electronics</option>
                        <option value="Packaging">Packaging</option>
                        <option value="Consumables">Consumables</option>
                        <option value="Tools">Tools</option>
                        <option value="Other">Other</option>
                    </select>
                    <button class="btn btn-primary" onclick="loadMaterials()">🔄 Refresh</button>
                </div>

                <div class="materials-list" id="materialsList">
                    <div class="empty-state">
                        <div style="font-size: 64px;">📦</div>
                        <h3>No materials found</h3>
                        <p>Create your first material or load existing materials from Google Sheets</p>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Global variables
        let materials = [];
        let scriptUrl = localStorage.getItem('scriptUrl') || 'https://script.google.com/macros/s/AKfycbx_8ebZKcDX8ihD4EkcJlPwjsklmeLH4lgiJGlzc5DsXLz898qxPLpeQLEChfdBzXlVtQ/exec';

        // Initialize app
        document.addEventListener('DOMContentLoaded', function() {
            if (scriptUrl) {
                document.getElementById('scriptUrl').value = scriptUrl;
                document.getElementById('configSection').style.display = 'none';
                loadMaterials();
            }

            // Setup form submission
            document.getElementById('materialForm').addEventListener('submit', handleSubmit);
        });

        // Save configuration
        function saveConfig() {
            const url = document.getElementById('scriptUrl').value.trim();
            if (!url) {
                showAlert('Please enter a valid URL', 'error');
                return;
            }
            localStorage.setItem('scriptUrl', url);
            scriptUrl = url;
            document.getElementById('configSection').style.display = 'none';
            showAlert('Configuration saved successfully!', 'success');
            loadMaterials();
        }

        // Test CORS connection
        async function testCORS() {
            const url = document.getElementById('scriptUrl').value.trim() || scriptUrl;
            if (!url) {
                showAlert('Please enter a Google Apps Script URL first', 'error');
                return;
            }

            showAlert('Testing CORS connection...', 'info');

            try {
                const response = await fetch(url + '?action=testCORS', {
                    cache: 'no-store'
                });
                const data = await response.json();
                
                if (data.success) {
                    showAlert('✅ SUCCESS! ' + data.message, 'success');
                } else {
                    showAlert('❌ Test failed: ' + data.message, 'error');
                }
            } catch (error) {
                console.error('CORS Test Error:', error);
                showAlert('❌ CORS Error: ' + error.message + ' - Make sure you redeployed the Google Apps Script with the updated code!', 'error');
            }
        }

        // Handle form submission
        async function handleSubmit(e) {
            e.preventDefault();
            
            if (!scriptUrl) {
                showAlert('Please configure Google Apps Script URL first', 'error');
                return;
            }

            const material = {
                materialId: document.getElementById('materialId').value,
                materialName: document.getElementById('materialName').value,
                category: document.getElementById('category').value,
                unitOfMeasure: document.getElementById('unitOfMeasure').value,
                unitPrice: document.getElementById('unitPrice').value || '0',
                supplier: document.getElementById('supplier').value,
                specifications: document.getElementById('specifications').value,
                notes: document.getElementById('notes').value,
                createdDate: new Date().toISOString()
            };

            // Check for duplicate material ID
            if (materials.some(m => m.materialId === material.materialId)) {
                showAlert('Material ID already exists!', 'error');
                return;
            }

            const submitBtn = document.querySelector('#materialForm button[type="submit"]');
            submitBtn.disabled = true;
            submitBtn.innerHTML = '<span class="loading"></span> Adding...';

            try {
                const response = await fetch(scriptUrl, {
                    method: 'POST',
                    body: JSON.stringify({
                        action: 'addMaterial',
                        material: material
                    })
                });

                const data = await response.json();
                
                if (data.success) {
                    showAlert('Material added successfully!', 'success');
                    document.getElementById('materialForm').reset();
                    
                    // Wait a moment then reload
                    setTimeout(() => {
                        loadMaterials();
                    }, 500);
                } else {
                    showAlert('Error: ' + (data.message || 'Unknown error'), 'error');
                }

            } catch (error) {
                console.error('Error:', error);
                showAlert('Error adding material. Please check your configuration and ensure the Google Apps Script is properly deployed.', 'error');
            } finally {
                submitBtn.disabled = false;
                submitBtn.innerHTML = '<span>Add Material</span>';
            }
        }

        // Load materials from Google Sheets
        async function loadMaterials() {
            if (!scriptUrl) {
                showAlert('Please configure Google Apps Script URL first', 'error');
                return;
            }

            try {
                const response = await fetch(scriptUrl + '?action=getMaterials');
                const data = await response.json();
                
                if (data.success) {
                    materials = data.materials || [];
                    displayMaterials(materials);
                    updateStats();
                    showAlert('Materials loaded successfully!', 'success');
                } else {
                    showAlert('Error loading materials: ' + (data.message || 'Unknown error'), 'error');
                }
            } catch (error) {
                console.error('Error:', error);
                showAlert('Error loading materials. Please check your configuration.', 'error');
            }
        }

        // Display materials
        function displayMaterials(materialsToDisplay) {
            const container = document.getElementById('materialsList');
            
            if (materialsToDisplay.length === 0) {
                container.innerHTML = `
                    <div class="empty-state">
                        <div style="font-size: 64px;">📦</div>
                        <h3>No materials found</h3>
                        <p>Create your first material or adjust your search filters</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = materialsToDisplay.map(material => `
                <div class="material-item">
                    <div class="material-header">
                        <div>
                            <div class="material-id">${escapeHtml(material.materialId)}</div>
                            <div class="material-name">${escapeHtml(material.materialName)}</div>
                        </div>
                        <span class="badge badge-category">${escapeHtml(material.category)}</span>
                    </div>
                    <div class="material-details">
                        <div class="material-detail-item">
                            <span class="material-detail-label">Unit:</span>
                            <span>${escapeHtml(material.unitOfMeasure)}</span>
                        </div>
                        <div class="material-detail-item">
                            <span class="material-detail-label">Price:</span>
                            <span>$${parseFloat(material.unitPrice || 0).toFixed(2)}</span>
                        </div>
                        ${material.supplier ? `
                        <div class="material-detail-item">
                            <span class="material-detail-label">Supplier:</span>
                            <span>${escapeHtml(material.supplier)}</span>
                        </div>
                        ` : ''}
                    </div>
                    ${material.specifications ? `
                        <div style="margin-top: 10px; padding-top: 10px; border-top: 1px solid var(--border-color); font-size: 13px; color: var(--text-secondary);">
                            <strong>Specs:</strong> ${escapeHtml(material.specifications)}
                        </div>
                    ` : ''}
                    ${material.notes ? `
                        <div style="margin-top: 8px; font-size: 13px; color: var(--text-secondary);">
                            <strong>Notes:</strong> ${escapeHtml(material.notes)}
                        </div>
                    ` : ''}
                </div>
            `).join('');
        }

        // Filter materials
        function filterMaterials() {
            const searchTerm = document.getElementById('searchInput').value.toLowerCase();
            const categoryFilter = document.getElementById('categoryFilter').value;

            let filtered = materials.filter(material => {
                const matchesSearch = !searchTerm || 
                    material.materialId.toLowerCase().includes(searchTerm) ||
                    material.materialName.toLowerCase().includes(searchTerm) ||
                    (material.supplier && material.supplier.toLowerCase().includes(searchTerm)) ||
                    (material.specifications && material.specifications.toLowerCase().includes(searchTerm));

                const matchesCategory = !categoryFilter || material.category === categoryFilter;

                return matchesSearch && matchesCategory;
            });

            displayMaterials(filtered);
        }

        // Update statistics
        function updateStats() {
            document.getElementById('totalMaterials').textContent = materials.length;
            const uniqueCategories = new Set(materials.map(m => m.category));
            document.getElementById('categoriesCount').textContent = uniqueCategories.size;
        }

        // Show alert
        function showAlert(message, type) {
            const container = document.getElementById('alertContainer');
            const alert = document.createElement('div');
            alert.className = `alert alert-${type}`;
            alert.textContent = message;
            container.appendChild(alert);

            setTimeout(() => {
                alert.remove();
            }, 5000);
        }

        // Escape HTML to prevent XSS
        function escapeHtml(text) {
            const div = document.createElement('div');
            div.textContent = text;
            return div.innerHTML;
        }
    </script>
</body>
</html>


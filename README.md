# Jobcard

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Job Card Assistant</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Lucide Icons for a modern look -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        body { font-family: 'Inter', sans-serif; -webkit-tap-highlight-color: transparent; }
        
        /* Smooth fade transitions */
        .fade-enter { opacity: 0; transform: translateY(10px); }
        .fade-enter-active { opacity: 1; transform: translateY(0); transition: opacity 0.3s ease, transform 0.3s ease; }
        .hidden { display: none !important; }

        /* Spinner styles */
        .spinner {
            border: 3px solid rgba(229, 231, 235, 0.5);
            width: 24px; height: 24px;
            border-radius: 50%;
            border-left-color: #4f46e5;
            animation: spin 1s ease infinite;
        }
        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }

        /* Camera mirroring logic */
        video#camera-feed.mirrored, img#snapshot-preview.mirrored { transform: scaleX(-1); }
    </style>
</head>
<body class="bg-gray-50 text-gray-800 min-h-screen flex flex-col">

    <!-- Navbar / Header -->
    <nav class="bg-white border-b border-gray-200 px-4 py-3 sticky top-0 z-30 shadow-sm">
        <div class="max-w-2xl mx-auto flex justify-between items-center">
            <div class="flex items-center space-x-2">
                <div class="bg-indigo-600 text-white p-1.5 rounded-lg">
                    <i data-lucide="scan-line" class="w-5 h-5"></i>
                </div>
                <h1 class="text-lg font-bold text-gray-900 tracking-tight">Job Card AI</h1>
            </div>
            <button id="share-app-button" class="text-gray-500 hover:text-indigo-600 transition-colors p-2 rounded-full hover:bg-gray-100">
                <i data-lucide="share-2" class="w-5 h-5"></i>
            </button>
        </div>
    </nav>

    <!-- Main Content -->
    <main class="flex-grow p-4 w-full max-w-2xl mx-auto">
        
        <!-- Welcome / Upload State -->
        <div id="upload-section" class="flex flex-col items-center justify-center min-h-[60vh] space-y-6 fade-enter-active">
            <div class="text-center space-y-2 mb-4">
                <h2 class="text-2xl font-bold text-gray-900">Scan a Job Card</h2>
                <p class="text-gray-500 text-sm">Take a photo or upload to auto-fill invoice details.</p>
            </div>

            <div class="grid grid-cols-2 gap-4 w-full">
                <!-- Camera Button -->
                <button id="take-photo-btn" class="flex flex-col items-center justify-center p-6 bg-white border border-gray-200 rounded-2xl shadow-sm active:scale-95 transition-all hover:border-indigo-500 hover:shadow-md group">
                    <div class="bg-indigo-50 text-indigo-600 p-4 rounded-full mb-3 group-hover:bg-indigo-100 transition-colors">
                        <i data-lucide="camera" class="w-8 h-8"></i>
                    </div>
                    <span class="font-semibold text-gray-900">Camera</span>
                </button>

                <!-- Upload Button -->
                <button id="upload-file-btn" class="flex flex-col items-center justify-center p-6 bg-white border border-gray-200 rounded-2xl shadow-sm active:scale-95 transition-all hover:border-indigo-500 hover:shadow-md group">
                    <div class="bg-gray-50 text-gray-600 p-4 rounded-full mb-3 group-hover:bg-gray-100 transition-colors">
                        <i data-lucide="upload-cloud" class="w-8 h-8"></i>
                    </div>
                    <span class="font-semibold text-gray-900">Upload</span>
                </button>
            </div>
            
            <!-- Hidden File Input -->
            <input id="file-input" type="file" class="hidden" accept="image/*">
        </div>

        <!-- Processing State -->
        <div id="processing-section" class="hidden flex flex-col items-center justify-center min-h-[50vh] text-center">
            <div class="relative">
                <div class="w-16 h-16 border-4 border-indigo-100 border-l-indigo-600 rounded-full animate-spin"></div>
                <div class="absolute inset-0 flex items-center justify-center">
                    <i data-lucide="sparkles" class="w-6 h-6 text-indigo-600"></i>
                </div>
            </div>
            <h3 class="mt-6 text-lg font-medium text-gray-900">Reading Job Card...</h3>
            <p class="text-gray-500 text-sm mt-1">Extracting details using Gemini AI</p>
            <!-- Preview Image (Small) -->
            <img id="processing-preview" class="mt-6 w-32 h-32 object-cover rounded-xl border border-gray-200 shadow-sm opacity-50" />
        </div>

        <!-- Results State -->
        <div id="results-section" class="hidden pb-20">
            <div class="flex items-center justify-between mb-4">
                <h2 class="text-xl font-bold text-gray-900">Invoice Details</h2>
                <button id="reset-button" class="text-sm text-gray-500 hover:text-red-600 flex items-center gap-1 px-3 py-1 rounded-full hover:bg-gray-100">
                    <i data-lucide="rotate-ccw" class="w-4 h-4"></i> Reset
                </button>
            </div>

            <form id="invoice-form" class="space-y-5 bg-white p-5 rounded-2xl shadow-sm border border-gray-200">
                <!-- Customer & Job No Row -->
                <div class="grid grid-cols-2 gap-4">
                    <div class="space-y-1">
                        <label class="text-xs font-semibold text-gray-500 uppercase tracking-wider">Customer</label>
                        <input type="text" id="customer-name" class="block w-full text-base font-medium border-b border-gray-300 focus:border-indigo-600 focus:outline-none py-1 transition-colors" placeholder="Customer Name">
                    </div>
                    <div class="space-y-1">
                        <label class="text-xs font-semibold text-gray-500 uppercase tracking-wider">Job No</label>
                        <input type="text" id="job-number" class="block w-full text-base font-medium border-b border-gray-300 focus:border-indigo-600 focus:outline-none py-1 transition-colors" placeholder="#1234">
                    </div>
                </div>

                <!-- Date & Total Row -->
                <div class="grid grid-cols-2 gap-4">
                    <div class="space-y-1">
                        <label class="text-xs font-semibold text-gray-500 uppercase tracking-wider">Date</label>
                        <input type="date" id="invoice-date" class="block w-full text-base font-medium border-b border-gray-300 focus:border-indigo-600 focus:outline-none py-1 transition-colors">
                    </div>
                    <div class="space-y-1">
                        <label class="text-xs font-semibold text-gray-500 uppercase tracking-wider">Total ($)</label>
                        <input type="number" step="0.01" id="invoice-total" class="block w-full text-base font-bold text-green-600 border-b border-gray-300 focus:border-green-600 focus:outline-none py-1 transition-colors" placeholder="0.00">
                    </div>
                </div>

                <!-- Description Area -->
                <div class="space-y-2 pt-2">
                    <div class="flex justify-between items-center">
                        <label class="text-xs font-semibold text-gray-500 uppercase tracking-wider">Work Description</label>
                        <div class="flex space-x-2">
                            <button type="button" id="enhance-btn" class="text-indigo-600 text-xs font-medium bg-indigo-50 px-2 py-1 rounded-md hover:bg-indigo-100 flex items-center gap-1">
                                <i data-lucide="wand-2" class="w-3 h-3"></i> Rewrite
                            </button>
                            <button type="button" id="suggest-btn" class="text-indigo-600 text-xs font-medium bg-indigo-50 px-2 py-1 rounded-md hover:bg-indigo-100 flex items-center gap-1">
                                <i data-lucide="list-plus" class="w-3 h-3"></i> Items
                            </button>
                        </div>
                    </div>
                    <textarea id="description" rows="4" class="block w-full text-sm rounded-lg border-gray-300 border p-3 focus:border-indigo-500 focus:ring-1 focus:ring-indigo-500 outline-none resize-none" placeholder="Technician notes..."></textarea>
                    <!-- Hidden original text -->
                    <textarea id="raw-description" class="hidden"></textarea>
                </div>

                <!-- Line Items Container (Hidden by default) -->
                <div id="line-items-container" class="hidden bg-gray-50 rounded-lg p-3 border border-gray-200">
                    <h4 class="text-xs font-semibold text-gray-500 uppercase mb-2">Suggested Items</h4>
                    <ul id="line-items-list" class="text-sm text-gray-700 space-y-1 ml-4 list-disc"></ul>
                </div>
            </form>

            <!-- Action Buttons -->
            <div class="mt-6 space-y-3">
                <button id="export-myob-btn" class="w-full flex items-center justify-center space-x-2 bg-indigo-600 text-white py-3 rounded-xl font-medium shadow-sm hover:bg-indigo-700 active:scale-[0.98] transition-all">
                    <i data-lucide="download" class="w-5 h-5"></i>
                    <span>Export MYOB CSV</span>
                </button>
                <button id="export-xero-btn" class="w-full flex items-center justify-center space-x-2 bg-sky-500 text-white py-3 rounded-xl font-medium shadow-sm hover:bg-sky-600 active:scale-[0.98] transition-all">
                    <i data-lucide="download" class="w-5 h-5"></i>
                    <span>Export Xero CSV</span>
                </button>
                <button id="sms-invoice-btn" class="w-full flex items-center justify-center space-x-2 bg-green-600 text-white py-3 rounded-xl font-medium shadow-sm hover:bg-green-700 active:scale-[0.98] transition-all">
                    <i data-lucide="message-circle" class="w-5 h-5"></i>
                    <span>Text Details to Brother/Client</span>
                </button>
            </div>
        </div>
    </main>

    <!-- Full Screen Camera Modal -->
    <div id="camera-modal" class="fixed inset-0 z-50 bg-black hidden flex flex-col">
        <div class="relative flex-grow bg-black overflow-hidden">
            <video id="camera-feed" autoplay playsinline class="absolute inset-0 w-full h-full object-cover"></video>
            <img id="snapshot-preview" class="hidden absolute inset-0 w-full h-full object-cover">
            <canvas id="snapshot-canvas" class="hidden"></canvas>
            
            <!-- Camera Overlay UI -->
            <button id="close-camera" class="absolute top-4 right-4 text-white bg-black/40 p-2 rounded-full backdrop-blur-md z-10">
                <i data-lucide="x" class="w-6 h-6"></i>
            </button>
        </div>
        
        <!-- Camera Controls -->
        <div class="bg-black text-white p-8 flex justify-between items-center safe-area-bottom">
            <button id="switch-camera" class="p-3 text-white/80 hover:text-white">
                <i data-lucide="refresh-cw" class="w-6 h-6"></i>
            </button>
            
            <!-- Shutter Button -->
            <button id="shutter-btn" class="w-16 h-16 rounded-full border-4 border-white flex items-center justify-center bg-white/20 active:bg-white transition-colors">
                <div class="w-12 h-12 bg-white rounded-full"></div>
            </button>
            
            <!-- Use Photo (Hidden until snap) -->
            <button id="use-photo-btn" class="hidden font-bold text-indigo-400 text-lg">Use</button>
            <!-- Retake (Hidden until snap) -->
            <button id="retake-btn" class="hidden text-white/80">Retake</button>
        </div>
    </div>

    <!-- Copy/Share Modal (For CSV) -->
    <div id="copy-modal" class="fixed inset-0 z-50 flex items-center justify-center bg-black/50 p-4 hidden opacity-0 transition-opacity duration-200">
        <div class="bg-white rounded-2xl w-full max-w-md p-6 shadow-xl transform scale-95 transition-transform duration-200" id="copy-modal-content">
            <div class="text-center mb-4">
                <div class="mx-auto bg-green-100 w-12 h-12 rounded-full flex items-center justify-center mb-3 text-green-600">
                    <i data-lucide="check" class="w-6 h-6"></i>
                </div>
                <h3 id="copy-title" class="text-lg font-bold text-gray-900">Data Ready</h3>
                <p id="copy-desc" class="text-sm text-gray-500 mt-1">Copy this text to a .csv file on your computer.</p>
            </div>
            <textarea id="copy-textarea" readonly class="w-full h-32 text-xs font-mono bg-gray-50 border rounded-lg p-2 mb-4 focus:outline-none"></textarea>
            <div class="flex gap-3">
                <button id="modal-copy-btn" class="flex-1 bg-indigo-600 text-white py-2.5 rounded-xl font-medium hover:bg-indigo-700">Copy</button>
                <button onclick="closeCopyModal()" class="flex-1 bg-gray-100 text-gray-700 py-2.5 rounded-xl font-medium hover:bg-gray-200">Close</button>
            </div>
        </div>
    </div>

    <!-- Notification Toast -->
    <div id="toast" class="fixed bottom-4 left-1/2 -translate-x-1/2 bg-gray-900 text-white px-4 py-2 rounded-full text-sm font-medium shadow-lg opacity-0 transition-opacity duration-300 pointer-events-none z-50 flex items-center gap-2">
        <i data-lucide="info" class="w-4 h-4"></i>
        <span id="toast-msg">Notification</span>
    </div>

    <script>
        // --- Gemini Configuration ---
        const apiKey = ""; // Injected by environment
        const ocrModelUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;
        const textModelUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;

        // Initialize Icons
        lucide.createIcons();

        // --- State ---
        let currentStream = null;
        let facingMode = 'environment'; // Start with back camera

        // --- DOM Elements ---
        const els = {
            uploadSection: document.getElementById('upload-section'),
            processingSection: document.getElementById('processing-section'),
            resultsSection: document.getElementById('results-section'),
            processingPreview: document.getElementById('processing-preview'),
            fileInput: document.getElementById('file-input'),
            
            // Camera
            cameraModal: document.getElementById('camera-modal'),
            video: document.getElementById('camera-feed'),
            snapshotPreview: document.getElementById('snapshot-preview'),
            canvas: document.getElementById('snapshot-canvas'),
            shutterBtn: document.getElementById('shutter-btn'),
            usePhotoBtn: document.getElementById('use-photo-btn'),
            retakeBtn: document.getElementById('retake-btn'),
            switchCameraBtn: document.getElementById('switch-camera'),
            
            // Form
            customerName: document.getElementById('customer-name'),
            jobNumber: document.getElementById('job-number'),
            invoiceDate: document.getElementById('invoice-date'),
            invoiceTotal: document.getElementById('invoice-total'),
            description: document.getElementById('description'),
            rawDescription: document.getElementById('raw-description'),
            lineItemsContainer: document.getElementById('line-items-container'),
            lineItemsList: document.getElementById('line-items-list'),

            // Modals
            copyModal: document.getElementById('copy-modal'),
            copyTitle: document.getElementById('copy-title'),
            copyDesc: document.getElementById('copy-desc'),
            copyTextarea: document.getElementById('copy-textarea'),
        };

        // --- Helper: Toast Notification ---
        function showToast(msg, type = 'info') {
            const toast = document.getElementById('toast');
            document.getElementById('toast-msg').innerText = msg;
            toast.classList.remove('opacity-0');
            setTimeout(() => toast.classList.add('opacity-0'), 3000);
        }

        // --- 1. Share App Feature (Top Right) ---
        document.getElementById('share-app-button').addEventListener('click', async () => {
            const shareData = {
                title: 'Job Card AI Scanner',
                text: 'Hey! Check out this app I use to scan job cards and make invoices.',
                url: window.location.href // NOTE: User needs to host this for it to be a valid link
            };
            
            if (navigator.share) {
                try {
                    await navigator.share(shareData);
                } catch (err) {
                    console.log('Share cancelled');
                }
            } else {
                // Fallback for desktop or unsupported browsers
                try {
                    await navigator.clipboard.writeText(window.location.href);
                    showToast('App URL copied to clipboard!');
                } catch (err) {
                    showToast('Could not copy URL');
                }
            }
        });

        // --- 2. Share Invoice Text (SMS) ---
        document.getElementById('sms-invoice-btn').addEventListener('click', () => {
            const customer = els.customerName.value;
            const job = els.jobNumber.value;
            const total = els.invoiceTotal.value;
            const desc = els.description.value;

            if (!customer || !total) {
                showToast('Fill in details first!');
                return;
            }

            const body = `Hi! Here are the details for Job #${job || 'N/A'}.\n\nCustomer: ${customer}\nTotal: $${total}\n\nWork Done:\n${desc}`;
            const smsUrl = `sms:?body=${encodeURIComponent(body)}`;
            
            // Try to open SMS app
            window.location.href = smsUrl;
        });

        // --- 3. Upload & Camera Logic ---

        // File Upload
        document.getElementById('upload-file-btn').addEventListener('click', () => els.fileInput.click());
        els.fileInput.addEventListener('change', (e) => handleFile(e.target.files[0]));

        function handleFile(file) {
            if (!file) return;
            const reader = new FileReader();
            reader.onload = (e) => {
                const base64 = e.target.result.split(',')[1];
                const mimeType = file.type;
                startProcessing(e.target.result, base64, mimeType);
            };
            reader.readAsDataURL(file);
        }

        // Camera - Open
        document.getElementById('take-photo-btn').addEventListener('click', async () => {
            els.cameraModal.classList.remove('hidden');
            await startCamera();
        });

        // Camera - Close
        document.getElementById('close-camera').addEventListener('click', () => {
            stopCamera();
            els.cameraModal.classList.add('hidden');
        });

        // Camera - Start Stream
        async function startCamera() {
            if (currentStream) stopCamera();
            try {
                const stream = await navigator.mediaDevices.getUserMedia({ 
                    video: { facingMode: facingMode } 
                });
                currentStream = stream;
                els.video.srcObject = stream;
                
                // Mirror effect logic
                if (facingMode === 'user') {
                    els.video.classList.add('mirrored');
                    els.snapshotPreview.classList.add('mirrored');
                } else {
                    els.video.classList.remove('mirrored');
                    els.snapshotPreview.classList.remove('mirrored');
                }

                // Reset UI
                els.video.classList.remove('hidden');
                els.snapshotPreview.classList.add('hidden');
                els.shutterBtn.classList.remove('hidden');
                els.switchCameraBtn.classList.remove('hidden');
                els.usePhotoBtn.classList.add('hidden');
                els.retakeBtn.classList.add('hidden');

            } catch (err) {
                showToast('Camera error: ' + err.message);
                els.cameraModal.classList.add('hidden');
            }
        }

        function stopCamera() {
            if (currentStream) currentStream.getTracks().forEach(t => t.stop());
            currentStream = null;
        }

        // Camera - Switch
        els.switchCameraBtn.addEventListener('click', () => {
            facingMode = facingMode === 'environment' ? 'user' : 'environment';
            startCamera();
        });

        // Camera - Snap
        els.shutterBtn.addEventListener('click', () => {
            const ctx = els.canvas.getContext('2d');
            els.canvas.width = els.video.videoWidth;
            els.canvas.height = els.video.videoHeight;
            
            ctx.save();
            if (facingMode === 'user') {
                ctx.scale(-1, 1);
                ctx.drawImage(els.video, -els.canvas.width, 0, els.canvas.width, els.canvas.height);
            } else {
                ctx.drawImage(els.video, 0, 0, els.canvas.width, els.canvas.height);
            }
            ctx.restore();

            els.snapshotPreview.src = els.canvas.toDataURL('image/jpeg');
            els.snapshotPreview.classList.remove('hidden');
            els.video.classList.add('hidden');
            
            // Toggle buttons
            els.shutterBtn.classList.add('hidden');
            els.switchCameraBtn.classList.add('hidden');
            els.usePhotoBtn.classList.remove('hidden');
            els.retakeBtn.classList.remove('hidden');
        });

        // Camera - Retake
        els.retakeBtn.addEventListener('click', () => {
            els.snapshotPreview.classList.add('hidden');
            els.video.classList.remove('hidden');
            els.shutterBtn.classList.remove('hidden');
            els.switchCameraBtn.classList.remove('hidden');
            els.usePhotoBtn.classList.add('hidden');
            els.retakeBtn.classList.add('hidden');
        });

        // Camera - Use Photo
        els.usePhotoBtn.addEventListener('click', () => {
            const dataUrl = els.snapshotPreview.src;
            const base64 = dataUrl.split(',')[1];
            stopCamera();
            els.cameraModal.classList.add('hidden');
            startProcessing(dataUrl, base64, 'image/jpeg');
        });

        // --- 4. Processing Logic (Gemini) ---

        function startProcessing(previewSrc, base64, mimeType) {
            // UI Transition
            els.uploadSection.classList.add('hidden');
            els.processingSection.classList.remove('hidden');
            els.processingPreview.src = previewSrc;

            // Prepare Payload
            const today = new Date().toISOString().split('T')[0];
            const schema = {
                type: "OBJECT",
                properties: {
                    customerName: { type: "STRING" },
                    jobNumber: { type: "STRING" },
                    date: { type: "STRING" },
                    description: { type: "STRING" },
                    total: { type: "NUMBER" }
                },
                required: ["customerName", "jobNumber", "date", "description", "total"]
            };

            const payload = {
                contents: [{
                    parts: [
                        { text: `Extract job card details. Today is ${today}. Return JSON.` },
                        { inlineData: { mimeType: mimeType, data: base64 } }
                    ]
                }],
                generationConfig: { responseMimeType: "application/json", responseSchema: schema }
            };

            // API Call
            callGemini(ocrModelUrl, payload)
                .then(text => {
                    const data = JSON.parse(text);
                    populateForm(data);
                    els.processingSection.classList.add('hidden');
                    els.resultsSection.classList.remove('hidden');
                })
                .catch(err => {
                    console.error(err);
                    showToast('Failed to read image. Try again.');
                    resetApp();
                });
        }

        async function callGemini(url, payload) {
            const res = await fetch(url, { method: 'POST', body: JSON.stringify(payload) });
            if (!res.ok) throw new Error('API Error');
            const data = await res.json();
            return data.candidates[0].content.parts[0].text;
        }

        function populateForm(data) {
            els.customerName.value = data.customerName || '';
            els.jobNumber.value = data.jobNumber || '';
            els.invoiceDate.value = data.date || '';
            els.invoiceTotal.value = data.total || '';
            els.description.value = data.description || '';
            els.rawDescription.value = data.description || '';
        }

        // --- 5. Reset ---
        document.getElementById('reset-button').addEventListener('click', resetApp);
        function resetApp() {
            document.getElementById('invoice-form').reset();
            els.lineItemsContainer.classList.add('hidden');
            els.resultsSection.classList.add('hidden');
            els.processingSection.classList.add('hidden');
            els.uploadSection.classList.remove('hidden');
            els.fileInput.value = '';
        }

        // --- 6. AI Features (Enhance / Items) ---
        document.getElementById('enhance-btn').addEventListener('click', () => runAiFeature('rewrite'));
        document.getElementById('suggest-btn').addEventListener('click', () => runAiFeature('items'));

        async function runAiFeature(mode) {
            const rawText = els.rawDescription.value || els.description.value;
            if (!rawText) return showToast('No description to process');

            showToast('AI is thinking...');
            
            let prompt = "";
            let schema = null;

            if (mode === 'rewrite') {
                prompt = "Rewrite this technician note to be professional and customer-facing. Fix grammar. Return plain text.";
            } else {
                prompt = "List suggested parts and labor based on this note. Return JSON with 'lineItems' array containing {item, quantity, unitPrice}.";
                schema = {
                    type: "OBJECT",
                    properties: {
                        lineItems: {
                            type: "ARRAY",
                            items: { type: "OBJECT", properties: { item: {type:"STRING"}, quantity:{type:"NUMBER"}, unitPrice:{type:"NUMBER"} } }
                        }
                    }
                };
            }

            const payload = {
                contents: [{ parts: [{ text: `Input: ${rawText}\n\nTask: ${prompt}` }] }]
            };
            if (schema) payload.generationConfig = { responseMimeType: "application/json", responseSchema: schema };

            try {
                const text = await callGemini(textModelUrl, payload);
                
                if (mode === 'rewrite') {
                    els.description.value = text.trim();
                    showToast('Description Rewritten!');
                } else {
                    const data = JSON.parse(text);
                    els.lineItemsList.innerHTML = '';
                    if (data.lineItems && data.lineItems.length > 0) {
                        data.lineItems.forEach(i => {
                            const li = document.createElement('li');
                            li.textContent = `${i.quantity}x ${i.item} ($${i.unitPrice})`;
                            els.lineItemsList.appendChild(li);
                        });
                        els.lineItemsContainer.classList.remove('hidden');
                        showToast('Items Suggested!');
                    }
                }
            } catch (err) {
                showToast('AI Error');
            }
        }

        // --- 7. Export CSV Modals ---
        document.getElementById('export-myob-btn').addEventListener('click', () => openCopyModal('myob'));
        document.getElementById('export-xero-btn').addEventListener('click', () => openCopyModal('xero'));

        function openCopyModal(type) {
            const d = {
                cust: els.customerName.value,
                job: els.jobNumber.value,
                date: els.invoiceDate.value,
                desc: els.description.value.replace(/"/g, '""').replace(/\n/g, " "),
                total: parseFloat(els.invoiceTotal.value) || 0
            };

            if (!d.cust || !d.total) return showToast('Missing details');

            let csv = "";
            let title = "";
            let desc = "";

            if (type === 'myob') {
                title = "MYOB Data";
                const dateParts = d.date.split('-');
                const fDate = dateParts.length === 3 ? `${dateParts[2]}/${dateParts[1]}/${dateParts[0]}` : d.date;
                csv = `Co./Last Name,First Name,Invoice #,Date,Description,Account No.,Amount (inc GST),Tax Code\n"${d.cust}","","${d.job}","${fDate}","${d.desc}","4-1000",${d.total},"GST"`;
            } else {
                title = "Xero Data";
                const unitAmt = (d.total / 1.1).toFixed(2);
                // Due date +7 days
                const dateObj = new Date(d.date);
                dateObj.setDate(dateObj.getDate() + 7);
                const dueDate = dateObj.toLocaleDateString('en-AU'); // rough format
                
                csv = `*ContactName,*InvoiceNumber,Reference,*InvoiceDate,*DueDate,*Description,*Quantity,*UnitAmount,*AccountCode,*TaxType,Status\n"${d.cust}","${d.job}","${d.job}","${d.date}","${dueDate}","${d.desc}",1,${unitAmt},"200","GST on Income","DRAFT"`;
            }

            els.copyTitle.innerText = title;
            els.copyTextarea.value = csv;
            
            els.copyModal.classList.remove('hidden');
            setTimeout(() => {
                els.copyModal.classList.remove('opacity-0');
                document.getElementById('copy-modal-content').classList.remove('scale-95');
                document.getElementById('copy-modal-content').classList.add('scale-100');
            }, 10);
        }

        document.getElementById('modal-copy-btn').addEventListener('click', () => {
            els.copyTextarea.select();
            document.execCommand('copy');
            showToast('Copied to clipboard');
        });

        window.closeCopyModal = function() {
            document.getElementById('copy-modal-content').classList.remove('scale-100');
            document.getElementById('copy-modal-content').classList.add('scale-95');
            els.copyModal.classList.add('opacity-0');
            setTimeout(() => els.copyModal.classList.add('hidden'), 200);
        };

    </script>
</body>
</html>



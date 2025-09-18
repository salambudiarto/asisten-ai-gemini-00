<script>
	import { onMount } from 'svelte';
	import { GoogleGenerativeAI } from '@google/generative-ai';
	import { Buffer } from 'buffer';

	let currentMode = $state('text');
	let selectedFile = $state(null);
	let genAI = $state(null);
	let model = $state(null);
	let messages = $state([]);
	let messageInput = $state('');
	let isLoading = $state(false);
	let showApiSetup = $state(true);
	let apiKeyInput = $state('');
	let currentModelIndex = $state(0);

	// Daftar model yang tersedia untuk fallback (dari terbaru ke terlama)
	const availableModels = [
		'gemini-2.5-flash',
		'gemini-2.5-flash-preview-05-20',
		'gemini-2.5-flash-lite',
		'gemini-2.5-flash-lite-06-17',
		'gemini-live-2.5-flash-preview',
		'gemini-2.5-flash-image-preview',
		'gemini-2.0-flash',
		'gemini-2.0-flash-001',
		'gemini-2.0-flash-exp',
		'gemini-2.0-flash-preview-image-generation',
		'gemini-2.0-flash-lite',
		'gemini-2.0-flash-lite-001',
		'gemini-2.0-flash-live-001',
		'gemini-1.5-flash-latest',
		'gemini-1.5-flash',
		'gemini-1.5-flash-001',
		'gemini-1.5-flash-002',
		'gemini-1.5-flash-8b-latest',
		'gemini-1.5-flash-8b',
		'gemini-1.5-flash-8b-001'
	];

	// Elemen upload file
	let fileInput;
	let dropZone;
	let isDragOver = $state(false);

	// Modal state
	let showUploadModal = $state(false);

	onMount(() => {
		checkStoredApiKey();
	});

	function checkStoredApiKey() {
		const storedKey = localStorage.getItem('gemini-api-key');
		if (storedKey) {
			initializeGemini(storedKey);
			showApiSetup = false;
			addWelcomeMessage();
		}
	}

	function saveApiKey() {
		const apiKey = apiKeyInput.trim();
		if (!apiKey) {
			addMessage('❌ Error: Silakan masukkan API key yang valid', 'ai');
			return;
		}

		try {
			initializeGemini(apiKey);
			localStorage.setItem('gemini-api-key', apiKey);
			showApiSetup = false;
			addWelcomeMessage();
		} catch (error) {
			addMessage('❌ Error: API key tidak valid. Silakan periksa dan coba lagi.', 'ai');
		}
	}

	function signOut() {
		// Hapus API key dari localStorage
		localStorage.removeItem('gemini-api-key');
		
		// Reset state aplikasi
		genAI = null;
		model = null;
		messages = [];
		messageInput = '';
		apiKeyInput = '';
		currentModelIndex = 0;
		selectedFile = null;
		showApiSetup = true;
		
		// Reset file input jika ada
		if (fileInput) fileInput.value = '';
		
		addMessage('✅ Berhasil keluar. API key telah dihapus dari penyimpanan lokal.', 'ai');
	}

	function initializeGemini(apiKey) {
		genAI = new GoogleGenerativeAI(apiKey);
		// Mulai dengan model pertama dalam daftar
		currentModelIndex = 0;
		model = genAI.getGenerativeModel({ model: availableModels[currentModelIndex] });
	}

	async function tryNextModel() {
		if (currentModelIndex < availableModels.length - 1) {
			currentModelIndex++;
			const nextModel = availableModels[currentModelIndex];
			try {
				model = genAI.getGenerativeModel({ model: nextModel });
				addMessage(`🔄 Beralih ke model ${nextModel}. Mencoba permintaan Anda lagi...`, 'ai');
				return true;
			} catch (error) {
				addMessage(`❌ Gagal beralih ke ${nextModel}: ${error.message}`, 'ai');
				return false;
			}
		} else {
			addMessage('❌ Semua model yang tersedia telah habis. Silakan periksa quota API dan pengaturan billing Anda, atau coba lagi nanti.', 'ai');
			return false;
		}
	}

	async function executeWithFallback(operation) {
		let lastError = null;
		let attempts = 0;
		const maxAttempts = availableModels.length;

		while (attempts < maxAttempts) {
			try {
				return await operation();
			} catch (error) {
				lastError = error;
				attempts++;

				// Periksa apakah ini error quota/rate limit
				if (error.message && error.message.includes('429')) {
					if (error.message.includes('quota')) {
						if (attempts === 1) {
							addMessage(`❌ **Quota habis untuk ${availableModels[currentModelIndex]}**\n\nMencoba model cadangan...`, 'ai');
						}
						
						const switched = await tryNextModel();
						if (!switched) {
							break;
						}
						// Lanjutkan loop untuk mencoba dengan model baru
					} else {
						// Error rate limit - jangan coba model lain, tunggu saja
						throw error;
					}
				} else {
					// Error lain - jangan coba model cadangan
					throw error;
				}
			}
		}

		// Jika sampai sini, semua model gagal
		throw lastError;
	}

	function addWelcomeMessage() {
		messages = [{
			content: '👋 Halo! Saya Asisten AI Gemini Anda. Saya dapat membantu Anda dengan:\n\n• Percakapan dan generasi teks\n• Pemahaman dan deskripsi gambar\n• Analisis dan ringkasan dokumen PDF\n• Transkripsi dan analisis audio\n\nPilih mode di atas dan mulai mengobrol!',
			sender: 'ai',
			type: null,
			fileName: null
		}];
	}

	function setMode(mode) {
		currentMode = mode;
		removeFile();
		showUploadModal = false;
	}

	function handleFileSelect(file) {
		if (!file) return;

		// Validasi ukuran file (batas 20MB untuk Gemini)
		if (file.size > 20 * 1024 * 1024) {
			addMessage('❌ Error: Ukuran file harus kurang dari 20MB', 'ai');
			return;
		}

		// Validasi jenis file berdasarkan mode saat ini
		if (currentMode === 'image' && !file.type.startsWith('image/')) {
			addMessage('❌ Error: Silakan pilih file gambar yang valid', 'ai');
			return;
		} else if (currentMode === 'document' && file.type !== 'application/pdf') {
			addMessage('❌ Error: Silakan pilih file PDF yang valid', 'ai');
			return;
		} else if (currentMode === 'audio' && !file.type.startsWith('audio/')) {
			addMessage('❌ Error: Silakan pilih file audio yang valid', 'ai');
			return;
		}

		selectedFile = file;
	}

	function removeFile() {
		selectedFile = null;
		if (fileInput) fileInput.value = '';
		showUploadModal = false;
	}

	async function sendMessage() {
		const message = messageInput.trim();
		
		if (!message) {
			addMessage('❌ Error: Silakan masukkan pesan', 'ai');
			return;
		}

		if ((currentMode === 'image' || currentMode === 'document' || currentMode === 'audio') && !selectedFile) {
			addMessage(`❌ Error: Silakan pilih file ${currentMode === 'image' ? 'gambar' : currentMode === 'document' ? 'dokumen' : 'audio'} terlebih dahulu`, 'ai');
			return;
		}

		// Tambahkan pesan user ke chat
		addMessage(message, 'user');
		messageInput = '';
		isLoading = true;

		try {
			let response;
			
			if (currentMode === 'text') {
				response = await executeWithFallback(() => generateText(message));
			} else if (currentMode === 'image') {
				response = await executeWithFallback(() => analyzeImage(message, selectedFile));
			} else if (currentMode === 'document') {
				response = await executeWithFallback(() => analyzeDocument(message, selectedFile));
			} else if (currentMode === 'audio') {
				response = await executeWithFallback(() => analyzeAudio(message, selectedFile));
			}

			addMessage(response, 'ai', currentMode, selectedFile?.name);
			if (currentMode !== 'text') {
				removeFile(); // Hapus file setelah analisis berhasil
			}
		} catch (error) {
			console.error('Error:', error);
			
			// Tangani error quota spesifik
			if (error.message && error.message.includes('429')) {
				if (error.message.includes('quota')) {
					addMessage('❌ **Quota Semua Model Habis**\n\nSemua model Gemini yang tersedia telah melebihi batas quota. Ini bisa terjadi karena:\n\n• Anda telah mencapai batas tier gratis di semua model\n• Billing tidak diaktifkan di proyek Google Cloud Anda\n• Anda telah melebihi batas paket berbayar\n\n**Solusi:**\n1. Tunggu quota Anda reset (biasanya 24 jam untuk tier gratis)\n2. Aktifkan billing di Google Cloud Console\n3. Upgrade paket API Anda\n4. Periksa penggunaan di: https://console.cloud.google.com/apis/api/generativelanguage.googleapis.com', 'ai');
				} else {
					addMessage('❌ **Rate Limited**\n\nAnda mengirim permintaan terlalu cepat. Silakan tunggu sebentar dan coba lagi.', 'ai');
				}
			} else if (error.message && error.message.includes('API key')) {
				addMessage('❌ **API Key Tidak Valid**\n\nAPI key Anda tampaknya tidak valid atau telah dicabut. Silakan:\n\n1. Periksa API key Anda di: https://makersuite.google.com/app/apikey\n2. Pastikan disalin dengan benar\n3. Verifikasi key memiliki izin yang diperlukan', 'ai');
			} else {
				addMessage('❌ **Error**: Terjadi kesalahan. Silakan periksa API key Anda dan coba lagi.\n\nDetail error: ' + (error.message || 'Error tidak diketahui'), 'ai');
			}
		} finally {
			isLoading = false;
		}
	}

	async function generateText(prompt) {
		const result = await model.generateContent(prompt);
		const response = await result.response;
		return response.text();
	}

	async function analyzeImage(prompt, file) {
		const imageData = await fileToGenerativePart(file);
		const result = await model.generateContent([prompt, imageData]);
		const response = await result.response;
		return response.text();
	}

	async function analyzeDocument(prompt, file) {
		const documentData = await fileToGenerativePart(file);
		const result = await model.generateContent([prompt, documentData]);
		const response = await result.response;
		return response.text();
	}

	async function analyzeAudio(prompt, file) {
		const audioData = await fileToGenerativePart(file);
		const result = await model.generateContent([prompt, audioData]);
		const response = await result.response;
		return response.text();
	}

	async function fileToGenerativePart(file) {
		return new Promise((resolve) => {
			const reader = new FileReader();
			reader.onloadend = () => {
				let base64Data;
				if (currentMode === 'document' || currentMode === 'audio') {
					// Untuk PDF dan audio, kita perlu menangani ArrayBuffer
					const arrayBuffer = reader.result;
					base64Data = Buffer.from(arrayBuffer).toString('base64');
				} else {
					// Untuk gambar, kita bisa menggunakan pendekatan data URL
					base64Data = reader.result.split(',')[1];
				}
				
				resolve({
					inlineData: {
						data: base64Data,
						mimeType: file.type
					}
				});
			};
			
			if (currentMode === 'document' || currentMode === 'audio') {
				reader.readAsArrayBuffer(file);
			} else {
				reader.readAsDataURL(file);
			}
		});
	}

	function addMessage(content, sender, type = null, fileName = null) {
		messages = [...messages, { content, sender, type, fileName }];
	}

	function handleKeyPress(event) {
		if (event.key === 'Enter' && !event.shiftKey) {
			event.preventDefault();
			sendMessage();
		}
	}

	function handleDragOver(event) {
		event.preventDefault();
		isDragOver = true;
	}

	function handleDragLeave() {
		isDragOver = false;
	}

	function handleDrop(event) {
		event.preventDefault();
		isDragOver = false;
		const file = event.dataTransfer.files[0];
		if (file) handleFileSelect(file);
	}

	$effect(() => {
		// Auto-scroll ke bawah ketika pesan baru ditambahkan
		const chatMessages = document.getElementById('chat-messages');
		if (chatMessages) {
			chatMessages.scrollTop = chatMessages.scrollHeight;
		}
	});
</script>

<svelte:head>
	<title>Asisten AI Gemini</title>
	<meta name="description" content="Aplikasi web modern yang terintegrasi dengan Google Gemini AI" />
</svelte:head>

<!-- Header -->
<header class="header">
	<div class="header-container">
		<div class="header-brand">
			<div class="header-logo">
				<svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
					<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path>
				</svg>
			</div>
			<h1 class="header-title">Asisten AI Gemini</h1>
		</div>
		<div class="status-container">
			{#if !showApiSetup}
				<button onclick={signOut} class="signout-btn">
					<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1"></path>
					</svg>
					<span>Keluar</span>
				</button>
			{/if}
			<div class="status-indicator" class:online={!showApiSetup}></div>
			<span class="status-text">{showApiSetup ? 'Perlu Setup' : 'Siap'}</span>
		</div>
	</div>
</header>

<!-- Main Content -->
<main class="main-container">
	{#if showApiSetup}
		<!-- Setup API Key -->
		<div class="api-setup">
			<div class="api-setup-content">
				<h2>Setup API Key Gemini</h2>
				<p>Silakan masukkan API key Gemini Anda untuk memulai:</p>
				<div class="api-input-container">
					<input 
						type="password" 
						bind:value={apiKeyInput}
						placeholder="Masukkan API key Gemini Anda..." 
						class="api-key-input"
						onkeypress={(e) => e.key === 'Enter' && saveApiKey()}
					>
					<button onclick={saveApiKey} class="save-api-key-btn">Simpan</button>
				</div>
				<p class="api-help">
					Dapatkan API key Anda dari <a href="https://makersuite.google.com/app/apikey" target="_blank">Google AI Studio</a><br>
					<small>Catatan: Tier gratis memiliki quota terbatas. Aplikasi akan otomatis mencoba model berbeda jika quota habis.</small>
				</p>
			</div>
		</div>
	{:else}
		<!-- Mode Selector -->
		<div class="mode-selector">
			<div class="mode-header">
				<h2 class="mode-title">Pilih Mode AI</h2>
				<div class="mode-buttons">
					<button onclick={() => setMode('text')} class="mode-btn" class:active={currentMode === 'text'}>
						<svg class="w-6 h-6 mb-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 8h10M7 12h4m1 8l-4-4H5a2 2 0 01-2-2V6a2 2 0 012-2h14a2 2 0 012 2v8a2 2 0 01-2 2h-3l-4 4z"></path>
						</svg>
						<span class="text-sm font-medium">Teks</span>
					</button>
					<button onclick={() => setMode('image')} class="mode-btn" class:active={currentMode === 'image'}>
						<svg class="w-6 h-6 mb-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 002 2v12a2 2 0 002 2z"></path>
						</svg>
						<span class="text-sm font-medium">Gambar</span>
					</button>
					<button onclick={() => setMode('document')} class="mode-btn" class:active={currentMode === 'document'}>
						<svg class="w-6 h-6 mb-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"></path>
						</svg>
						<span class="text-sm font-medium">Dokumen</span>
					</button>
					<button onclick={() => setMode('audio')} class="mode-btn" class:active={currentMode === 'audio'}>
						<svg class="w-6 h-6 mb-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15.536 8.464a5 5 0 010 7.072m2.828-9.9a9 9 0 010 14.142M5 7h4l1 1v8l-1 1H5a2 2 0 01-2-2V9a2 2 0 012-2z"></path>
						</svg>
						<span class="text-sm font-medium">Audio</span>
					</button>
				</div>
			</div>
		</div>

		<!-- Chat Container -->
		<div class="chat-container">
			<!-- Chat Messages -->
			<div id="chat-messages" class="chat-messages">
				{#each messages as message}
					<div class="chat-bubble chat-bubble-{message.sender}">
						{#if message.sender === 'ai' && message.type && message.type !== 'text'}
							<div class="text-xs text-gray-500 mb-2 flex items-center space-x-1">
								<span>
									{#if message.type === 'image'}🖼️{/if}
									{#if message.type === 'document'}📄{/if}
									{#if message.type === 'audio'}🎵{/if}
								</span>
								<span>Analisis dari: {message.fileName}</span>
							</div>
						{/if}
						<div class="text-sm whitespace-pre-wrap">{message.content}</div>
					</div>
				{/each}
			</div>

			<!-- Input Area -->
			<div class="input-area">
				{#if currentMode !== 'text'}
					<!-- File Status and Upload Button -->
					<div class="file-status-bar">
						{#if selectedFile}
							<div class="selected-file-info">
								<div class="file-icon-small">
									{#if currentMode === 'image'}🖼️{/if}
									{#if currentMode === 'document'}📄{/if}
									{#if currentMode === 'audio'}🎵{/if}
								</div>
								<span class="file-name-small">{selectedFile.name}</span>
								<button onclick={removeFile} class="remove-file-small">
									<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
										<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
									</svg>
								</button>
							</div>
						{:else}
							<button onclick={() => showUploadModal = true} class="upload-trigger-btn">
								<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
									<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15.172 7l-6.586 6.586a2 2 0 102.828 2.828l6.414-6.586a4 4 0 00-5.656-5.656l-6.415 6.585a6 6 0 108.486 8.486L20.5 13"></path>
								</svg>
								<span>
									{#if currentMode === 'image'}
										Lampirkan Gambar
									{:else if currentMode === 'document'}
										Lampirkan Dokumen
									{:else if currentMode === 'audio'}
										Lampirkan Audio
									{/if}
								</span>
							</button>
						{/if}
					</div>
				{/if}

				<div class="input-container">
					<input 
						type="text" 
						bind:value={messageInput}
						placeholder={currentMode === 'text' ? 'Ketik pesan Anda...' : `Tanyakan sesuatu tentang ${currentMode === 'image' ? 'gambar' : currentMode === 'document' ? 'dokumen' : 'audio'} Anda...`}
						class="message-input"
						onkeypress={handleKeyPress}
						disabled={isLoading}
					>
					<button 
						onclick={sendMessage}
						class="send-button"
						disabled={isLoading}
					>
						<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8"></path>
						</svg>
					</button>
				</div>
			</div>
		</div>

		<!-- Upload Modal -->
		{#if showUploadModal && currentMode !== 'text'}
			<div class="modal-overlay" onclick={() => showUploadModal = false}>
				<div class="modal-content" onclick={(e) => e.stopPropagation()}>
					<div class="modal-header">
						<h3 class="modal-title">
							{#if currentMode === 'image'}
								Pilih Gambar
							{:else if currentMode === 'document'}
								Pilih Dokumen PDF
							{:else if currentMode === 'audio'}
								Pilih File Audio
							{/if}
						</h3>
						<button onclick={() => showUploadModal = false} class="modal-close">
							<svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
							</svg>
						</button>
					</div>
					
					<div class="modal-body">
						<div 
							class="file-upload-area" 
							class:dragover={isDragOver}
							bind:this={dropZone}
							onclick={() => fileInput.click()}
							ondragover={handleDragOver}
							ondragleave={handleDragLeave}
							ondrop={handleDrop}
						>
							<svg class="w-12 h-12 mx-auto mb-4 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 16a4 4 0 01-.88-7.903A5 5 0 1115.9 6L16 6a5 5 0 011 9.9M15 13l-3-3m0 0l-3 3m3-3v12"></path>
							</svg>
							<p class="upload-text">
								{#if currentMode === 'image'}
									Seret gambar Anda ke sini atau klik untuk memilih
								{:else if currentMode === 'document'}
									Seret dokumen PDF Anda ke sini atau klik untuk memilih
								{:else if currentMode === 'audio'}
									Seret file audio Anda ke sini atau klik untuk memilih
								{/if}
							</p>
							<p class="file-types">
								{#if currentMode === 'image'}
									Didukung: JPG, PNG, GIF, WebP (maks 20MB)
								{:else if currentMode === 'document'}
									Didukung: File PDF (maks 20MB)
								{:else if currentMode === 'audio'}
									Didukung: MP3, WAV, M4A (maks 20MB)
								{/if}
							</p>
							<input 
								type="file" 
								bind:this={fileInput}
								class="file-input" 
								accept={currentMode === 'image' ? 'image/*' : currentMode === 'document' ? '.pdf' : 'audio/*'}
								onchange={(e) => {
									handleFileSelect(e.target.files[0]);
									if (e.target.files[0]) showUploadModal = false;
								}}
							>
						</div>
						
						{#if selectedFile}
							<div class="file-preview-modal">
								<div class="file-preview-content">
									<div class="file-info">
										<div class="file-icon">
											{#if currentMode === 'image'}
												<img class="preview-image" src={URL.createObjectURL(selectedFile)} alt="Pratinjau">
											{:else if currentMode === 'document'}
												<div class="document-icon">
													<svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24">
														<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"></path>
													</svg>
												</div>
											{:else if currentMode === 'audio'}
												<div class="audio-icon">
													<svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24">
														<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15.536 8.464a5 5 0 010 7.072m2.828-9.9a9 9 0 010 14.142M5 7h4l1 1v8l-1 1H5a2 2 0 01-2-2V9a2 2 0 012-2z"></path>
													</svg>
												</div>
											{/if}
										</div>
										<span class="file-name">{selectedFile.name}</span>
									</div>
									<button onclick={removeFile} class="remove-file">
										<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
											<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
										</svg>
									</button>
								</div>
							</div>
						{/if}
					</div>
				</div>
			</div>
		{/if}

		<!-- Loading Indicator -->
		{#if isLoading}
			<div class="loading-overlay">
				<div class="loading-content">
					<div class="loading-spinner"></div>
					<span class="loading-text">Memproses...</span>
				</div>
			</div>
		{/if}
	{/if}
</main>
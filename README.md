<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pembuat Blurb AI</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap" rel="stylesheet">
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f3f4f6;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }
        .container {
            max-width: 800px;
            width: 95%;
            background-color: #ffffff;
            border-radius: 1.5rem;
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
            padding: 2rem;
            margin: 2rem;
        }
        .loading-spinner {
            border: 4px solid rgba(0, 0, 0, 0.1);
            width: 36px;
            height: 36px;
            border-radius: 50%;
            border-left-color: #1d4ed8;
            animation: spin 1s ease infinite;
            display: none;
            margin: 0 auto;
        }
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        .message-box {
            position: fixed;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%);
            background-color: #1a202c;
            color: white;
            padding: 12px 24px;
            border-radius: 8px;
            font-size: 1rem;
            opacity: 0;
            transition: opacity 0.5s ease-in-out;
        }
        .message-box.show {
            opacity: 1;
        }
    </style>
</head>
<body class="bg-gray-100 flex items-center justify-center min-h-screen p-4">

    <div class="container">
        <div class="flex justify-end mb-4">
            <select id="languageSelector" class="p-2 border border-gray-300 rounded-md">
                <option value="id">Bahasa Indonesia</option>
                <option value="en">English</option>
            </select>
        </div>

        <h1 id="mainTitle" class="text-3xl font-bold text-center text-gray-800 mb-6">Pembuat Blurb Cerdas</h1>
        <p id="mainSubtitle" class="text-center text-gray-600 mb-8">
            Masukkan judul dan teks ringkasan naskah Anda (sinopsis, kesimpulan, dll.) untuk membuat blurb yang menarik.
        </p>

        <div class="mb-6">
            <label id="titleLabel" for="manuscriptTitle" class="block text-gray-700 font-medium mb-2">Judul Naskah</label>
            <input type="text" id="manuscriptTitle" placeholder="Masukkan judul naskah di sini..." class="w-full p-3 border border-gray-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all duration-200">
        </div>

        <div class="mb-6">
            <label id="textLabel" for="manuscriptText" class="block text-gray-700 font-medium mb-2">Teks Ringkasan (Sinopsis, Kesimpulan, dll.)</label>
            <textarea id="manuscriptText" rows="8" placeholder="Masukkan sinopsis, kesimpulan, atau ringkasan naskah Anda..." class="w-full p-3 border border-gray-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all duration-200"></textarea>
        </div>
        
        <div class="flex flex-col sm:flex-row gap-4 mb-6">
            <button id="generateBlurbButton" class="w-full bg-blue-600 text-white font-bold py-3 px-4 rounded-xl hover:bg-blue-700 transition-colors duration-200 focus:outline-none focus:ring-2 focus:ring-blue-500">
                Hasilkan Blurb
            </button>
            <button id="generateSummaryButton" class="w-full bg-orange-600 text-white font-bold py-3 px-4 rounded-xl hover:bg-orange-700 transition-colors duration-200 focus:outline-none focus:ring-2 focus:ring-orange-500">
                Hasilkan Ringkasan Pemasaran
            </button>
        </div>
        

        <div id="loadingSpinner" class="loading-spinner my-6"></div>

        <div id="blurbResultContainer" class="mt-8 p-6 bg-gray-50 border border-gray-200 rounded-xl transition-opacity duration-300 opacity-0" style="display: none;">
            <div class="flex justify-between items-center mb-4">
                <h3 id="blurbResultTitle" class="text-xl font-semibold text-gray-800">Blurb yang Dihasilkan</h3>
                <button id="copyBlurbButton" class="p-2 bg-gray-200 text-gray-700 rounded-lg hover:bg-gray-300 transition-colors duration-200">Salin</button>
            </div>
            <p id="blurbOutput" class="text-gray-700 whitespace-pre-wrap"></p>
        </div>
        
        <div id="summaryResultContainer" class="mt-8 p-6 bg-gray-50 border border-gray-200 rounded-xl transition-opacity duration-300 opacity-0" style="display: none;">
            <div class="flex justify-between items-center mb-4">
                <h3 id="summaryResultTitle" class="text-xl font-semibold text-gray-800">Ringkasan Pemasaran yang Dihasilkan</h3>
                <button id="copySummaryButton" class="p-2 bg-gray-200 text-gray-700 rounded-lg hover:bg-gray-300 transition-colors duration-200">Salin</button>
            </div>
            <p id="summaryOutput" class="text-gray-700 whitespace-pre-wrap"></p>
        </div>

        <div id="errorContainer" class="mt-6 p-4 bg-red-100 border border-red-300 rounded-xl text-red-700" style="display: none;">
            <p id="errorMessage"></p>
        </div>
    </div>
    
    <div id="messageBox" class="message-box"></div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const generateBlurbButton = document.getElementById('generateBlurbButton');
            const generateSummaryButton = document.getElementById('generateSummaryButton');
            const copyBlurbButton = document.getElementById('copyBlurbButton');
            const copySummaryButton = document.getElementById('copySummaryButton');
            const titleInput = document.getElementById('manuscriptTitle');
            const textInput = document.getElementById('manuscriptText');
            const loadingSpinner = document.getElementById('loadingSpinner');
            const blurbResultContainer = document.getElementById('blurbResultContainer');
            const blurbOutput = document.getElementById('blurbOutput');
            const summaryResultContainer = document.getElementById('summaryResultContainer');
            const summaryOutput = document.getElementById('summaryOutput');
            const errorContainer = document.getElementById('errorContainer');
            const errorMessage = document.getElementById('errorMessage');
            const languageSelector = document.getElementById('languageSelector');
            const messageBox = document.getElementById('messageBox');

            // Translations for UI and API prompts
            const translations = {
                id: {
                    mainTitle: "Pembuat Blurb Cerdas",
                    mainSubtitle: "Masukkan judul dan teks ringkasan naskah Anda (sinopsis, kesimpulan, dll.) untuk membuat blurb yang menarik.",
                    titleLabel: "Judul Naskah",
                    titlePlaceholder: "Masukkan judul naskah di sini...",
                    textLabel: "Teks Ringkasan (Sinopsis, Kesimpulan, dll.)",
                    textPlaceholder: "Masukkan sinopsis, kesimpulan, atau ringkasan naskah Anda...",
                    buttonBlurb: "Hasilkan Blurb",
                    buttonSummary: "Hasilkan Ringkasan Pemasaran",
                    processingText: "Memproses...",
                    resultTitleBlurb: "Blurb yang Dihasilkan",
                    resultTitleSummary: "Ringkasan Pemasaran yang Dihasilkan",
                    copyButton: "Salin",
                    copiedButton: "Tersalin!",
                    copyFailed: "Gagal menyalin. Silakan salin secara manual.",
                    emptyError: "Silakan masukkan judul dan teks ringkasan untuk menghasilkan blurb.",
                    apiError: "Terjadi kesalahan. Silakan coba lagi. Pastikan API key Anda valid.",
                    systemPromptBlurb: "Bertindaklah sebagai editor buku profesional dan humas dengan keahlian dalam penjualan dan SEO. Tugas Anda adalah menghasilkan blurb buku yang menarik dan ringkas (maks 150 kata) dari judul dan teks yang disediakan. Blurb tersebut harus sangat menarik, menciptakan intrik, dan menyoroti tema utama tanpa mengungkapkan terlalu banyak. Yang terpenting, blurb tersebut harus dioptimalkan untuk mesin pencari dan dirancang untuk mendorong penjualan dengan menggunakan kata kunci yang kuat, menjawab keinginan pembaca, dan menciptakan rasa urgensi. Tanggapan harus dalam bahasa Indonesia.",
                    systemPromptSummary: "Bertindaklah sebagai spesialis pemasaran dan penulis konten. Tugas Anda adalah membuat ringkasan blurb yang ringkas (maks 70 kata) namun informatif dalam satu paragraf penuh untuk keperluan pemasaran. Teks ini harus menarik, merangkum poin-poin kunci blurb, dan siap untuk digunakan di platform media sosial, situs web, atau buletin. Pastikan untuk tidak menggunakan bintang, tanda miring, atau format khusus lainnya, hanya teks biasa. Tanggapan harus dalam bahasa Indonesia.",
                    userQueryTemplateBlurb: (title, text) => `Judul: ${title}\n\nTeks:\n${text}\n\nBuatlah blurb yang menarik dari informasi ini.`,
                    userQueryTemplateSummary: (title, text) => `Judul: ${title}\n\nTeks:\n${text}\n\nBuatlah ringkasan pemasaran yang sangat singkat dari informasi ini.`
                },
                en: {
                    mainTitle: "AI Blurb Maker",
                    mainSubtitle: "Enter your manuscript's title and summary text (synopsis, conclusion, etc.) to create a compelling blurb.",
                    titleLabel: "Manuscript Title",
                    titlePlaceholder: "Enter manuscript title here...",
                    textLabel: "Summary Text (Synopsis, Conclusion, etc.)",
                    textPlaceholder: "Enter your synopsis, conclusion, or summary text...",
                    buttonBlurb: "Generate Blurb",
                    buttonSummary: "Generate Marketing Summary",
                    processingText: "Processing...",
                    resultTitleBlurb: "Generated Blurb",
                    resultTitleSummary: "Generated Marketing Summary",
                    copyButton: "Copy",
                    copiedButton: "Copied!",
                    copyFailed: "Failed to copy. Please copy manually.",
                    emptyError: "Please enter a title and summary text to generate a blurb.",
                    apiError: "An error occurred. Please try again. Make sure your API key is valid.",
                    systemPromptBlurb: "Act as a professional book editor and publicist with expertise in sales and SEO. Your task is to generate a compelling and concise book blurb (max 150 words) from the provided title and text. The blurb must be highly engaging, create intrigue, and highlight the main themes without revealing too much. Crucially, it should be optimized for search engines and designed to drive sales by using strong keywords, addressing the reader's desires, and creating a sense of urgency. The response must be in English.",
                    systemPromptSummary: "Act as a marketing specialist and content writer. Your task is to create a concise (max 70 words) yet informative single-paragraph blurb summary for marketing purposes. The text should be engaging, summarize the key points of the blurb, and be ready for use on social media platforms, websites, or newsletters. Ensure you do not use asterisks, italics, or any other special formatting, just plain text. The response must be in English.",
                    userQueryTemplateBlurb: (title, text) => `Title: ${title}\n\nText:\n${text}\n\nCreate a compelling blurb from this information.`,
                    userQueryTemplateSummary: (title, text) => `Title: ${title}\n\nText:\n${text}\n\nCreate a very short marketing summary from this information.`
                }
            };

            // Function to show a temporary message box
            const showMessage = (message, duration = 2000) => {
                messageBox.textContent = message;
                messageBox.classList.add('show');
                setTimeout(() => {
                    messageBox.classList.remove('show');
                }, duration);
            };

            // Function to update UI based on selected language
            const updateUI = (lang) => {
                const text = translations[lang];
                document.getElementById('mainTitle').textContent = text.mainTitle;
                document.getElementById('mainSubtitle').textContent = text.mainSubtitle;
                document.getElementById('titleLabel').textContent = text.titleLabel;
                document.getElementById('manuscriptTitle').placeholder = text.titlePlaceholder;
                document.getElementById('textLabel').textContent = text.textLabel;
                document.getElementById('manuscriptText').placeholder = text.textPlaceholder;
                document.getElementById('generateBlurbButton').textContent = text.buttonBlurb;
                document.getElementById('generateSummaryButton').textContent = text.buttonSummary;
                document.getElementById('blurbResultTitle').textContent = text.resultTitleBlurb;
                document.getElementById('summaryResultTitle').textContent = text.resultTitleSummary;
                document.getElementById('copyBlurbButton').textContent = text.copyButton;
                document.getElementById('copySummaryButton').textContent = text.copyButton;
                errorMessage.textContent = text.apiError;
            };

            // Set initial language to Indonesian
            updateUI('id');

            // Event listener for language selector
            languageSelector.addEventListener('change', (event) => {
                updateUI(event.target.value);
            });
            
            // Function to copy text to clipboard with modern API and fallback
            const copyToClipboard = (elementId, buttonId) => {
                const outputElement = document.getElementById(elementId);
                const copyButton = document.getElementById(buttonId);
                const originalText = translations[languageSelector.value].copyButton;

                if (navigator.clipboard && navigator.clipboard.writeText) {
                    // Try modern Clipboard API first
                    navigator.clipboard.writeText(outputElement.textContent)
                        .then(() => {
                            copyButton.textContent = translations[languageSelector.value].copiedButton;
                            setTimeout(() => {
                                copyButton.textContent = originalText;
                            }, 2000);
                            showMessage(translations[languageSelector.value].copiedButton);
                        })
                        .catch(err => {
                            console.error('Modern copy failed, trying fallback: ', err);
                            fallbackCopy(outputElement, copyButton, originalText);
                        });
                } else {
                    // Fallback to deprecated document.execCommand
                    fallbackCopy(outputElement, copyButton, originalText);
                }
            };

            const fallbackCopy = (outputElement, copyButton, originalText) => {
                const tempTextArea = document.createElement('textarea');
                tempTextArea.value = outputElement.textContent;
                document.body.appendChild(tempTextArea);
                tempTextArea.select();

                try {
                    const successful = document.execCommand('copy');
                    if (successful) {
                        copyButton.textContent = translations[languageSelector.value].copiedButton;
                        setTimeout(() => {
                            copyButton.textContent = originalText;
                        }, 2000);
                        showMessage(translations[languageSelector.value].copiedButton);
                    } else {
                        throw new Error('Fallback copy failed');
                    }
                } catch (err) {
                    console.error('Final copy failed: ', err);
                    showMessage(translations[languageSelector.value].copyFailed);
                } finally {
                    document.body.removeChild(tempTextArea);
                }
            };

            // Do not modify the API key or API URL.
            // The canvas environment will provide the necessary credentials.
            const apiKey = "";
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-05-20:generateContent?key=${apiKey}`;

            const handleGeneration = async (type) => {
                const lang = languageSelector.value;
                const textData = translations[lang];
                const title = titleInput.value.trim();
                const text = textInput.value.trim();
                
                // Hide all result containers initially
                blurbResultContainer.style.display = 'none';
                summaryResultContainer.style.display = 'none';

                if (!title || !text) {
                    errorMessage.textContent = textData.emptyError;
                    errorContainer.style.display = 'block';
                    return;
                }
                errorContainer.style.display = 'none';

                // Determine the correct button, container, and prompts based on the type
                let button, resultContainer, outputElement, systemPrompt, userQueryTemplate;
                
                switch (type) {
                    case 'blurb':
                        button = generateBlurbButton;
                        resultContainer = blurbResultContainer;
                        outputElement = blurbOutput;
                        systemPrompt = textData.systemPromptBlurb;
                        userQueryTemplate = textData.userQueryTemplateBlurb;
                        break;
                    case 'summary':
                        button = generateSummaryButton;
                        resultContainer = summaryResultContainer;
                        outputElement = summaryOutput;
                        systemPrompt = textData.systemPromptSummary;
                        userQueryTemplate = textData.userQueryTemplateSummary;
                        break;
                }

                // Show loading state and reset other containers
                button.disabled = true;
                button.textContent = textData.processingText;
                loadingSpinner.style.display = 'block';

                let retryCount = 0;
                const maxRetries = 3;
                let success = false;
                let generatedText = "";

                while (retryCount < maxRetries && !success) {
                    try {
                        const userQuery = userQueryTemplate(title, text);

                        const payload = {
                            contents: [{ parts: [{ text: userQuery }] }],
                            tools: [{ "google_search": {} }],
                            systemInstruction: {
                                parts: [{ text: systemPrompt }]
                            },
                        };

                        const response = await fetch(apiUrl, {
                            method: 'POST',
                            headers: { 'Content-Type': 'application/json' },
                            body: JSON.stringify(payload)
                        });

                        if (!response.ok) {
                            throw new Error(`HTTP error! status: ${response.status}`);
                        }

                        const result = await response.json();
                        const candidate = result.candidates?.[0];

                        if (candidate && candidate.content?.parts?.[0]?.text) {
                            generatedText = candidate.content.parts[0].text;
                            success = true;
                        } else {
                            throw new Error("Invalid API response format.");
                        }

                    } catch (error) {
                        console.error('API call failed, retrying...', error);
                        retryCount++;
                        if (retryCount < maxRetries) {
                            const delay = Math.pow(2, retryCount) * 1000;
                            await new Promise(resolve => setTimeout(resolve, delay));
                        }
                    }
                }

                // Update UI based on result
                loadingSpinner.style.display = 'none';
                button.disabled = false;
                
                // Remove any asterisks from the generated text to ensure it's plain text.
                generatedText = generatedText.replace(/\*/g, '');

                // Re-enable all buttons with their original text
                generateBlurbButton.textContent = textData.buttonBlurb;
                generateSummaryButton.textContent = textData.buttonSummary;

                if (success) {
                    outputElement.textContent = generatedText;
                    resultContainer.style.display = 'block';
                    resultContainer.classList.remove('opacity-0');
                    setTimeout(() => resultContainer.classList.add('opacity-100'), 10);
                } else {
                    errorMessage.textContent = textData.apiError;
                    errorContainer.style.display = 'block';
                }
            };
            
            generateBlurbButton.addEventListener('click', () => handleGeneration('blurb'));
            generateSummaryButton.addEventListener('click', () => handleGeneration('summary'));
            copyBlurbButton.addEventListener('click', () => copyToClipboard('blurbOutput', 'copyBlurbButton'));
            copySummaryButton.addEventListener('click', () => copyToClipboard('summaryOutput', 'copySummaryButton'));
        });
    </script>
</body>
</html>

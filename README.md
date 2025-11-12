<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PDF → Word con traducción</title>
<style>
body { font-family: Arial, sans-serif; max-width: 800px; margin: 30px auto; padding: 0 20px; color: #0f172a; }
h1 { font-size: 1.6rem; }
label { display: block; margin-top: 15px; font-weight: bold; }
input[type=file] { margin-top: 5px; }
button { margin-top: 10px; padding: 10px 15px; border-radius: 5px; background: #0369a1; color: white; border: none; cursor: pointer; }
button:disabled { opacity: 0.5; cursor: not-allowed; }
textarea { width: 100%; height: 150px; margin-top: 10px; border-radius: 5px; padding: 8px; border: 1px solid #ccc; }
#log { margin-top: 10px; color: #0369a1; }
</style>

<!-- Librerías necesarias -->
<script src="https://unpkg.com/pdfjs-dist@2.16.105/build/pdf.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/docxtemplater/3.26.0/docxtemplater.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js"></script>
</head>
<body>

<h1>PDF → Word con traducción ES → EN</h1>

<label>Sube tu archivo PDF:</label>
<input type="file" id="pdfFile" accept=".pdf">
<button id="processBtn">Procesar y traducir</button>
<button id="downloadBtn" disabled>Descargar Word</button>

<div id="log"></div>

<label>Texto extraído (original):</label>
<textarea id="originalText" readonly></textarea>

<label>Texto traducido (inglés):</label>
<textarea id="translatedText" readonly></textarea>

<script>
// Configuración PDF.js
pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://unpkg.com/pdfjs-dist@2.16.105/build/pdf.worker.min.js';

let finalDocBlob = null;

async function extractTextFromPDF(file) {
    const arrayBuffer = await file.arrayBuffer();
    const pdf = await pdfjsLib.getDocument({data: arrayBuffer}).promise;
    let fullText = '';
    for (let i = 1; i <= pdf.numPages; i++) {
        document.getElementById('log').innerText = `Procesando página ${i} de ${pdf.numPages}...`;
        const page = await pdf.getPage(i);
        const textContent = await page.getTextContent();
        const pageText = textContent.items.map(item => item.str).join(' ');
        fullText += `\n\n--- Página ${i} ---\n\n${pageText}`;
    }
    return fullText;
}

async function translateText(text) {
    document.getElementById('log').innerText = 'Traduciendo texto...';
    const url = 'https://translate.argosopentech.com/translate';
    const res = await fetch(url, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ q: text, source: 'es', target: 'en', format: 'text' })
    });
    const data = await res.json();
    return data.translatedText || '';
}

function generateWord(text) {
    document.getElementById('log').innerText = 'Generando archivo Word...';
    const zip = new JSZip();
    const doc = `
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<w:document xmlns:w="http://schemas.openxmlformats.org/wordprocessingml/2006/main">
  <w:body>
    <w:p><w:r><w:t>${text.replace(/\n/g,'</w:t></w:r></w:p><w:p><w:r><w:t>')}</w:t></w:r></w:p>
  </w:body>
</w:document>`;
    zip.file('word/document.xml', doc);
    zip.generateAsync({type:"blob"}).then(function(content) {
        finalDocBlob = content;
        document.getElementById('downloadBtn').disabled = false;
        document.getElementById('log').innerText = 'Archivo Word listo para descargar.';
    });
}

document.getElementById('processBtn').addEventListener('click', async () => {
    const fileInput = document.getElementById('pdfFile');
    if (!fileInput.files.length) { alert('Selecciona un archivo PDF'); return; }

    const file = fileInput.files[0];
    document.getElementById('processBtn').disabled = true;
    const text = await extractTextFromPDF(file);
    document.getElementById('originalText').value = text;

    const translated = await translateText(text);
    document.getElementById('translatedText').value = translated;

    generateWord(translated);
    document.getElementById('processBtn').disabled = false;
});

document.getElementById('downloadBtn').addEventListener('click', () => {
    if (!finalDocBlob) return;
    const url = URL.createObjectURL(finalDocBlob);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'document_translated.docx';
    a.click();
    URL.revokeObjectURL(url);
});
</script>
</body>
</html>


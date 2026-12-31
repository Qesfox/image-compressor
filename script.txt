const drop = document.getElementById('drop');
const fileInput = document.getElementById('file');
const list = document.getElementById('list');
const quality = document.getElementById('quality');
const qualityOut = document.getElementById('qualityOut');
const maxWidth = document.getElementById('maxWidth');
const format = document.getElementById('format');

quality.addEventListener('input', () => (qualityOut.textContent = quality.value));

function fmtSize(bytes) {
  if (bytes < 1024) return bytes + ' B';
  if (bytes < 1024 * 1024) return (bytes / 1024).toFixed(1) + ' KB';
  return (bytes / 1024 / 1024).toFixed(2) + ' MB';
}

function extFor(type) {
  return { 'image/jpeg': 'jpg', 'image/webp': 'webp', 'image/png': 'png' }[type] || 'img';
}

async function compress(file) {
  const bitmap = await createImageBitmap(file);
  const limit = parseInt(maxWidth.value, 10) || 0;
  const scale = limit > 0 && bitmap.width > limit ? limit / bitmap.width : 1;
  const width = Math.round(bitmap.width * scale);
  const height = Math.round(bitmap.height * scale);

  const canvas = document.createElement('canvas');
  canvas.width = width;
  canvas.height = height;
  const ctx = canvas.getContext('2d');
  if (format.value === 'image/jpeg') {
    ctx.fillStyle = '#ffffff';
    ctx.fillRect(0, 0, width, height);
  }
  ctx.drawImage(bitmap, 0, 0, width, height);
  bitmap.close();

  const blob = await new Promise((resolve) =>
    canvas.toBlob(resolve, format.value, quality.value / 100)
  );
  return { blob, width, height };
}

async function handleFiles(files) {
  for (const file of files) {
    if (!file.type.startsWith('image/')) continue;
    const li = document.createElement('li');
    li.innerHTML = `<div class="meta"><div class="name">${file.name}</div><div class="sizes">压缩中…</div></div>`;
    list.prepend(li);
    try {
      const { blob, width, height } = await compress(file);
      const url = URL.createObjectURL(blob);
      const saved = Math.max(0, Math.round((1 - blob.size / file.size) * 100));
      const base = file.name.replace(/\.[^.]+$/, '');
      li.innerHTML = `
        <img src="${url}" alt="">
        <div class="meta">
          <div class="name">${file.name}</div>
          <div class="sizes">${fmtSize(file.size)} → ${fmtSize(blob.size)}
            <span class="saved">省 ${saved}%</span> · ${width}×${height}</div>
        </div>
        <a class="download" href="${url}" download="${base}-compressed.${extFor(format.value)}">下载</a>`;
    } catch (err) {
      li.querySelector('.sizes').textContent = '压缩失败：' + err.message;
    }
  }
}

fileInput.addEventListener('change', () => {
  handleFiles(fileInput.files);
  fileInput.value = '';
});
['dragover', 'dragenter'].forEach((e) =>
  drop.addEventListener(e, (ev) => {
    ev.preventDefault();
    drop.classList.add('over');
  })
);
['dragleave', 'drop'].forEach((e) =>
  drop.addEventListener(e, (ev) => {
    ev.preventDefault();
    drop.classList.remove('over');
  })
);
drop.addEventListener('drop', (ev) => handleFiles(ev.dataTransfer.files));

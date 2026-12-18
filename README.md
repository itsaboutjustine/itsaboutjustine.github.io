# itsaboutjustine.github.io
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>My Hub — Travel, PPTs & HTML Lessons</title>
  <style>
    :root {
      --bg: #0f172a;
      --panel: #1e293b;
      --panel-2: #0b1220;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --accent-2: #a78bfa;
      --border: rgba(148, 163, 184, 0.2);
      --radius: 14px;
    }

    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background: radial-gradient(circle at top, #172554, var(--bg) 55%);
      color: var(--text);
      line-height: 1.5;
    }

    .container { max-width: 1140px; margin: 0 auto; padding: 28px 20px 64px; }

    header {
      display: flex;
      flex-wrap: wrap;
      gap: 20px;
      justify-content: space-between;
      align-items: center;
      padding: 24px;
      background: rgba(30, 41, 59, 0.85);
      border: 1px solid var(--border);
      border-radius: var(--radius);
    }

    h1 { margin: 0 0 6px; font-size: 1.8rem; }
    .subtitle { margin: 0; color: var(--muted); }

    .socials { display: flex; flex-wrap: wrap; gap: 10px; }
    .social-btn {
      text-decoration: none;
      color: var(--text);
      background: var(--panel-2);
      border: 1px solid var(--border);
      padding: 9px 14px;
      border-radius: 999px;
      font-size: 0.9rem;
    }
    .social-btn:hover { border-color: var(--accent); }

    .auth-bar {
      margin-top: 16px;
      padding: 14px 18px;
      background: rgba(11, 18, 32, 0.75);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
      justify-content: space-between;
    }

    .auth-form { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; }
    input[type="email"], input[type="password"], input[type="text"], input[type="search"], select {
      background: var(--panel);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 8px 11px;
      font-size: 0.9rem;
    }

    .tabs { display: flex; flex-wrap: wrap; gap: 10px; margin: 22px 0 18px; }
    .tab-btn {
      background: var(--panel);
      color: var(--muted);
      border: 1px solid var(--border);
      padding: 10px 16px;
      border-radius: 10px;
      cursor: pointer;
      font-weight: 600;
    }
    .tab-btn.active {
      background: linear-gradient(135deg, var(--accent), var(--accent-2));
      color: #09111e;
      border-color: transparent;
    }

    .section {
      display: none;
      background: rgba(30, 41, 59, 0.65);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 22px;
    }
    .section.active { display: block; }

    .upload-form {
      border: 2px dashed rgba(56, 189, 248, 0.45);
      background: rgba(11, 18, 32, 0.65);
      border-radius: 12px;
      padding: 18px;
      margin-bottom: 16px;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
      gap: 12px;
      align-items: end;
    }
    .field { display: flex; flex-direction: column; gap: 5px; }
    .field label { font-size: 0.8rem; color: var(--muted); }

    .filter-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
      margin-bottom: 18px;
      padding: 12px 14px;
      background: rgba(11, 18, 32, 0.55);
      border: 1px solid var(--border);
      border-radius: 12px;
    }
    .filter-bar input[type="search"] { flex: 1 1 220px; min-width: 180px; }
    .filter-bar select { min-width: 190px; }

    .empty-state {
      color: var(--muted);
      font-size: 0.92rem;
      padding: 20px;
      border: 1px dashed var(--border);
      border-radius: 12px;
      text-align: center;
      grid-column: 1 / -1;
    }

    .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); gap: 16px; }
    .card {
      background: var(--panel-2);
      border: 1px solid var(--border);
      border-radius: 12px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
    }
    .card img.photo-thumb {
      width: 100%;
      height: 175px;
      object-fit: cover;
      display: block;
      cursor: zoom-in;
    }
    .card-body { padding: 14px; display: flex; flex-direction: column; gap: 6px; flex: 1; }
    .card-title { font-weight: 700; font-size: 1rem; word-break: break-word; }
    .badge {
      display: inline-block;
      width: fit-content;
      font-size: 0.78rem;
      padding: 2px 9px;
      border-radius: 999px;
      background: rgba(56, 189, 248, 0.14);
      color: var(--accent);
      border: 1px solid rgba(56, 189, 248, 0.35);
    }
    .card-meta { color: var(--muted); font-size: 0.8rem; word-break: break-word; }
    .actions { display: flex; gap: 8px; margin-top: auto; padding-top: 6px; flex-wrap: wrap; }

    .btn {
      cursor: pointer;
      border: 1px solid var(--border);
      background: var(--panel);
      color: var(--text);
      padding: 7px 11px;
      border-radius: 8px;
      font-size: 0.84rem;
      text-decoration: none;
    }
    .btn.primary { background: var(--accent); color: #08121e; border-color: transparent; font-weight: 600; }
    .btn:disabled { opacity: 0.45; cursor: not-allowed; }

    .status { font-size: 0.88rem; color: var(--muted); margin-top: 12px; }

    dialog#previewDialog {
      width: min(920px, 94vw);
      height: min(80vh, 720px);
      background: var(--panel-2);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 0;
    }
    dialog#previewDialog::backdrop { background: rgba(2, 6, 23, 0.82); }
    .modal-head {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 12px 16px;
      border-bottom: 1px solid var(--border);
      gap: 12px;
    }
    iframe { width: 100%; height: calc(100% - 54px); border: 0; background: #fff; }

    dialog#lightboxDialog {
      width: 96vw;
      max-width: 1400px;
      height: 94vh;
      max-height: 94vh;
      background: rgba(2, 6, 23, 0.96);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 0;
      overflow: hidden;
    }
    dialog#lightboxDialog::backdrop { background: rgba(0, 0, 0, 0.9); }

    .lightbox-layout { display: grid; grid-template-rows: auto 1fr auto; height: 100%; }
    .lightbox-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      padding: 12px 18px;
      border-bottom: 1px solid var(--border);
      background: rgba(11, 18, 32, 0.9);
    }
    .lightbox-stage {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px 64px;
      min-height: 0;
    }
    .lightbox-stage img {
      max-width: 100%;
      max-height: 100%;
      object-fit: contain;
      border-radius: 10px;
      box-shadow: 0 20px 60px rgba(0, 0, 0, 0.65);
    }
    .nav-arrow {
      position: absolute;
      top: 50%;
      transform: translateY(-50%);
      width: 44px;
      height: 44px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: rgba(15, 23, 42, 0.85);
      color: var(--text);
      font-size: 1.25rem;
      cursor: pointer;
    }
    .nav-arrow:hover { border-color: var(--accent); }
    .nav-arrow.prev { left: 14px; }
    .nav-arrow.next { right: 14px; }
    .lightbox-caption {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      padding: 14px 20px;
      border-top: 1px solid var(--border);
      background: rgba(11, 18, 32, 0.92);
    }
    .lightbox-title { margin: 0; font-size: 1.1rem; font-weight: 700; }
    .lightbox-sub { display: flex; flex-wrap: wrap; gap: 10px; align-items: center; }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div>
        <h1>Your Name — Travel & Teaching Hub</h1>
        <p class="subtitle">Travel photography with locations, plus PPT & HTML lessons indexed by subject.</p>
      </div>
      <nav class="socials" aria-label="Social media">
        <a class="social-btn" href="https://instagram.com" target="_blank" rel="noopener">Instagram</a>
        <a class="social-btn" href="https://youtube.com" target="_blank" rel="noopener">YouTube</a>
        <a class="social-btn" href="https://tiktok.com" target="_blank" rel="noopener">TikTok</a>
        <a class="social-btn" href="https://linkedin.com" target="_blank" rel="noopener">LinkedIn</a>
        <a class="social-btn" href="https://x.com" target="_blank" rel="noopener">X</a>
      </nav>
    </header>

    <div class="auth-bar">
      <div id="authState" class="card-meta">Viewing public hub (sign in to upload, edit, or delete).</div>
      <form id="loginForm" class="auth-form">
        <input id="emailInput" type="email" placeholder="Creator email" required />
        <input id="passwordInput" type="password" placeholder="Password" required />
        <button class="btn primary" type="submit">Sign In</button>
      </form>
      <button id="logoutBtn" class="btn" type="button" hidden>Sign Out</button>
    </div>

    <div class="tabs" role="tablist">
      <button class="tab-btn active" data-tab="photos">Travel Photos</button>
      <button class="tab-btn" data-tab="ppts">Lesson PPTs</button>
      <button class="tab-btn" data-tab="html">HTML Lessons</button>
    </div>

    <section id="photos" class="section active">
      <form class="upload-form" data-category="photos">
        <div class="field">
          <label>Custom Title</label>
          <input type="text" name="title" placeholder="e.g. Sunrise over West Lake" />
        </div>
        <div class="field">
          <label>Travel Location</label>
          <input type="text" name="location" placeholder="e.g. Tay Ho, Ha Noi" />
        </div>
        <div class="field">
          <label>Photo File(s)</label>
          <input type="file" name="files" accept="image/*" multiple required disabled />
        </div>
        <button class="btn primary" type="submit" disabled>Upload Photo</button>
      </form>

      <div class="filter-bar" data-filter-category="photos">
        <input type="search" class="search-input" placeholder="Search title, location, or file..." aria-label="Search travel photos" />
        <select class="facet-select" aria-label="Filter by travel location">
          <option value="">All Locations</option>
        </select>
        <button type="button" class="btn clear-filter-btn">Clear</button>
        <span class="card-meta filter-count"></span>
      </div>

      <div id="photoGrid" class="grid"></div>
    </section>

    <section id="ppts" class="section">
      <form class="upload-form" data-category="ppts">
        <div class="field">
          <label>Custom Title</label>
          <input type="text" name="title" placeholder="e.g. Intro to Fractions" />
        </div>
        <div class="field">
          <label>Subject</label>
          <input type="text" name="subject" placeholder="e.g. Mathematics" />
        </div>
        <div class="field">
          <label>PPT File(s)</label>
          <input type="file" name="files" accept=".ppt,.pptx,.odp" multiple required disabled />
        </div>
        <button class="btn primary" type="submit" disabled>Upload PPT</button>
      </form>

      <div class="filter-bar" data-filter-category="ppts">
        <input type="search" class="search-input" placeholder="Search title, subject, or file..." aria-label="Search lesson PPTs" />
        <select class="facet-select" aria-label="Filter by subject">
          <option value="">All Subjects</option>
        </select>
        <button type="button" class="btn clear-filter-btn">Clear</button>
        <span class="card-meta filter-count"></span>
      </div>

      <div id="pptGrid" class="grid"></div>
    </section>

    <section id="html" class="section">
      <form class="upload-form" data-category="html">
        <div class="field">
          <label>Custom Title</label>
          <input type="text" name="title" placeholder="e.g. Interactive Cell Lab" />
        </div>
        <div class="field">
          <label>Subject</label>
          <input type="text" name="subject" placeholder="e.g. Biology" />
        </div>
        <div class="field">
          <label>HTML File(s)</label>
          <input type="file" name="files" accept=".html,.htm,text/html" multiple required disabled />
        </div>
        <button class="btn primary" type="submit" disabled>Upload HTML</button>
      </form>

      <div class="filter-bar" data-filter-category="html">
        <input type="search" class="search-input" placeholder="Search title, subject, or file..." aria-label="Search HTML lessons" />
        <select class="facet-select" aria-label="Filter by subject">
          <option value="">All Subjects</option>
        </select>
        <button type="button" class="btn clear-filter-btn">Clear</button>
        <span class="card-meta filter-count"></span>
      </div>

      <div id="htmlGrid" class="grid"></div>
    </section>

    <div id="statusBar" class="status">Ready.</div>
  </div>

  <dialog id="lightboxDialog" aria-label="Travel photo lightbox">
    <div class="lightbox-layout">
      <div class="lightbox-top">
        <span id="lightboxCounter" class="card-meta">Photo 1 of 1</span>
        <div style="display:flex; gap:8px;">
          <a id="lightboxDownload" class="btn primary" href="#" download target="_blank" rel="noopener">Download</a>
          <button id="closeLightbox" class="btn" type="button">Close (Esc)</button>
        </div>
      </div>

      <div class="lightbox-stage">
        <button id="prevPhotoBtn" class="nav-arrow prev" type="button" aria-label="Previous photo">‹</button>
        <img id="lightboxImg" src="" alt="" />
        <button id="nextPhotoBtn" class="nav-arrow next" type="button" aria-label="Next photo">›</button>
      </div>

      <div class="lightbox-caption">
        <div class="lightbox-sub">
          <h2 id="lightboxTitle" class="lightbox-title"></h2>
          <span id="lightboxLocation" class="badge"></span>
        </div>
        <span id="lightboxFileMeta" class="card-meta"></span>
      </div>
    </div>
  </dialog>

  <dialog id="previewDialog">
    <div class="modal-head">
      <strong id="previewTitle">Lesson Preview</strong>
      <button class="btn" id="closePreview" type="button">Close</button>
    </div>
    <iframe id="previewFrame" sandbox="allow-scripts"></iframe>
  </dialog>

  <script type="module">
    import { createClient } from 'https://esm.sh/@supabase/supabase-js@2';

    const SUPABASE_URL = 'https://YOUR-PROJECT-REF.supabase.co';
    const SUPABASE_ANON_KEY = 'YOUR-SUPABASE-ANON-KEY';
    const BUCKET = 'hub-assets';
    const TABLE = 'hub_items';

    const supabase = createClient(SUPABASE_URL, SUPABASE_ANON_KEY);

    const grids = {
      photos: document.getElementById('photoGrid'),
      ppts: document.getElementById('pptGrid'),
      html: document.getElementById('htmlGrid'),
    };

    const statusBar = document.getElementById('statusBar');
    const authState = document.getElementById('authState');
    const loginForm = document.getElementById('loginForm');
    const logoutBtn = document.getElementById('logoutBtn');

    const previewDialog = document.getElementById('previewDialog');
    const previewFrame = document.getElementById('previewFrame');
    const previewTitle = document.getElementById('previewTitle');
    document.getElementById('closePreview').onclick = () => previewDialog.close();

    const lightboxDialog = document.getElementById('lightboxDialog');
    const lightboxImg = document.getElementById('lightboxImg');
    const lightboxTitle = document.getElementById('lightboxTitle');
    const lightboxLocation = document.getElementById('lightboxLocation');
    const lightboxFileMeta = document.getElementById('lightboxFileMeta');
    const lightboxCounter = document.getElementById('lightboxCounter');
    const lightboxDownload = document.getElementById('lightboxDownload');
    const prevPhotoBtn = document.getElementById('prevPhotoBtn');
    const nextPhotoBtn = document.getElementById('nextPhotoBtn');
    document.getElementById('closeLightbox').onclick = () => lightboxDialog.close();

    let isSignedIn = false;
    let allItems = [];
    let photoItems = [];
    let activePhotoIndex = 0;

    const setStatus = msg => { statusBar.textContent = msg; };
    const safeName = name => name.replace(/[^a-zA-Z0-9._-]/g, '_');
    const formatSize = bytes => bytes ? `${(bytes / 1024 / 1024).toFixed(2)} MB` : '';

    const filterBars = {};
    document.querySelectorAll('.filter-bar').forEach(bar => {
      const cat = bar.dataset.filterCategory;
      const searchInput = bar.querySelector('.search-input');
      const facetSelect = bar.querySelector('.facet-select');
      const clearBtn = bar.querySelector('.clear-filter-btn');
      const countEl = bar.querySelector('.filter-count');

      filterBars[cat] = { searchInput, facetSelect, clearBtn, countEl };

      searchInput.addEventListener('input', () => renderCategory(cat));
      facetSelect.addEventListener('change', () => renderCategory(cat));
      clearBtn.addEventListener('click', () => {
        searchInput.value = '';
        facetSelect.value = '';
        renderCategory(cat);
      });
    });

    function openLightbox(index) {
      if (!photoItems.length) return;
      activePhotoIndex = (index + photoItems.length) % photoItems.length;
      const photo = photoItems[activePhotoIndex];

      lightboxImg.src = photo.url;
      lightboxImg.alt = photo.title;
      lightboxTitle.textContent = photo.title;
      lightboxLocation.textContent = photo.location ? `Location: ${photo.location}` : 'Location: Unspecified';
      lightboxFileMeta.textContent = `${photo.file_name} • ${formatSize(photo.file_size)}`;
      lightboxCounter.textContent = `Photo ${activePhotoIndex + 1} of ${photoItems.length}`;
      lightboxDownload.href = photo.url;
      lightboxDownload.download = photo.file_name;

      const showNav = photoItems.length > 1;
      prevPhotoBtn.style.display = showNav ? 'block' : 'none';
      nextPhotoBtn.style.display = showNav ? 'block' : 'none';

      if (!lightboxDialog.open) lightboxDialog.showModal();
    }

    prevPhotoBtn.onclick = () => openLightbox(activePhotoIndex - 1);
    nextPhotoBtn.onclick = () => openLightbox(activePhotoIndex + 1);

    lightboxDialog.addEventListener('keydown', e => {
      if (e.key === 'ArrowLeft') { e.preventDefault(); openLightbox(activePhotoIndex - 1); }
      if (e.key === 'ArrowRight') { e.preventDefault(); openLightbox(activePhotoIndex + 1); }
    });

    const tabButtons = document.querySelectorAll('.tab-btn');
    const sections = document.querySelectorAll('.section');
    tabButtons.forEach(btn => {
      btn.addEventListener('click', () => {
        tabButtons.forEach(b => b.classList.remove('active'));
        sections.forEach(s => s.classList.remove('active'));
        btn.classList.add('active');
        document.getElementById(btn.dataset.tab).classList.add('active');
      });
    });

    loginForm.addEventListener('submit', async e => {
      e.preventDefault();
      const email = document.getElementById('emailInput').value.trim();
      const password = document.getElementById('passwordInput').value;
      const { error } = await supabase.auth.signInWithPassword({ email, password });
      if (error) return setStatus(`Sign-in error: ${error.message}`);
      loginForm.reset();
      setStatus('Signed in.');
    });

    logoutBtn.addEventListener('click', async () => {
      await supabase.auth.signOut();
      setStatus('Signed out.');
    });

    function syncAuthUI(session) {
      isSignedIn = Boolean(session?.user);
      loginForm.hidden = isSignedIn;
      logoutBtn.hidden = !isSignedIn;
      authState.textContent = isSignedIn
        ? `Signed in as ${session.user.email}`
        : 'Viewing public hub (sign in to upload, edit, or delete).';

      document.querySelectorAll('.upload-form input[type="file"], .upload-form button[type="submit"]').forEach(el => {
        el.disabled = !isSignedIn;
      });
      loadItems();
    }

    supabase.auth.onAuthStateChange((_event, session) => syncAuthUI(session));

    function syncFacetOptions(category) {
      const bar = filterBars[category];
      if (!bar) return;

      const facetField = category === 'photos' ? 'location' : 'subject';
      const defaultLabel = category === 'photos' ? 'All Locations' : 'All Subjects';
      const previousValue = bar.facetSelect.value;

      const uniqueValues = Array.from(new Set(
        allItems
          .filter(item => item.category === category && item[facetField])
          .map(item => item[facetField].trim())
          .filter(Boolean)
      )).sort((a, b) => a.localeCompare(b));

      bar.facetSelect.innerHTML = `<option value="">${defaultLabel}</option>` +
        uniqueValues.map(val => `<option value="${val.replace(/"/g, '"')}">${val}</option>`).join('');

      bar.facetSelect.value = uniqueValues.includes(previousValue) ? previousValue : '';
    }

    function renderCategory(category) {
      const grid = grids[category];
      const bar = filterBars[category];
      if (!grid || !bar) return;

      const query = bar.searchInput.value.trim().toLowerCase();
      const facetValue = bar.facetSelect.value;
      const facetField = category === 'photos' ? 'location' : 'subject';

      const categoryItems = allItems.filter(item => item.category === category);
      const filtered = categoryItems.filter(item => {
        if (facetValue && (item[facetField] || '').trim() !== facetValue) return false;
        if (!query) return true;
        const haystack = [item.title, item.location, item.subject, item.file_name]
          .filter(Boolean).join(' ').toLowerCase();
        return haystack.includes(query);
      });

      bar.countEl.textContent = `Showing ${filtered.length} of ${categoryItems.length}`;
      if (category === 'photos') photoItems = filtered;

      grid.innerHTML = '';

      if (!filtered.length) {
        const empty = document.createElement('div');
        empty.className = 'empty-state';
        empty.textContent = categoryItems.length
          ? 'No items match your current search or filter.'
          : 'No items uploaded in this section yet.';
        grid.appendChild(empty);
        return;
      }

      filtered.forEach((item, index) => {
        const tagText = category === 'photos'
          ? (item.location ? `Location: ${item.location}` : 'Travel Photo')
          : (item.subject ? `Subject: ${item.subject}` : 'General');

        const card = document.createElement('article');
        card.className = 'card';
        card.innerHTML = `
          ${category === 'photos' ? `<img class="photo-thumb" src="${item.url}" alt="${item.title}" loading="lazy" />` : ''}
          <div class="card-body">
            <span class="badge">${tagText}</span>
            <div class="card-title">${item.title}</div>
            <div class="card-meta">${item.file_name} • ${formatSize(item.file_size)}</div>
            <div class="actions">
              ${category === 'photos' ? `<button class="btn primary view-btn" type="button">View Fullscreen</button>` : ''}
              ${category === 'html' ? `<button class="btn primary preview-btn" type="button">Preview</button>` : ''}
              <a class="btn ${category === 'ppts' ? 'primary' : ''}" href="${item.url}" download="${item.file_name}" target="_blank" rel="noopener">Download</a>
              ${isSignedIn ? `<button class="btn edit-btn" type="button">Edit Info</button><button class="btn delete-btn" type="button">Delete</button>` : ''}
            </div>
          </div>
        `;

        if (category === 'photos') {
          card.querySelector('.photo-thumb').onclick = () => openLightbox(index);
          card.querySelector('.view-btn').onclick = () => openLightbox(index);
        }

        if (category === 'html') {
          card.querySelector('.preview-btn').onclick = async () => {
            const res = await fetch(item.url);
            const htmlText = await res.text();
            previewTitle.textContent = item.title;
            previewFrame.srcdoc = htmlText;
            previewDialog.showModal();
          };
        }

        if (isSignedIn) {
          card.querySelector('.edit-btn').onclick = async () => {
            const nextTitle = prompt('Title:', item.title);
            if (nextTitle === null) return;

            const updates = { title: nextTitle.trim() || item.title };
            if (category === 'photos') {
              const nextLoc = prompt('Travel location:', item.location || '');
              if (nextLoc === null) return;
              updates.location = nextLoc.trim() || null;
            } else {
              const nextSub = prompt('Subject:', item.subject || '');
              if (nextSub === null) return;
              updates.subject = nextSub.trim() || null;
            }

            const { error: updErr } = await supabase.from(TABLE).update(updates).eq('id', item.id);
            if (updErr) return setStatus(`Update failed: ${updErr.message}`);
            setStatus(`Updated "${updates.title}".`);
            loadItems();
          };

          card.querySelector('.delete-btn').onclick = async () => {
            const { error: stErr } = await supabase.storage.from(BUCKET).remove([item.storage_path]);
            if (stErr) return setStatus(`Storage delete failed: ${stErr.message}`);
            const { error: dbErr } = await supabase.from(TABLE).delete().eq('id', item.id);
            if (dbErr) return setStatus(`Database delete failed: ${dbErr.message}`);
            setStatus(`Deleted "${item.title}".`);
            loadItems();
          };
        }

        grid.appendChild(card);
      });
    }

    async function loadItems() {
      const { data, error } = await supabase
        .from(TABLE)
        .select('*')
        .order('created_at', { ascending: false });

      if (error) return setStatus(`Error loading items: ${error.message}`);

      allItems = (data || []).map(item => {
        const { data: pub } = supabase.storage.from(BUCKET).getPublicUrl(item.storage_path);
        return { ...item, url: pub.publicUrl };
      });

      Object.keys(grids).forEach(cat => {
        syncFacetOptions(cat);
        renderCategory(cat);
      });
    }

    document.querySelectorAll('.upload-form').forEach(form => {
      form.addEventListener('submit', async e => {
        e.preventDefault();
        if (!isSignedIn) return;

        const category = form.dataset.category;
        const fd = new FormData(form);
        const customTitle = (fd.get('title') || '').toString().trim();
        const location = (fd.get('location') || '').toString().trim() || null;
        const subject = (fd.get('subject') || '').toString().trim() || null;
        const files = Array.from(form.querySelector('input[type="file"]').files || []);
        if (!files.length) return;

        for (let i = 0; i < files.length; i++) {
          const file = files[i];
          const storagePath = `${category}/${Date.now()}-${safeName(file.name)}`;
          setStatus(`Uploading ${file.name}...`);

          const { error: upErr } = await supabase.storage.from(BUCKET).upload(storagePath, file, {
            cacheControl: '3600',
            upsert: false,
            contentType: category === 'html' ? 'text/html' : file.type || undefined,
          });
          if (upErr) {
            setStatus(`Upload failed for ${file.name}: ${upErr.message}`);
            continue;
          }

          const title = files.length === 1 && customTitle
            ? customTitle
            : (customTitle ? `${customTitle} (${i + 1})` : file.name);

          const { error: dbErr } = await supabase.from(TABLE).insert({
            category,
            title,
            location: category === 'photos' ? location : null,
            subject: category === 'photos' ? null : subject,
            storage_path: storagePath,
            file_name: file.name,
            file_size: file.size,
          });
          if (dbErr) {
            setStatus(`Metadata save failed for ${file.name}: ${dbErr.message}`);
            continue;
          }
          setStatus(`Saved "${title}".`);
        }

        form.reset();
        loadItems();
      });
    });

    const { data: { session } } = await supabase.auth.getSession();
    syncAuthUI(session);
  </script>
</body>
</html>

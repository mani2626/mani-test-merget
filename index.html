<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ticketing Tool</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: Arial, sans-serif; background: #f0f2f5; padding: 24px; }
    h1 { margin-bottom: 20px; color: #333; }

    .form-card, .ticket-card {
      background: #fff;
      border-radius: 8px;
      padding: 20px;
      margin-bottom: 16px;
      box-shadow: 0 1px 4px rgba(0,0,0,0.1);
    }

    .form-card h2 { margin-bottom: 14px; font-size: 16px; color: #555; }

    .form-row { display: flex; gap: 10px; flex-wrap: wrap; margin-bottom: 10px; }
    .form-row input, .form-row select, .form-row textarea {
      flex: 1; padding: 8px 10px; border: 1px solid #ccc;
      border-radius: 6px; font-size: 14px; min-width: 160px;
    }
    .form-row textarea { resize: vertical; min-height: 60px; }
    button.btn-primary {
      padding: 9px 20px; background: #4f46e5; color: #fff;
      border: none; border-radius: 6px; cursor: pointer; font-size: 14px;
    }
    button.btn-primary:hover { background: #4338ca; }

    #ticket-list h2 { margin-bottom: 12px; color: #555; font-size: 16px; }

    .ticket-card { display: flex; justify-content: space-between; align-items: flex-start; gap: 12px; }
    .ticket-info { flex: 1; }
    .ticket-title { font-weight: bold; font-size: 15px; color: #222; margin-bottom: 4px; }
    .ticket-desc { font-size: 13px; color: #666; margin-bottom: 6px; }
    .ticket-meta { font-size: 12px; color: #888; }

    .badge {
      display: inline-block; padding: 2px 10px; border-radius: 12px;
      font-size: 12px; font-weight: bold; text-transform: capitalize;
    }
    .badge-open    { background: #dbeafe; color: #1d4ed8; }
    .badge-in-progress { background: #fef9c3; color: #854d0e; }
    .badge-closed  { background: #dcfce7; color: #166534; }

    .ticket-actions { display: flex; flex-direction: column; gap: 6px; align-items: flex-end; }
    .ticket-actions select {
      padding: 5px 8px; border: 1px solid #ccc;
      border-radius: 6px; font-size: 13px; cursor: pointer;
    }
    .btn-delete {
      padding: 5px 12px; background: #fee2e2; color: #dc2626;
      border: none; border-radius: 6px; cursor: pointer; font-size: 12px;
    }
    .btn-delete:hover { background: #fecaca; }

    #empty-msg { color: #aaa; font-size: 14px; text-align: center; padding: 20px; }

    .filter-bar { display: flex; gap: 10px; flex-wrap: wrap; margin-bottom: 16px; align-items: center; }
    .filter-bar input { flex: 1; padding: 8px 10px; border: 1px solid #ccc; border-radius: 6px; font-size: 14px; min-width: 160px; }
    .filter-bar select { padding: 8px 10px; border: 1px solid #ccc; border-radius: 6px; font-size: 14px; cursor: pointer; }
    .filter-bar label { font-size: 13px; color: #666; white-space: nowrap; }
    .btn-clear { padding: 8px 14px; background: #e5e7eb; color: #374151; border: none; border-radius: 6px; cursor: pointer; font-size: 13px; }
    .btn-clear:hover { background: #d1d5db; }
  </style>
</head>
<body>
  <h1>Ticketing Tool</h1>

  <div class="form-card">
    <h2>Create New Ticket</h2>
    <div class="form-row">
      <input type="text" id="ticket-title" placeholder="Ticket title" />
    </div>
    <div class="form-row">
      <textarea id="ticket-desc" placeholder="Description (optional)"></textarea>
    </div>
    <div class="form-row">
      <button class="btn-primary" onclick="createTicket()">+ Create Ticket</button>
    </div>
  </div>

  <div id="ticket-list">
    <h2>All Tickets</h2>
    <div class="filter-bar">
      <input type="text" id="search-input" placeholder="Search by title or description..." oninput="render()" />
      <label>Status:</label>
      <select id="status-filter" onchange="render()">
        <option value="">All</option>
        <option value="open">Open</option>
        <option value="in-progress">In Progress</option>
        <option value="closed">Closed</option>
      </select>
      <button class="btn-clear" onclick="clearFilters()">Clear</button>
    </div>
    <div id="tickets-container"></div>
  </div>

  <script>
    let tickets = JSON.parse(localStorage.getItem('tickets') || '[]');
    let nextId = parseInt(localStorage.getItem('nextId') || '1');

    function save() {
      localStorage.setItem('tickets', JSON.stringify(tickets));
      localStorage.setItem('nextId', String(nextId));
    }

    function createTicket() {
      const title = document.getElementById('ticket-title').value.trim();
      if (!title) { alert('Please enter a ticket title.'); return; }
      const desc = document.getElementById('ticket-desc').value.trim();
      tickets.unshift({ id: nextId++, title, desc, status: 'open', createdAt: new Date().toLocaleString() });
      document.getElementById('ticket-title').value = '';
      document.getElementById('ticket-desc').value = '';
      save();
      render();
    }

    function updateStatus(id, status) {
      const t = tickets.find(t => t.id === id);
      if (t) { t.status = status; save(); render(); }
    }

    function deleteTicket(id) {
      tickets = tickets.filter(t => t.id !== id);
      save();
      render();
    }

    function badgeClass(status) {
      return { open: 'badge-open', 'in-progress': 'badge-in-progress', closed: 'badge-closed' }[status] || '';
    }

    function clearFilters() {
      document.getElementById('search-input').value = '';
      document.getElementById('status-filter').value = '';
      render();
    }

    function render() {
      const container = document.getElementById('tickets-container');
      const query = (document.getElementById('search-input')?.value || '').trim().toLowerCase();
      const statusFilter = document.getElementById('status-filter')?.value || '';
      const filtered = tickets.filter(t => {
        const matchesQuery = !query || t.title.toLowerCase().includes(query) || t.desc.toLowerCase().includes(query);
        const matchesStatus = !statusFilter || t.status === statusFilter;
        return matchesQuery && matchesStatus;
      });
      if (filtered.length === 0) {
        container.innerHTML = tickets.length === 0
          ? '<div id="empty-msg">No tickets yet. Create one above.</div>'
          : '<div id="empty-msg">No tickets match your filters.</div>';
        return;
      }
      container.innerHTML = filtered.map(t => `
        <div class="ticket-card">
          <div class="ticket-info">
            <div class="ticket-title">#${t.id} &mdash; ${escHtml(t.title)}</div>
            ${t.desc ? `<div class="ticket-desc">${escHtml(t.desc)}</div>` : ''}
            <div class="ticket-meta">Created: ${t.createdAt} &nbsp;|&nbsp;
              <span class="badge ${badgeClass(t.status)}">${t.status}</span>
            </div>
          </div>
          <div class="ticket-actions">
            <select onchange="updateStatus(${t.id}, this.value)">
              <option value="open"        ${t.status === 'open'         ? 'selected' : ''}>Open</option>
              <option value="in-progress" ${t.status === 'in-progress'  ? 'selected' : ''}>In Progress</option>
              <option value="closed"      ${t.status === 'closed'       ? 'selected' : ''}>Closed</option>
            </select>
            <button class="btn-delete" onclick="deleteTicket(${t.id})">Delete</button>
          </div>
        </div>
      `).join('');
    }


    function escHtml(str) {
      return str.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');
    }

    render();
  </script>
</body>
</html>

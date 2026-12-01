  <!DOCTYPE html>
  <html lang="es">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>HogarPuntos — Checklist y Recompensas Compartidas</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
      body { font-family: 'Plus Jakarta Sans', sans-serif; }
      .tab-active { background-color: #111827; color: #ffffff; }
      .avatar-ring { box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08); }
    </style>
  </head>
  <body class="bg-slate-50 text-slate-800 min-h-screen pb-24">
  
    <!-- Barra superior de sincronización -->
    <header class="bg-white border-b border-slate-200 sticky top-0 z-30">
      <div class="max-w-4xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-2">
        <div class="flex items-center gap-2.5">
          <div class="w-9 h-9 rounded-xl bg-indigo-600 text-white flex items-center justify-center font-extrabold text-lg shadow-sm">
            HP
          </div>
          <div>S
            <h1 class="font-extrabold text-slate-900 leading-tight text-base sm:text-lg">HogarPuntos</h1>
            <p class="text-xs text-slate-500">Checklist semanal y tienda compartida</p>
          </div>
        </div>
  
        <div class="flex items-center gap-2">
          <span id="syncStatusBadge" class="inline-flex items-center gap-1.5 text-xs font-medium px-2.5 py-1 rounded-full bg-amber-50 text-amber-700 border border-amber-200">
            <span id="syncDot" class="w-2 h-2 rounded-full bg-amber-500"></span>
            <span id="syncStatusText">Conectando...</span>
          </span>
          <button onclick="openSyncModal()" class="text-xs font-semibold px-3 py-1.5 rounded-lg bg-indigo-50 hover:bg-indigo-100 text-indigo-700 border border-indigo-200 transition flex items-center gap-1.5">
            <span>Conectar 2° celular</span>
          </button>
        </div>
      </div>
    </header>
  
    <main class="max-w-4xl mx-auto px-4 pt-5 space-y-6">
  
      <!-- Tarjetas de los 2 Jugadores -->
      <section class="grid grid-cols-1 sm:grid-cols-2 gap-3" id="playersContainer">
      </section>
  
      <!-- Indicador de jugador activo -->
      <div class="bg-white border border-slate-200 rounded-2xl p-3.5 flex flex-wrap items-center justify-between gap-3 shadow-sm">
        <div class="flex items-center gap-2.5">
          <span class="text-xs uppercase tracking-wider font-bold text-slate-400">Perfil activo:</span>
          <span id="activePlayerBanner" class="font-bold text-sm px-3 py-1 rounded-full bg-indigo-50 text-indigo-700 inline-flex items-center gap-1.5">Jugador 1</span>
        </div>
        <div class="flex items-center gap-2">
          <button onclick="forceSyncNow()" title="Actualizar ahora" class="text-xs font-semibold px-2.5 py-1.5 rounded-lg border border-slate-200 hover:bg-slate-50 text-slate-600 transition">
            ↻ Actualizar
          </button>
          <button onclick="openPlayerModal()" class="text-xs font-semibold px-3 py-1.5 rounded-lg border border-slate-200 hover:bg-slate-50 text-slate-600 transition">
            Editar perfiles
          </button>
          <button onclick="resetWeeklyTasks()" class="text-xs font-semibold px-3 py-1.5 rounded-lg bg-amber-50 hover:bg-amber-100 text-amber-800 border border-amber-200 transition">
            Nueva semana
          </button>
        </div>
      </div>
  
      <!-- Navegación por pestañas -->
      <nav class="grid grid-cols-3 gap-1.5 bg-slate-200/70 p-1.5 rounded-2xl">
        <button onclick="switchTab('tasks')" id="tab-tasks" class="tab-active py-2.5 px-3 rounded-xl text-xs sm:text-sm font-bold transition">
          Checklist Semanal
        </button>
        <button onclick="switchTab('rewards')" id="tab-rewards" class="py-2.5 px-3 rounded-xl text-xs sm:text-sm font-bold text-slate-600 hover:text-slate-900 transition">
          Beneficios y Canje
        </button>
        <button onclick="switchTab('history')" id="tab-history" class="py-2.5 px-3 rounded-xl text-xs sm:text-sm font-bold text-slate-600 hover:text-slate-900 transition">
          Historial
        </button>
      </nav>
  
      <!-- SECCIÓN 1: CHECKLIST SEMANAL -->
      <section id="view-tasks" class="space-y-4">
        <div class="flex items-center justify-between">
          <div>
            <h2 class="font-bold text-slate-900 text-base sm:text-lg">Tareas de la semana</h2>
            <p class="text-xs text-slate-500">Marca las tareas que completes para sumar puntos a tu perfil activo.</p>
          </div>
          <button onclick="openTaskModal()" class="bg-indigo-600 hover:bg-indigo-700 text-white text-xs sm:text-sm font-bold px-3.5 py-2 rounded-xl shadow-sm transition">
            + Nueva tarea
          </button>
        </div>
  
        <div id="tasksList" class="space-y-2.5">
        </div>
      </section>
  
      <!-- SECCIÓN 2: BENEFICIOS EDITABLES Y CANJE -->
      <section id="view-rewards" class="hidden space-y-4">
        <div class="flex items-center justify-between">
          <div>
            <h2 class="font-bold text-slate-900 text-base sm:text-lg">Beneficios redimibles</h2>
            <p class="text-xs text-slate-500">Canjea tus puntos acumulados o edita los premios disponibles.</p>
          </div>
          <button onclick="openRewardModal()" class="bg-indigo-600 hover:bg-indigo-700 text-white text-xs sm:text-sm font-bold px-3.5 py-2 rounded-xl shadow-sm transition">
            + Agregar beneficio
          </button>
        </div>
  
        <div id="rewardsList" class="grid grid-cols-1 sm:grid-cols-2 gap-3">
        </div>
      </section>
  
      <!-- SECCIÓN 3: HISTORIAL -->
      <section id="view-history" class="hidden space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div>
            <h2 class="font-bold text-slate-900 text-base sm:text-lg">Historial de puntos</h2>
            <p class="text-xs text-slate-500">Registro detallado de tareas completadas y beneficios canjeados.</p>
          </div>
          <div class="flex items-center gap-2">
            <select id="historyPlayerFilter" onchange="renderHistory()" class="text-xs font-semibold bg-white border border-slate-200 rounded-lg px-2.5 py-1.5 text-slate-700">
              <option value="all">Todos los jugadores</option>
              <option value="p1">Jugador 1</option>
              <option value="p2">Jugador 2</option>
            </select>
            <select id="historyTypeFilter" onchange="renderHistory()" class="text-xs font-semibold bg-white border border-slate-200 rounded-lg px-2.5 py-1.5 text-slate-700">
              <option value="all">Todos los movimientos</option>
              <option value="earn">Ingresos (+)</option>
              <option value="redeem">Canjes (-)</option>
            </select>
          </div>
        </div>
  
        <div id="historyList" class="space-y-2">
        </div>
      </section>
  
    </main>
  
    <!-- MODAL SINCRONIZACIÓN -->
    <div id="syncModal" class="fixed inset-0 bg-slate-900/50 hidden items-center justify-center p-4 z-50">
      <div class="bg-white rounded-2xl max-w-md w-full p-5 space-y-4 shadow-xl">
        <div class="flex items-center justify-between">
          <h3 class="font-extrabold text-slate-900 text-lg">Conectar dos celulares</h3>
          <button onclick="closeModal('syncModal')" class="text-slate-400 hover:text-slate-600 font-bold text-lg">&times;</button>
        </div>
  
        <div id="cloudReadySection" class="space-y-3">
          <p class="text-xs text-slate-600 leading-relaxed">
            Comparte este <strong>Código de Sala</strong> con el otro celular (por WhatsApp) para que ambos vean y editen exactamente lo mismo en tiempo real:
          </p>
  
          <div class="bg-indigo-50 border border-indigo-200 rounded-xl p-3 space-y-2">
            <span class="text-[11px] uppercase font-bold text-indigo-500 block">Código de tu sala en la nube</span>
            <div class="flex items-center justify-between gap-2">
              <code id="modalCurrentRoom" class="font-mono font-bold text-xs sm:text-sm text-indigo-900 break-all">Generando...</code>
              <button onclick="copyRoomCode()" class="shrink-0 text-xs font-bold px-3 py-1.5 rounded-lg bg-indigo-600 hover:bg-indigo-700 text-white">
                Copiar código
              </button>
            </div>
            <button id="shareLinkBtn" onclick="copyDirectLink()" class="w-full text-xs font-bold py-2 rounded-lg bg-white border border-indigo-200 hover:bg-indigo-100/50 text-indigo-700 hidden">
              Copiar enlace directo para abrir en el otro celular
            </button>
          </div>
  
          <div class="space-y-2 pt-1">
            <label class="text-xs font-bold text-slate-700 block">¿Ya tienes el código del otro celular? Pégalo aquí:</label>
            <div class="flex gap-2">
              <input id="joinRoomInput" type="text" placeholder="Pega aquí el código de sala" class="flex-1 border border-slate-300 rounded-xl px-3 py-2 text-xs font-mono focus:outline-none focus:ring-2 focus:ring-indigo-500" />
              <button onclick="joinRoom()" class="bg-slate-900 hover:bg-slate-800 text-white font-bold text-xs px-4 py-2 rounded-xl">
                Conectar
              </button>
            </div>
          </div>
        </div>
  
        <div id="syncErrorAlert" class="hidden bg-rose-50 border border-rose-200 rounded-xl p-3 text-xs text-rose-700 space-y-1">
          <p class="font-bold">Aviso de conexión:</p>
          <p id="syncErrorMsg">No se pudo conectar con el servidor de sincronización.</p>
        </div>
  
        <div class="pt-2 border-t border-slate-100 flex justify-between items-center">
          <button onclick="createNewCloudRoom(true)" class="text-xs font-semibold text-slate-500 hover:text-slate-800 underline">
            Crear sala nueva vacía
          </button>
          <button onclick="closeModal('syncModal')" class="text-xs font-bold px-4 py-2 rounded-xl bg-slate-100 text-slate-700">
            Cerrar
          </button>
        </div>
      </div>
    </div>
  
    <!-- MODAL TAREA -->
    <div id="taskModal" class="fixed inset-0 bg-slate-900/50 hidden items-center justify-center p-4 z-50">
      <div class="bg-white rounded-2xl max-w-md w-full p-5 space-y-4 shadow-xl">
        <div class="flex items-center justify-between">
          <h3 id="taskModalTitle" class="font-extrabold text-slate-900 text-lg">Nueva tarea semanal</h3>
          <button onclick="closeModal('taskModal')" class="text-slate-400 hover:text-slate-600 font-bold text-lg">&times;</button>
        </div>
        <input type="hidden" id="editTaskId" />
        <div class="space-y-3">
          <div>
            <label class="text-xs font-bold text-slate-700 block mb-1">Nombre de la tarea</label>
            <input id="taskTitleInput" type="text" placeholder="Ej: Poner a lavar la ropa" class="w-full border border-slate-300 rounded-xl px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
          <div>
            <label class="text-xs font-bold text-slate-700 block mb-1">Puntos que otorga (acepta decimales)</label>
            <input id="taskPointsInput" type="number" step="0.5" min="0.5" placeholder="Ej: 1.5" class="w-full border border-slate-300 rounded-xl px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
        </div>
        <div class="flex justify-end gap-2 pt-2">
          <button onclick="closeModal('taskModal')" class="text-xs font-bold px-4 py-2 rounded-xl bg-slate-100 text-slate-700">Cancelar</button>
          <button onclick="saveTask()" class="text-xs font-bold px-4 py-2 rounded-xl bg-indigo-600 text-white hover:bg-indigo-700">Guardar tarea</button>
        </div>
      </div>
    </div>
  
    <!-- MODAL BENEFICIO -->
    <div id="rewardModal" class="fixed inset-0 bg-slate-900/50 hidden items-center justify-center p-4 z-50">
      <div class="bg-white rounded-2xl max-w-md w-full p-5 space-y-4 shadow-xl">
        <div class="flex items-center justify-between">
          <h3 id="rewardModalTitle" class="font-extrabold text-slate-900 text-lg">Nuevo beneficio</h3>
          <button onclick="closeModal('rewardModal')" class="text-slate-400 hover:text-slate-600 font-bold text-lg">&times;</button>
        </div>
        <input type="hidden" id="editRewardId" />
        <div class="space-y-3">
          <div>
            <label class="text-xs font-bold text-slate-700 block mb-1">Descripción del beneficio o regalo</label>
            <input id="rewardTitleInput" type="text" placeholder="Ej: 3 horas seguidas jugando en el celular sin interrupciones" class="w-full border border-slate-300 rounded-xl px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
          <div>
            <label class="text-xs font-bold text-slate-700 block mb-1">Costo en puntos</label>
            <input id="rewardCostInput" type="number" step="0.5" min="0.5" placeholder="Ej: 5" class="w-full border border-slate-300 rounded-xl px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
        </div>
        <div class="flex justify-end gap-2 pt-2">
          <button onclick="closeModal('rewardModal')" class="text-xs font-bold px-4 py-2 rounded-xl bg-slate-100 text-slate-700">Cancelar</button>
          <button onclick="saveReward()" class="text-xs font-bold px-4 py-2 rounded-xl bg-indigo-600 text-white hover:bg-indigo-700">Guardar beneficio</button>
        </div>
      </div>
    </div>
  
    <!-- MODAL EDITAR PERFILES Y PERSONAJES -->
    <div id="playerModal" class="fixed inset-0 bg-slate-900/50 hidden items-center justify-center p-4 z-50 overflow-y-auto">
      <div class="bg-white rounded-2xl max-w-lg w-full p-5 space-y-5 shadow-xl my-auto">
        <div class="flex items-center justify-between">
          <h3 class="font-extrabold text-slate-900 text-lg">Personalizar jugadores</h3>
          <button onclick="closeModal('playerModal')" class="text-slate-400 hover:text-slate-600 font-bold text-lg">&times;</button>
        </div>
  
        <!-- Jugador 1 -->
        <div class="bg-indigo-50/60 border border-indigo-100 rounded-2xl p-3.5 space-y-3">
          <div class="flex items-center gap-3">
            <div id="p1PreviewAvatar" class="w-12 h-12 rounded-2xl bg-white border border-indigo-200 flex items-center justify-center overflow-hidden shrink-0 shadow-sm"></div>
            <div class="flex-1">
              <label class="text-xs font-bold text-indigo-900 block mb-1">Nombre Jugador 1</label>
              <input id="p1NameInput" type="text" class="w-full border border-indigo-200 bg-white rounded-xl px-3 py-1.5 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            </div>
          </div>
          <div>
            <span class="text-[11px] font-bold text-slate-500 block mb-1.5">Elige un personaje cute o sube tu foto:</span>
            <div id="p1AvatarGrid" class="grid grid-cols-5 sm:grid-cols-7 gap-2"></div>
          </div>
        </div>
  
        <!-- Jugador 2 -->
        <div class="bg-rose-50/60 border border-rose-100 rounded-2xl p-3.5 space-y-3">
          <div class="flex items-center gap-3">
            <div id="p2PreviewAvatar" class="w-12 h-12 rounded-2xl bg-white border border-rose-200 flex items-center justify-center overflow-hidden shrink-0 shadow-sm"></div>
            <div class="flex-1">
              <label class="text-xs font-bold text-rose-900 block mb-1">Nombre Jugador 2</label>
              <input id="p2NameInput" type="text" class="w-full border border-rose-200 bg-white rounded-xl px-3 py-1.5 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-rose-500" />
            </div>
          </div>
          <div>
            <span class="text-[11px] font-bold text-slate-500 block mb-1.5">Elige un personaje cute o sube tu foto:</span>
            <div id="p2AvatarGrid" class="grid grid-cols-5 sm:grid-cols-7 gap-2"></div>
          </div>
        </div>
  
        <input type="file" id="avatarFileInput" accept="image/*" class="hidden" onchange="handleCustomAvatarUpload(event)" />
  
        <div class="flex justify-end gap-2 pt-1">
          <button onclick="closeModal('playerModal')" class="text-xs font-bold px-4 py-2 rounded-xl bg-slate-100 text-slate-700">Cancelar</button>
          <button onclick="savePlayers()" class="text-xs font-bold px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white">Guardar perfiles</button>
        </div>
      </div>
    </div>
  
    <!-- TOAST NOTIFICACIÓN -->
    <div id="toast" class="fixed bottom-5 left-1/2 -translate-x-1/2 bg-slate-900 text-white text-xs font-semibold px-4 py-2.5 rounded-full shadow-lg opacity-0 pointer-events-none transition-opacity duration-300 z-50">
      Acción realizada
    </div>
  
    <script>
      // Personajes cute ilustrados en SVG (ligeros, nítidos y listos para sincronizar entre celulares)
      const CUTE_CHARACTERS = {
        cat: {
          name: 'Michi',
          svg: `<svg viewBox="0 0 100 100" class="w-full h-full"><rect width="100" height="100" fill="#FFE4E6"/><path d="M22 45 L18 16 L42 30 Z" fill="#FB7185"/><path d="M78 45 L82 16 L58 30 Z" fill="#FB7185"/><path d="M25 42 L22 22 L38 32 Z" fill="#FECDD3"/><path d="M75 42 L78 22 L62 32 Z" fill="#FECDD3"/><circle cx="50" cy="56" r="32" fill="#FFF1F2"/><circle cx="38" cy="52" r="4.5" fill="#1E293B"/><circle cx="62" cy="52" r="4.5" fill="#1E293B"/><circle cx="39.5" cy="50.5" r="1.5" fill="#FFFFFF"/><circle cx="63.5" cy="50.5" r="1.5" fill="#FFFFFF"/><ellipse cx="30" cy="60" rx="5" ry="3" fill="#FDA4AF"/><ellipse cx="70" cy="60" rx="5" ry="3" fill="#FDA4AF"/><path d="M46 60 Q50 64 54 60" stroke="#1E293B" stroke-width="2.5" fill="none" stroke-linecap="round"/><polygon points="47,57 53,57 50,60" fill="#FB7185"/></svg>`
        },
        bunny: {
          name: 'Conejito',
          svg: `<svg viewBox="0 0 100 100" class="w-full h-full"><rect width="100" height="100" fill="#EDE9FE"/><ellipse cx="36" cy="26" rx="9" ry="22" fill="#FFFFFF"/><ellipse cx="64" cy="26" rx="9" ry="22" fill="#FFFFFF"/><ellipse cx="36" cy="26" rx="4.5" ry="15" fill="#DDD6FE"/><ellipse cx="64" cy="26" rx="4.5" ry="15" fill="#DDD6FE"/><circle cx="50" cy="60" r="30" fill="#FFFFFF"/><circle cx="39" cy="56" r="4.5" fill="#1E293B"/><circle cx="61" cy="56" r="4.5" fill="#1E293B"/><circle cx="40.5" cy="54.5" r="1.5" fill="#FFFFFF"/><circle cx="62.5" cy="54.5" r="1.5" fill="#FFFFFF"/><ellipse cx="31" cy="64" rx="5" ry="3" fill="#FBCFE8"/><ellipse cx="69" cy="64" rx="5" ry="3" fill="#FBCFE8"/><path d="M46 65 Q50 69 54 65" stroke="#1E293B" stroke-width="2.5" fill="none" stroke-linecap="round"/><circle cx="50" cy="62" r="2.5" fill="#F472B6"/></svg>`
        },
        bear: {
          name: 'Osito',
          svg: `<svg viewBox="0 0 100 100" class="w-full h-full"><rect width="100" height="100" fill="#FEF3C7"/><circle cx="26" cy="32" r="12" fill="#D97706"/><circle cx="74" cy="32" r="12" fill="#D97706"/><circle cx="26" cy="32" r="6" fill="#FDE68A"/><circle cx="74" cy="32" r="6" fill="#FDE68A"/><circle cx="50" cy="56" r="32" fill="#F59E0B"/><ellipse cx="50" cy="64" rx="14" ry="11" fill="#FEF3C7"/><circle cx="38" cy="50" r="4.5" fill="#1E293B"/><circle cx="62" cy="50" r="4.5" fill="#1E293B"/><circle cx="39.5" cy="48.5" r="1.5" fill="#FFFFFF"/><circle cx="63.5" cy="48.5" r="1.5" fill="#FFFFFF"/><ellipse cx="50" cy="60" rx="4.5" ry="3" fill="#78350F"/><path d="M46 66 Q50 70 54 66" stroke="#78350F" stroke-width="2.5" fill="none" stroke-linecap="round"/></svg>`
        },
        frog: {
          name: 'Ranita',
          svg: `<svg viewBox="0 0 100 100" class="w-full h-full"><rect width="100" height="100" fill="#DCFCE7"/><circle cx="33" cy="34" r="12" fill="#4ADE80"/><circle cx="67" cy="34" r="12" fill="#4ADE80"/><circle cx="33" cy="34" r="7" fill="#FFFFFF"/><circle cx="67" cy="34" r="7" fill="#FFFFFF"/><circle cx="34" cy="34" r="4" fill="#1E293B"/><circle cx="66" cy="34" r="4" fill="#1E293B"/><ellipse cx="50" cy="60" rx="34" ry="26" fill="#4ADE80"/><ellipse cx="32" cy="62" rx="5" ry="3" fill="#FCA5A5"/><ellipse cx="68" cy="62" rx="5" ry="3" fill="#FCA5A5"/><path d="M41 64 Q50 72 59 64" stroke="#166534" stroke-width="3" fill="none" stroke-linecap="round"/></svg>`
        },
        panda: {
          name: 'Panda',
          svg: `<svg viewBox="0 0 100 100" class="w-full h-full"><rect width="100" height="100" fill="#E0F2FE"/><circle cx="25" cy="30" r="12" fill="#1E293B"/><circle cx="75" cy="30" r="12" fill="#1E293B"/><circle cx="50" cy="56" r="32" fill="#FFFFFF"/><ellipse cx="37" cy="52" rx="8" ry="10" transform="rotate(-15 37 52)" fill="#1E293B"/><ellipse cx="63" cy="52" rx="8" ry="10" transform="rotate(15 63 52)" fill="#1E293B"/><circle cx="38" cy="51" r="3.5" fill="#FFFFFF"/><circle cx="62" cy="51" r="3.5" fill="#FFFFFF"/><circle cx="38" cy="51" r="1.8" fill="#1E293B"/><circle cx="62" cy="51" r="1.8" fill="#1E293B"/><ellipse cx="50" cy="62" rx="4" ry="2.5" fill="#1E293B"/><path d="M45 67 Q50 71 55 67" stroke="#1E293B" stroke-width="2.5" fill="none" stroke-linecap="round"/></svg>`
        },
        fox: {
          name: 'Zorrito',
          svg: `<svg viewBox="0 0 100 100" class="w-full h-full"><rect width="100" height="100" fill="#FFEDD5"/><path d="M20 46 L18 15 L44 30 Z" fill="#EA580C"/><path d="M80 46 L82 15 L56 30 Z" fill="#EA580C"/><circle cx="50" cy="56" r="31" fill="#F97316"/><path d="M20 56 Q34 54 50 68 Q66 54 80 56 Q76 86 50 87 Q24 86 20 56 Z" fill="#FFF7ED"/><circle cx="37" cy="51" r="4.2" fill="#1E293B"/><circle cx="63" cy="51" r="4.2" fill="#1E293B"/><circle cx="38.5" cy="49.5" r="1.5" fill="#FFFFFF"/><circle cx="64.5" cy="49.5" r="1.5" fill="#FFFFFF"/><circle cx="50" cy="66" r="3.5" fill="#1E293B"/><path d="M46 71 Q50 74 54 71" stroke="#1E293B" stroke-width="2.2" fill="none" stroke-linecap="round"/></svg>`
        },
        puppy: {
          name: 'Perrito',
          svg: `<svg viewBox="0 0 100 100" class="w-full h-full"><rect width="100" height="100" fill="#FCE7F3"/><ellipse cx="22" cy="52" rx="10" ry="20" transform="rotate(15 22 52)" fill="#92400E"/><ellipse cx="78" cy="52" rx="10" ry="20" transform="rotate(-15 78 52)" fill="#92400E"/><circle cx="50" cy="55" r="30" fill="#FDE68A"/><ellipse cx="50" cy="64" rx="13" ry="10" fill="#FFFFFF"/><circle cx="38" cy="50" r="4.5" fill="#1E293B"/><circle cx="62" cy="50" r="4.5" fill="#1E293B"/><circle cx="39.5" cy="48.5" r="1.5" fill="#FFFFFF"/><circle cx="63.5" cy="48.5" r="1.5" fill="#FFFFFF"/><ellipse cx="50" cy="60" rx="4.5" ry="3.2" fill="#1E293B"/><path d="M46 66 Q50 70 54 66" stroke="#1E293B" stroke-width="2.5" fill="none" stroke-linecap="round"/></svg>`
        },
        chick: {
          name: 'Pollito',
          svg: `<svg viewBox="0 0 100 100" class="w-full h-full"><rect width="100" height="100" fill="#FEF9C3"/><path d="M44 24 Q50 14 54 24 Q60 16 58 26" stroke="#EAB308" stroke-width="4" fill="none" stroke-linecap="round"/><circle cx="50" cy="56" r="31" fill="#FACC15"/><circle cx="38" cy="52" r="4.5" fill="#1E293B"/><circle cx="62" cy="52" r="4.5" fill="#1E293B"/><circle cx="39.5" cy="50.5" r="1.5" fill="#FFFFFF"/><circle cx="63.5" cy="50.5" r="1.5" fill="#FFFFFF"/><ellipse cx="30" cy="60" rx="5" ry="3" fill="#FB923C" opacity="0.6"/><ellipse cx="70" cy="60" rx="5" ry="3" fill="#FB923C" opacity="0.6"/><polygon points="44,59 56,59 50,67" fill="#F97316"/></svg>`
        },
        penguin: {
          name: 'Pingüino',
          svg: `<svg viewBox="0 0 100 100" class="w-full h-full"><rect width="100" height="100" fill="#DBEAFE"/><circle cx="50" cy="55" r="32" fill="#1E293B"/><path d="M27 60 Q27 38 41 38 Q50 44 59 38 Q73 38 73 60 Q73 84 50 84 Q27 84 27 60 Z" fill="#FFFFFF"/><circle cx="39" cy="51" r="4" fill="#1E293B"/><circle cx="61" cy="51" r="4" fill="#1E293B"/><circle cx="40.2" cy="49.8" r="1.4" fill="#FFFFFF"/><circle cx="62.2" cy="49.8" r="1.4" fill="#FFFFFF"/><ellipse cx="31" cy="58" rx="4.5" ry="2.8" fill="#FDA4AF"/><ellipse cx="69" cy="58" rx="4.5" ry="2.8" fill="#FDA4AF"/><polygon points="45,57 55,57 50,64" fill="#F59E0B"/></svg>`
        },
        koala: {
          name: 'Koala',
          svg: `<svg viewBox="0 0 100 100" class="w-full h-full"><rect width="100" height="100" fill="#F1F5F9"/><circle cx="22" cy="42" r="14" fill="#94A3B8"/><circle cx="78" cy="42" r="14" fill="#94A3B8"/><circle cx="22" cy="42" r="8" fill="#E2E8F0"/><circle cx="78" cy="42" r="8" fill="#E2E8F0"/><circle cx="50" cy="56" r="30" fill="#94A3B8"/><circle cx="38" cy="52" r="4.2" fill="#1E293B"/><circle cx="62" cy="52" r="4.2" fill="#1E293B"/><circle cx="39.5" cy="50.5" r="1.5" fill="#FFFFFF"/><circle cx="63.5" cy="50.5" r="1.5" fill="#FFFFFF"/><ellipse cx="50" cy="60" rx="6" ry="8" fill="#334155"/><path d="M46 72 Q50 75 54 72" stroke="#1E293B" stroke-width="2.2" fill="none" stroke-linecap="round"/></svg>`
        },
        unicorn: {
          name: 'Unicornio',
          svg: `<svg viewBox="0 0 100 100" class="w-full h-full"><rect width="100" height="100" fill="#FAE8FF"/><polygon points="45,30 55,30 50,8" fill="#FBBF24"/><path d="M26 42 L22 20 L40 32 Z" fill="#F472B6"/><path d="M74 42 L78 20 L60 32 Z" fill="#F472B6"/><circle cx="50" cy="58" r="30" fill="#FFFFFF"/><circle cx="38" cy="54" r="4.5" fill="#1E293B"/><circle cx="62" cy="54" r="4.5" fill="#1E293B"/><circle cx="39.5" cy="52.5" r="1.5" fill="#FFFFFF"/><circle cx="63.5" cy="52.5" r="1.5" fill="#FFFFFF"/><ellipse cx="30" cy="62" rx="5" ry="3" fill="#F9A8D4"/><ellipse cx="70" cy="62" rx="5" ry="3" fill="#F9A8D4"/><path d="M46 65 Q50 69 54 65" stroke="#1E293B" stroke-width="2.5" fill="none" stroke-linecap="round"/></svg>`
        },
        hamster: {
          name: 'Hámster',
          svg: `<svg viewBox="0 0 100 100" class="w-full h-full"><rect width="100" height="100" fill="#FEF3C7"/><circle cx="27" cy="34" r="10" fill="#FDBA74"/><circle cx="73" cy="34" r="10" fill="#FDBA74"/><ellipse cx="50" cy="58" rx="34" ry="29" fill="#FED7AA"/><path d="M24 62 Q36 52 50 62 Q64 52 76 62 Q74 86 50 86 Q26 86 24 62 Z" fill="#FFFFFF"/><circle cx="38" cy="50" r="4.5" fill="#1E293B"/><circle cx="62" cy="50" r="4.5" fill="#1E293B"/><circle cx="39.5" cy="48.5" r="1.5" fill="#FFFFFF"/><circle cx="63.5" cy="48.5" r="1.5" fill="#FFFFFF"/><ellipse cx="30" cy="60" rx="6" ry="4" fill="#FDA4AF" opacity="0.7"/><ellipse cx="70" cy="60" rx="6" ry="4" fill="#FDA4AF" opacity="0.7"/><circle cx="50" cy="58" r="2.5" fill="#FB7185"/><path d="M46 63 Q50 67 54 63" stroke="#1E293B" stroke-width="2.2" fill="none" stroke-linecap="round"/></svg>`
        }
      };
  
      const DEFAULT_STATE = {
        players: {
          p1: { id: 'p1', name: 'Jugador 1', points: 0, avatarType: 'preset', avatarValue: 'cat' },
          p2: { id: 'p2', name: 'Jugador 2', points: 0, avatarType: 'preset', avatarValue: 'bunny' }
        },
        tasks: [
          { id: 't1', title: 'Poner a lavar la ropa', points: 1.5, completedBy: null },
          { id: 't2', title: 'Extender la ropa', points: 3, completedBy: null },
          { id: 't3', title: 'Barrer la casa', points: 0.5, completedBy: null },
          { id: 't4', title: 'Lavar los platos de la cena', points: 2, completedBy: null },
          { id: 't5', title: 'Sacar la basura', points: 1, completedBy: null }
        ],
        rewards: [
          { id: 'r1', title: '3 horas seguidas jugando en el celular sin que nadie moleste', cost: 5 },
          { id: 'r2', title: 'La otra persona cocina por 2 noches seguidas', cost: 10 },
          { id: 'r3', title: 'Elegir la película o serie del fin de semana', cost: 3 },
          { id: 'r4', title: 'Desayuno preparado en la cama', cost: 7.5 }
        ],
        history: [],
        updatedAt: Date.now()
      };
  
      let state = JSON.parse(JSON.stringify(DEFAULT_STATE));
      let activePlayerId = localStorage.getItem('hp_active_player') || 'p1';
      let blobId = null;
      let lastKnownTimestamp = 0;
      let isSyncing = false;
  
      // Estado temporal del modal de edición de perfiles
      let draftAvatars = {
        p1: { avatarType: 'preset', avatarValue: 'cat' },
        p2: { avatarType: 'preset', avatarValue: 'bunny' }
      };
      let uploadingForPlayer = 'p1';
  
      // JSONBlob API con CORS abierto (funciona tanto en local como en web)
      const JSONBLOB_API = 'https://jsonblob.com/api/jsonBlob';
  
      function getAvatarHtml(playerObj, sizeClass = 'w-12 h-12') {
        const type = playerObj.avatarType || 'preset';
        const val = playerObj.avatarValue || (playerObj.id === 'p1' ? 'cat' : 'bunny');
  
        if (type === 'custom' && val) {
          return `<img src="${val}" alt="${escapeHtml(playerObj.name || '')}" class="${sizeClass} object-cover rounded-2xl avatar-ring" />`;
        }
        const preset = CUTE_CHARACTERS[val] || CUTE_CHARACTERS.cat;
        return `<div class="${sizeClass} rounded-2xl overflow-hidden avatar-ring shrink-0">${preset.svg}</div>`;
      }
  
      function formatPoints(num) {
        const val = Math.round((Number(num) + Number.EPSILON) * 100) / 100;
        return Number.isInteger(val) ? val.toString() : val.toFixed(1).replace(/\.0$/, '');
      }
  
      function showToast(msg) {
        const toast = document.getElementById('toast');
        toast.textContent = msg;
        toast.classList.remove('opacity-0');
        setTimeout(() => toast.classList.add('opacity-0'), 2600);
      }
  
      function updateSyncBadge(status, errorDetail = '') {
        const badge = document.getElementById('syncStatusBadge');
        const dot = document.getElementById('syncDot');
        const text = document.getElementById('syncStatusText');
        const errBox = document.getElementById('syncErrorAlert');
  
        if (status === 'online') {
          badge.className = 'inline-flex items-center gap-1.5 text-xs font-medium px-2.5 py-1 rounded-full bg-emerald-50 text-emerald-700 border border-emerald-200';
          dot.className = 'w-2 h-2 rounded-full bg-emerald-500 animate-pulse';
          text.textContent = 'Sincronizado';
          errBox.classList.add('hidden');
        } else if (status === 'syncing') {
          badge.className = 'inline-flex items-center gap-1.5 text-xs font-medium px-2.5 py-1 rounded-full bg-amber-50 text-amber-700 border border-amber-200';
          dot.className = 'w-2 h-2 rounded-full bg-amber-500';
          text.textContent = 'Guardando...';
        } else {
          badge.className = 'inline-flex items-center gap-1.5 text-xs font-medium px-2.5 py-1 rounded-full bg-rose-50 text-rose-700 border border-rose-200';
          dot.className = 'w-2 h-2 rounded-full bg-rose-500';
          text.textContent = 'Sin conexión nube';
          if (errorDetail) {
            document.getElementById('syncErrorMsg').textContent = errorDetail;
            errBox.classList.remove('hidden');
          }
        }
      }
  
      async function createNewCloudRoom(resetData = false) {
        if (resetData) {
          state = JSON.parse(JSON.stringify(DEFAULT_STATE));
        }
        state.updatedAt = Date.now();
        updateSyncBadge('syncing');
  
        try {
          const res = await fetch(JSONBLOB_API, {
            method: 'POST',
            headers: {
              'Content-Type': 'application/json',
              'Accept': 'application/json'
            },
            body: JSON.stringify(state)
          });
  
          if (!res.ok) throw new Error('Error HTTP ' + res.status);
  
          const locationHeader = res.headers.get('Location') || res.headers.get('X-jsonblob');
          if (locationHeader) {
            const parts = locationHeader.split('/');
            blobId = parts[parts.length - 1];
          } else {
            throw new Error('No se recibió ID de sala');
          }
  
          localStorage.setItem('hp_blob_id', blobId);
          lastKnownTimestamp = state.updatedAt;
          localStorage.setItem(`hp_state_${blobId}`, JSON.stringify(state));
          updateRoomUI();
          updateSyncBadge('online');
          renderAll();
          if (resetData) showToast('Nueva sala creada y lista para compartir');
        } catch (err) {
          updateSyncBadge('offline', 'Verifica tu conexión a internet para activar la sincronización entre celulares.');
        }
      }
  
      async function persistState(pushToCloud = true) {
        state.updatedAt = Date.now();
        lastKnownTimestamp = state.updatedAt;
        if (blobId) {
          localStorage.setItem(`hp_state_${blobId}`, JSON.stringify(state));
        }
        renderAll();
  
        if (!pushToCloud) return;
        if (!blobId) {
          await createNewCloudRoom(false);
          return;
        }
  
        try {
          updateSyncBadge('syncing');
          const res = await fetch(`${JSONBLOB_API}/${encodeURIComponent(blobId)}`, {
            method: 'PUT',
            headers: {
              'Content-Type': 'application/json',
              'Accept': 'application/json'
            },
            body: JSON.stringify(state)
          });
          if (res.ok) {
            updateSyncBadge('online');
          } else {
            updateSyncBadge('offline', 'No se pudo actualizar la nube (Error ' + res.status + ').');
          }
        } catch (e) {
          updateSyncBadge('offline', 'Sin conexión a internet. Los cambios se guardaron localmente.');
        }
      }
  
      async function pullFromCloud(force = false) {
        if (!blobId || isSyncing) return;
        isSyncing = true;
        try {
          const res = await fetch(`${JSONBLOB_API}/${encodeURIComponent(blobId)}?nocache=${Date.now()}`, {
            headers: { 'Accept': 'application/json' }
          });
          if (res.ok) {
            const remoteData = await res.json();
            if (remoteData && remoteData.players && (force || (remoteData.updatedAt && remoteData.updatedAt > lastKnownTimestamp))) {
              state = remoteData;
              // Compatibilidad con estados antiguos sin avatar
              if (!state.players.p1.avatarType) {
                state.players.p1.avatarType = 'preset';
                state.players.p1.avatarValue = 'cat';
              }
              if (!state.players.p2.avatarType) {
                state.players.p2.avatarType = 'preset';
                state.players.p2.avatarValue = 'bunny';
              }
              lastKnownTimestamp = remoteData.updatedAt || Date.now();
              localStorage.setItem(`hp_state_${blobId}`, JSON.stringify(state));
              renderAll();
              if (force) showToast('Datos sincronizados correctamente');
            }
            updateSyncBadge('online');
          } else {
            updateSyncBadge('offline', 'El código de sala no existe o expiró.');
          }
        } catch (e) {
          updateSyncBadge('offline');
        } finally {
          isSyncing = false;
        }
      }
  
      function forceSyncNow() {
        showToast('Buscando actualizaciones...');
        pullFromCloud(true);
      }
  
      function updateRoomUI() {
        document.getElementById('modalCurrentRoom').textContent = blobId || 'Sin sala';
        const shareBtn = document.getElementById('shareLinkBtn');
        if (blobId && window.location.protocol.startsWith('http')) {
          shareBtn.classList.remove('hidden');
        } else {
          shareBtn.classList.add('hidden');
        }
      }
  
      async function loadInitialState() {
        const urlParams = new URLSearchParams(window.location.search);
        const urlRoom = urlParams.get('sala');
  
        if (urlRoom) {
          blobId = urlRoom.trim();
          localStorage.setItem('hp_blob_id', blobId);
        } else {
          blobId = localStorage.getItem('hp_blob_id');
        }
  
        if (blobId) {
          updateRoomUI();
          const cached = localStorage.getItem(`hp_state_${blobId}`);
          if (cached) {
            try {
              state = JSON.parse(cached);
              lastKnownTimestamp = state.updatedAt || 0;
            } catch (e) {}
          }
          renderAll();
          await pullFromCloud(true);
        } else {
          renderAll();
          await createNewCloudRoom(false);
        }
  
        setInterval(() => pullFromCloud(false), 3000);
      }
  
      function selectActivePlayer(playerId) {
        activePlayerId = playerId;
        localStorage.setItem('hp_active_player', playerId);
        renderAll();
      }
  
      function switchTab(tab) {
        ['tasks', 'rewards', 'history'].forEach(t => {
          document.getElementById(`view-${t}`).classList.toggle('hidden', t !== tab);
          const btn = document.getElementById(`tab-${t}`);
          if (t === tab) {
            btn.classList.add('tab-active');
            btn.classList.remove('text-slate-600');
          } else {
            btn.classList.remove('tab-active');
            btn.classList.add('text-slate-600');
          }
        });
      }
  
      function toggleTask(taskId) {
        const task = state.tasks.find(t => t.id === taskId);
        if (!task) return;
  
        if (!task.completedBy) {
          const player = state.players[activePlayerId];
          task.completedBy = activePlayerId;
          player.points = Math.round((player.points + task.points) * 100) / 100;
  
          state.history.unshift({
            id: 'h_' + Date.now(),
            type: 'earn',
            playerId: activePlayerId,
            playerName: player.name,
            title: task.title,
            amount: task.points,
            balanceAfter: player.points,
            timestamp: new Date().toISOString()
          });
          showToast(`+${formatPoints(task.points)} pts para ${player.name}`);
        } else {
          const prevPlayer = state.players[task.completedBy];
          if (prevPlayer) {
            prevPlayer.points = Math.max(0, Math.round((prevPlayer.points - task.points) * 100) / 100);
            state.history.unshift({
              id: 'h_' + Date.now(),
              type: 'undo',
              playerId: prevPlayer.id,
              playerName: prevPlayer.name,
              title: `Desmarcada: ${task.title}`,
              amount: -task.points,
              balanceAfter: prevPlayer.points,
              timestamp: new Date().toISOString()
            });
            showToast(`Se desmarcó "${task.title}" (-${formatPoints(task.points)} pts)`);
          }
          task.completedBy = null;
        }
        persistState(true);
      }
  
      function redeemReward(rewardId) {
        const reward = state.rewards.find(r => r.id === rewardId);
        const player = state.players[activePlayerId];
        if (!reward || !player) return;
  
        if (player.points < reward.cost) {
          const missing = formatPoints(reward.cost - player.points);
          showToast(`Te faltan ${missing} pts para canjear este beneficio`);
          return;
        }
  
        player.points = Math.round((player.points - reward.cost) * 100) / 100;
        state.history.unshift({
          id: 'h_' + Date.now(),
          type: 'redeem',
          playerId: player.id,
          playerName: player.name,
          title: reward.title,
          amount: -reward.cost,
          balanceAfter: player.points,
          timestamp: new Date().toISOString()
        });
  
        showToast(`¡${player.name} canjeó "${reward.title}"!`);
        persistState(true);
      }
  
      function resetWeeklyTasks() {
        if (!confirm('¿Iniciar una nueva semana? Se desmarcarán todas las tareas, pero ambos conservarán sus puntos acumulados.')) return;
        state.tasks.forEach(t => t.completedBy = null);
        showToast('Checklist semanal reiniciado');
        persistState(true);
      }
  
      function openTaskModal(taskId = null) {
        document.getElementById('editTaskId').value = taskId || '';
        if (taskId) {
          const t = state.tasks.find(x => x.id === taskId);
          document.getElementById('taskModalTitle').textContent = 'Editar tarea';
          document.getElementById('taskTitleInput').value = t.title;
          document.getElementById('taskPointsInput').value = t.points;
        } else {
          document.getElementById('taskModalTitle').textContent = 'Nueva tarea semanal';
          document.getElementById('taskTitleInput').value = '';
          document.getElementById('taskPointsInput').value = '';
        }
        openModal('taskModal');
      }
  
      function saveTask() {
        const id = document.getElementById('editTaskId').value;
        const title = document.getElementById('taskTitleInput').value.trim();
        const points = parseFloat(document.getElementById('taskPointsInput').value);
  
        if (!title || isNaN(points) || points <= 0) {
          alert('Ingresa un nombre válido y una cantidad de puntos mayor a 0.');
          return;
        }
  
        if (id) {
          const t = state.tasks.find(x => x.id === id);
          if (t) { t.title = title; t.points = points; }
        } else {
          state.tasks.push({
            id: 't_' + Date.now(),
            title,
            points,
            completedBy: null
          });
        }
        closeModal('taskModal');
        persistState(true);
        showToast('Tarea guardada');
      }
  
      function deleteTask(id) {
        if (!confirm('¿Eliminar esta tarea de la lista?')) return;
        state.tasks = state.tasks.filter(t => t.id !== id);
        persistState(true);
      }
  
      function openRewardModal(rewardId = null) {
        document.getElementById('editRewardId').value = rewardId || '';
        if (rewardId) {
          const r = state.rewards.find(x => x.id === rewardId);
          document.getElementById('rewardModalTitle').textContent = 'Editar beneficio';
          document.getElementById('rewardTitleInput').value = r.title;
          document.getElementById('rewardCostInput').value = r.cost;
        } else {
          document.getElementById('rewardModalTitle').textContent = 'Nuevo beneficio';
          document.getElementById('rewardTitleInput').value = '';
          document.getElementById('rewardCostInput').value = '';
        }
        openModal('rewardModal');
      }
  
      function saveReward() {
        const id = document.getElementById('editRewardId').value;
        const title = document.getElementById('rewardTitleInput').value.trim();
        const cost = parseFloat(document.getElementById('rewardCostInput').value);
  
        if (!title || isNaN(cost) || cost <= 0) {
          alert('Ingresa una descripción válida y un costo mayor a 0.');
          return;
        }
  
        if (id) {
          const r = state.rewards.find(x => x.id === id);
          if (r) { r.title = title; r.cost = cost; }
        } else {
          state.rewards.push({
            id: 'r_' + Date.now(),
            title,
            cost
          });
        }
        closeModal('rewardModal');
        persistState(true);
        showToast('Beneficio guardado');
      }
  
      function deleteReward(id) {
        if (!confirm('¿Eliminar este beneficio?')) return;
        state.rewards = state.rewards.filter(r => r.id !== id);
        persistState(true);
      }
  
      // Gestión de avatares y perfiles
      function openPlayerModal() {
        document.getElementById('p1NameInput').value = state.players.p1.name;
        document.getElementById('p2NameInput').value = state.players.p2.name;
  
        draftAvatars = {
          p1: {
            avatarType: state.players.p1.avatarType || 'preset',
            avatarValue: state.players.p1.avatarValue || 'cat'
          },
          p2: {
            avatarType: state.players.p2.avatarType || 'preset',
            avatarValue: state.players.p2.avatarValue || 'bunny'
          }
        };
  
        renderAvatarSelectors();
        openModal('playerModal');
      }
  
      function renderAvatarSelectors() {
        ['p1', 'p2'].forEach(pid => {
          const previewEl = document.getElementById(`${pid}PreviewAvatar`);
          previewEl.innerHTML = getAvatarHtml(draftAvatars[pid], 'w-12 h-12');
  
          const gridEl = document.getElementById(`${pid}AvatarGrid`);
          const current = draftAvatars[pid];
  
          const presetsHtml = Object.entries(CUTE_CHARACTERS).map(([key, char]) => {
            const isSelected = current.avatarType === 'preset' && current.avatarValue === key;
            return `
              <button type="button" onclick="selectPresetAvatar('${pid}', '${key}')" title="${char.name}" class="aspect-square rounded-xl overflow-hidden border-2 transition ${isSelected ? 'border-indigo-600 scale-105 shadow-sm' : 'border-transparent opacity-80 hover:opacity-100'}">
                ${char.svg}
              </button>
            `;
          }).join('');
  
          const uploadBtnHtml = `
            <button type="button" onclick="triggerCustomUpload('${pid}')" title="Subir imagen desde galería" class="aspect-square rounded-xl border-2 border-dashed border-slate-300 bg-white hover:bg-slate-50 flex flex-col items-center justify-center text-[10px] font-bold text-slate-500">
              <span class="text-sm leading-none">+</span>
              <span>Foto</span>
            </button>
          `;
  
          gridEl.innerHTML = presetsHtml + uploadBtnHtml;
        });
      }
  
      function selectPresetAvatar(playerId, presetKey) {
        draftAvatars[playerId] = { avatarType: 'preset', avatarValue: presetKey };
        renderAvatarSelectors();
      }
  
      function triggerCustomUpload(playerId) {
        uploadingForPlayer = playerId;
        const input = document.getElementById('avatarFileInput');
        input.value = '';
        input.click();
      }
  
      function handleCustomAvatarUpload(event) {
        const file = event.target.files[0];
        if (!file) return;
  
        const reader = new FileReader();
        reader.onload = function(e) {
          const img = new Image();
          img.onload = function() {
            // Comprimir a 140x140 px para que sincronice rápido entre ambos celulares
            const canvas = document.createElement('canvas');
            const size = 140;
            canvas.width = size;
            canvas.height = size;
            const ctx = canvas.getContext('2d');
  
            const minSide = Math.min(img.width, img.height);
            const sx = (img.width - minSide) / 2;
            const sy = (img.height - minSide) / 2;
  
            ctx.drawImage(img, sx, sy, minSide, minSide, 0, 0, size, size);
            const compressedDataUrl = canvas.toDataURL('image/jpeg', 0.8);
  
            draftAvatars[uploadingForPlayer] = {
              avatarType: 'custom',
              avatarValue: compressedDataUrl
            };
            renderAvatarSelectors();
          };
          img.src = e.target.result;
        };
        reader.readAsDataURL(file);
      }
  
      function savePlayers() {
        const n1 = document.getElementById('p1NameInput').value.trim();
        const n2 = document.getElementById('p2NameInput').value.trim();
        if (n1) state.players.p1.name = n1;
        if (n2) state.players.p2.name = n2;
  
        state.players.p1.avatarType = draftAvatars.p1.avatarType;
        state.players.p1.avatarValue = draftAvatars.p1.avatarValue;
  
        state.players.p2.avatarType = draftAvatars.p2.avatarType;
        state.players.p2.avatarValue = draftAvatars.p2.avatarValue;
  
        closeModal('playerModal');
        persistState(true);
        showToast('Perfiles y personajes guardados');
      }
  
      function openSyncModal() {
        updateRoomUI();
        document.getElementById('joinRoomInput').value = '';
        openModal('syncModal');
      }
  
      function copyRoomCode() {
        if (!blobId) return;
        navigator.clipboard.writeText(blobId);
        showToast('Código copiado: ' + blobId);
      }
  
      function copyDirectLink() {
        if (!blobId) return;
        const baseUrl = window.location.href.split('?')[0];
        const fullLink = `${baseUrl}?sala=${encodeURIComponent(blobId)}`;
        navigator.clipboard.writeText(fullLink);
        showToast('Enlace directo copiado');
      }
  
      async function joinRoom() {
        let raw = document.getElementById('joinRoomInput').value.trim();
        if (!raw) return;
        if (raw.includes('sala=')) {
          raw = raw.split('sala=')[1].split('&')[0];
        }
        blobId = raw;
        localStorage.setItem('hp_blob_id', blobId);
        lastKnownTimestamp = 0;
        updateRoomUI();
        closeModal('syncModal');
        showToast('Conectando a la sala...');
        await pullFromCloud(true);
      }
  
      function openModal(id) {
        const m = document.getElementById(id);
        m.classList.remove('hidden');
        m.classList.add('flex');
      }
  
      function closeModal(id) {
        const m = document.getElementById(id);
        m.classList.add('hidden');
        m.classList.remove('flex');
      }
  
      function renderAll() {
        renderPlayers();
        renderTasks();
        renderRewards();
        renderHistory();
      }
  
      function renderPlayers() {
        const container = document.getElementById('playersContainer');
        const p1 = state.players.p1;
        const p2 = state.players.p2;
  
        const activePlayer = state.players[activePlayerId] || p1;
        const banner = document.getElementById('activePlayerBanner');
        banner.innerHTML = `${getAvatarHtml(activePlayer, 'w-5 h-5')} <span>${escapeHtml(activePlayer.name)}</span>`;
        banner.className = activePlayer.id === 'p1'
          ? 'font-bold text-sm px-3 py-1 rounded-full bg-indigo-50 text-indigo-700 inline-flex items-center gap-2'
          : 'font-bold text-sm px-3 py-1 rounded-full bg-rose-50 text-rose-700 inline-flex items-center gap-2';
  
        const filterSelect = document.getElementById('historyPlayerFilter');
        filterSelect.options[1].text = p1.name;
        filterSelect.options[2].text = p2.name;
  
        container.innerHTML = [p1, p2].map(p => {
          const isActive = p.id === activePlayerId;
          const ringClass = isActive
            ? (p.id === 'p1' ? 'ring-2 ring-indigo-600 bg-white' : 'ring-2 ring-rose-500 bg-white')
            : 'border border-slate-200 bg-white/80 opacity-85 hover:opacity-100';
  
          return `
            <div onclick="selectActivePlayer('${p.id}')" class="cursor-pointer rounded-2xl p-4 transition shadow-sm ${ringClass}">
              <div class="flex items-center justify-between">
                <div class="flex items-center gap-3">
                  ${getAvatarHtml(p, 'w-14 h-14')}
                  <div>
                    <h3 class="font-extrabold text-slate-900 text-base">${escapeHtml(p.name)}</h3>
                    <span class="text-[11px] font-semibold ${isActive ? 'text-emerald-600' : 'text-slate-400'}">
                      ${isActive ? '● Seleccionado ahora' : 'Tocar para seleccionar'}
                    </span>
                  </div>
                </div>
                <div class="text-right">
                  <span class="block text-2xl font-extrabold text-slate-900">${formatPoints(p.points)}</span>
                  <span class="text-[11px] font-bold uppercase tracking-wider text-slate-400">puntos</span>
                </div>
              </div>
            </div>
          `;
        }).join('');
      }
  
      function renderTasks() {
        const list = document.getElementById('tasksList');
        if (!state.tasks.length) {
          list.innerHTML = `<div class="bg-white border border-dashed border-slate-300 rounded-2xl p-8 text-center text-sm text-slate-500">No hay tareas registradas. Agrega una nueva tarea para comenzar.</div>`;
          return;
        }
  
        list.innerHTML = state.tasks.map(t => {
          const doneBy = t.completedBy ? state.players[t.completedBy] : null;
          return `
            <div class="bg-white border ${doneBy ? 'border-emerald-200 bg-emerald-50/30' : 'border-slate-200'} rounded-2xl p-3.5 flex items-center justify-between gap-3 shadow-sm transition">
              <div onclick="toggleTask('${t.id}')" class="flex items-center gap-3 flex-1 cursor-pointer select-none">
                <div class="w-6 h-6 rounded-lg border-2 flex items-center justify-center transition shrink-0 ${doneBy ? 'bg-emerald-500 border-emerald-500 text-white' : 'border-slate-300 bg-white'}">
                  ${doneBy ? '✓' : ''}
                </div>
                <div>
                  <p class="font-semibold text-sm ${doneBy ? 'line-through text-slate-400' : 'text-slate-800'}">${escapeHtml(t.title)}</p>
                  ${doneBy ? `<span class="inline-flex items-center gap-1.5 text-[11px] font-semibold text-emerald-700 mt-0.5">${getAvatarHtml(doneBy, 'w-4 h-4')} Hecho por ${escapeHtml(doneBy.name)}</span>` : `<span class="text-[11px] text-slate-400">Pendiente</span>`}
                </div>
              </div>
  
              <div class="flex items-center gap-2">
                <span class="font-extrabold text-xs px-2.5 py-1 rounded-full bg-indigo-50 text-indigo-700 border border-indigo-100">
                  +${formatPoints(t.points)} pts
                </span>
                <button onclick="openTaskModal('${t.id}')" title="Editar" class="p-1.5 text-slate-400 hover:text-slate-700 rounded-lg hover:bg-slate-100 text-xs">✎</button>
                <button onclick="deleteTask('${t.id}')" title="Eliminar" class="p-1.5 text-slate-400 hover:text-rose-600 rounded-lg hover:bg-rose-50 text-xs">✕</button>
              </div>
            </div>
          `;
        }).join('');
      }
  
      function renderRewards() {
        const list = document.getElementById('rewardsList');
        const activePlayer = state.players[activePlayerId];
  
        if (!state.rewards.length) {
          list.innerHTML = `<div class="col-span-full bg-white border border-dashed border-slate-300 rounded-2xl p-8 text-center text-sm text-slate-500">No hay beneficios configurados aún.</div>`;
          return;
        }
  
        list.innerHTML = state.rewards.map(r => {
          const canAfford = activePlayer && activePlayer.points >= r.cost;
          return `
            <div class="bg-white border border-slate-200 rounded-2xl p-4 flex flex-col justify-between gap-3 shadow-sm">
              <div class="flex items-start justify-between gap-2">
                <h3 class="font-bold text-slate-800 text-sm leading-snug">${escapeHtml(r.title)}</h3>
                <div class="flex items-center gap-1 shrink-0">
                  <button onclick="openRewardModal('${r.id}')" title="Editar" class="p-1 text-slate-400 hover:text-slate-700 rounded hover:bg-slate-100 text-xs">✎</button>
                  <button onclick="deleteReward('${r.id}')" title="Eliminar" class="p-1 text-slate-400 hover:text-rose-600 rounded hover:bg-rose-50 text-xs">✕</button>
                </div>
              </div>
  
              <div class="flex items-center justify-between pt-2 border-t border-slate-100">
                <span class="font-extrabold text-sm text-amber-600">${formatPoints(r.cost)} puntos</span>
                <button onclick="redeemReward('${r.id}')" class="text-xs font-bold px-3.5 py-2 rounded-xl transition ${canAfford ? 'bg-emerald-600 hover:bg-emerald-700 text-white shadow-sm' : 'bg-slate-100 text-slate-400 cursor-not-allowed'}">
                  Canjear
                </button>
              </div>
            </div>
          `;
        }).join('');
      }
  
      function renderHistory() {
        const list = document.getElementById('historyList');
        const pFilter = document.getElementById('historyPlayerFilter').value;
        const tFilter = document.getElementById('historyTypeFilter').value;
  
        const filtered = state.history.filter(item => {
          if (pFilter !== 'all' && item.playerId !== pFilter) return false;
          if (tFilter === 'earn' && item.type !== 'earn') return false;
          if (tFilter === 'redeem' && item.type !== 'redeem') return false;
          return true;
        });
  
        if (!filtered.length) {
          list.innerHTML = `<div class="bg-white border border-dashed border-slate-300 rounded-2xl p-8 text-center text-sm text-slate-500">Aún no hay movimientos registrados con este filtro.</div>`;
          return;
        }
  
        list.innerHTML = filtered.map(h => {
          const isPositive = h.amount > 0;
          const dateObj = new Date(h.timestamp);
          const dateStr = dateObj.toLocaleDateString('es-CO', { day: '2-digit', month: 'short' }) + ' · ' + dateObj.toLocaleTimeString('es-CO', { hour: '2-digit', minute: '2-digit' });
          const playerObj = state.players[h.playerId] || { id: h.playerId, name: h.playerName };
  
          return `
            <div class="bg-white border border-slate-200 rounded-xl p-3 flex items-center justify-between gap-3">
              <div class="flex items-center gap-2.5">
                ${getAvatarHtml(playerObj, 'w-9 h-9')}
                <div>
                  <div class="flex items-center gap-2">
                    <span class="text-xs font-bold text-slate-700">${escapeHtml(h.playerName)}</span>
                    <span class="text-[11px] text-slate-400">${dateStr}</span>
                  </div>
                  <p class="text-sm font-semibold text-slate-800 mt-0.5">${escapeHtml(h.title)}</p>
                </div>
              </div>
              <div class="text-right shrink-0">
                <span class="block font-extrabold text-sm ${isPositive ? 'text-emerald-600' : 'text-rose-600'}">
                  ${isPositive ? '+' : ''}${formatPoints(h.amount)} pts
                </span>
                <span class="text-[11px] text-slate-400">Saldo: ${formatPoints(h.balanceAfter)}</span>
              </div>
            </div>
          `;
        }).join('');
      }
  
      function escapeHtml(str) {
        return String(str)
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;');
      }
  
      loadInitialState();
    </script>
  </body>
  </html>
  

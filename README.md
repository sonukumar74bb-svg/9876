<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Global World Clock</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;500;600;700&display=swap');
        
        body {
            font-family: 'Outfit', sans-serif;
            background-color: #0f172a; /* Slate 900 */
            color: #f8fafc;
            overflow-x: hidden;
        }

        .glass-panel {
            background: rgba(30, 41, 59, 0.7); /* Slate 800 with opacity */
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.08);
        }

        .custom-scrollbar::-webkit-scrollbar {
            width: 6px;
        }
        .custom-scrollbar::-webkit-scrollbar-track {
            background: rgba(0, 0, 0, 0.2);
            border-radius: 8px;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb {
            background: #475569;
            border-radius: 8px;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb:hover {
            background: #64748b;
        }

        /* Clock Animation */
        .pulse-colon {
            animation: blink 1s step-start infinite;
        }
        @keyframes blink {
            50% { opacity: 0; }
        }
    </style>
</head>
<body class="min-h-screen flex flex-col relative">
    
    <!-- Background Accents -->
    <div class="fixed top-[-10%] left-[-10%] w-96 h-96 bg-blue-600 rounded-full mix-blend-multiply filter blur-[128px] opacity-40 z-0 pointer-events-none"></div>
    <div class="fixed bottom-[-10%] right-[-10%] w-96 h-96 bg-purple-600 rounded-full mix-blend-multiply filter blur-[128px] opacity-40 z-0 pointer-events-none"></div>

    <main class="container mx-auto px-4 py-8 md:py-12 flex-grow z-10">
        
        <!-- Header & Local Time -->
        <header class="mb-12 text-center md:text-left flex flex-col md:flex-row items-center justify-between gap-6">
            <div>
                <h1 class="text-4xl md:text-5xl font-bold bg-clip-text text-transparent bg-gradient-to-r from-blue-400 to-purple-400 mb-2">
                    Global Time
                </h1>
                <p class="text-slate-400 text-lg">Keep track of time zones around the world.</p>
            </div>

            <!-- Local Time Widget -->
            <div class="glass-panel rounded-2xl p-5 px-8 text-center md:text-right flex items-center gap-6 shadow-xl">
                <div class="text-left">
                    <p class="text-sm text-blue-400 font-semibold tracking-wider uppercase mb-1">Your Local Time</p>
                    <p id="local-date" class="text-slate-300 text-sm font-medium"></p>
                </div>
                <div class="border-l border-slate-600 pl-6">
                    <div id="local-time" class="text-3xl font-bold tracking-tight text-white">
                        --:--:--
                    </div>
                </div>
            </div>
        </header>

        <!-- Search & Add Timezone -->
        <div class="relative max-w-2xl mx-auto mb-12">
            <div class="relative group">
                <div class="absolute inset-y-0 left-0 pl-4 flex items-center pointer-events-none">
                    <i class="fas fa-search text-slate-400 group-focus-within:text-blue-400 transition-colors"></i>
                </div>
                <input 
                    type="text" 
                    id="tz-search" 
                    autocomplete="off"
                    class="w-full bg-slate-800/50 border border-slate-700 text-white rounded-xl pl-12 pr-4 py-4 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all placeholder-slate-500 text-lg"
                    placeholder="Search for a city or country (e.g., Tokyo, Paris)..."
                >
            </div>
            
            <!-- Search Results Dropdown -->
            <div id="tz-dropdown" class="absolute w-full mt-2 bg-slate-800 border border-slate-700 rounded-xl shadow-2xl overflow-hidden z-50 hidden">
                <ul id="tz-list" class="max-h-64 overflow-y-auto custom-scrollbar py-2">
                    <!-- Dropdown items injected via JS -->
                </ul>
            </div>
        </div>

        <!-- Clocks Grid -->
        <div id="clocks-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
            <!-- Clock cards injected via JS -->
        </div>

    </main>

    <footer class="text-center py-6 text-slate-500 z-10 text-sm">
        Time data provided by your device's internationalization API.
    </footer>

    <script>
        // Use browser's Intl API to get all supported time zones
        const allTimeZones = Intl.supportedValuesOf('timeZone');
        const localTimeZone = Intl.DateTimeFormat().resolvedOptions().timeZone;
        
        // Default starting dashboard zones
        let activeZones = [
            'America/New_York',
            'Europe/London',
            'Asia/Dubai',
            'Asia/Tokyo'
        ];

        // Ensure local timezone isn't duplicated in defaults if user is there
        activeZones = activeZones.filter(tz => tz !== localTimeZone);

        // --- UI Elements ---
        const searchInput = document.getElementById('tz-search');
        const dropdown = document.getElementById('tz-dropdown');
        const tzList = document.getElementById('tz-list');
        const clocksGrid = document.getElementById('clocks-grid');
        const localTimeEl = document.getElementById('local-time');
        const localDateEl = document.getElementById('local-date');

        // --- Helper: Format Timezone String for Display ---
        // Turns "America/New_York" into "New York, America"
        function formatZoneName(tz) {
            const parts = tz.split('/');
            if (parts.length === 1) return parts[0].replace(/_/g, ' ');
            const city = parts[parts.length - 1].replace(/_/g, ' ');
            const region = parts[0].replace(/_/g, ' ');
            return `${city}, ${region}`;
        }

        // --- Helper: Get GMT Offset ---
        function getGmtOffset(tz) {
            try {
                const date = new Date();
                const parts = new Intl.DateTimeFormat('en-US', { 
                    timeZone: tz, 
                    timeZoneName: 'shortOffset' 
                }).formatToParts(date);
                
                const tzName = parts.find(p => p.type === 'timeZoneName')?.value;
                // If the offset is just "GMT", return "GMT+0"
                return tzName === 'GMT' ? 'GMT+0' : tzName; 
            } catch (e) {
                return '';
            }
        }

        // --- Render the Grid of Clocks ---
        function renderClocks() {
            clocksGrid.innerHTML = '';
            
            if (activeZones.length === 0) {
                clocksGrid.innerHTML = `
                    <div class="col-span-full text-center py-12 text-slate-500 glass-panel rounded-2xl">
                        <i class="fas fa-globe text-4xl mb-4 opacity-50"></i>
                        <p>No time zones selected.</p>
                        <p class="text-sm mt-2">Use the search bar above to add cities.</p>
                    </div>`;
                return;
            }

            activeZones.forEach(tz => {
                const card = document.createElement('div');
                card.className = 'glass-panel rounded-2xl p-6 relative group hover:bg-slate-800/80 transition-colors duration-300';
                
                const displayName = formatZoneName(tz);
                const offset = getGmtOffset(tz);
                const isLocal = tz === localTimeZone;

                card.innerHTML = `
                    <button onclick="removeZone('${tz}')" class="absolute top-4 right-4 text-slate-500 hover:text-red-400 opacity-0 group-hover:opacity-100 transition-opacity bg-slate-900/50 hover:bg-slate-900 rounded-full w-8 h-8 flex items-center justify-center">
                        <i class="fas fa-times"></i>
                    </button>
                    
                    <div class="mb-4">
                        <h2 class="text-xl font-semibold text-white truncate pr-6" title="${displayName}">${displayName}</h2>
                        <span class="text-xs font-medium px-2 py-1 bg-slate-700/50 text-slate-300 rounded-md inline-block mt-2">
                            ${offset}
                        </span>
                    </div>
                    
                    <div class="mt-6 flex flex-col justify-end">
                        <div class="text-3xl font-bold tracking-tight text-white mb-1" data-tz-time="${tz}">
                            --:--
                        </div>
                        <div class="text-sm text-slate-400 font-medium" data-tz-date="${tz}">
                            ---
                        </div>
                    </div>
                `;
                clocksGrid.appendChild(card);
            });
            
            // Force an immediate time update so there's no blank flash
            updateTimes(); 
        }

        // --- Update Times for All Rendered Clocks ---
        function updateTimes() {
            const now = new Date();

            // 1. Update Local Header Time
            localTimeEl.textContent = new Intl.DateTimeFormat('en-US', {
                hour: '2-digit', minute: '2-digit', second: '2-digit', hour12: true
            }).format(now);
            
            localDateEl.textContent = new Intl.DateTimeFormat('en-US', {
                weekday: 'long', month: 'short', day: 'numeric'
            }).format(now);

            // 2. Update Grid Clocks
            activeZones.forEach(tz => {
                const timeEl = document.querySelector(`[data-tz-time="${tz}"]`);
                const dateEl = document.querySelector(`[data-tz-date="${tz}"]`);
                
                if (timeEl && dateEl) {
                    // Format Time
                    const timeString = new Intl.DateTimeFormat('en-US', {
                        timeZone: tz,
                        hour: '2-digit',
                        minute: '2-digit',
                        hour12: true
                    }).format(now);
                    timeEl.textContent = timeString;

                    // Format Date
                    const dateString = new Intl.DateTimeFormat('en-US', {
                        timeZone: tz,
                        weekday: 'short',
                        month: 'short',
                        day: 'numeric'
                    }).format(now);
                    dateEl.textContent = dateString;
                }
            });
        }

        // --- Actions ---
        window.removeZone = function(tz) {
            activeZones = activeZones.filter(z => z !== tz);
            renderClocks();
        };

        window.addZone = function(tz) {
            if (!activeZones.includes(tz)) {
                activeZones.push(tz);
                renderClocks();
            }
            searchInput.value = '';
            dropdown.classList.add('hidden');
        };

        // --- Search functionality ---
        searchInput.addEventListener('input', (e) => {
            const query = e.target.value.toLowerCase().trim();
            tzList.innerHTML = '';

            if (query.length < 1) {
                dropdown.classList.add('hidden');
                return;
            }

            // Filter logic: Check if the unformatted or formatted name includes the search query
            const filteredZones = allTimeZones.filter(tz => {
                const rawName = tz.toLowerCase();
                const prettyName = formatZoneName(tz).toLowerCase();
                return rawName.includes(query) || prettyName.includes(query);
            }).slice(0, 50); // Limit to 50 results for performance

            if (filteredZones.length === 0) {
                tzList.innerHTML = `<li class="px-4 py-3 text-slate-500 text-sm">No cities found.</li>`;
            } else {
                filteredZones.forEach(tz => {
                    const li = document.createElement('li');
                    li.className = 'px-4 py-3 hover:bg-blue-600/20 hover:text-blue-300 cursor-pointer flex justify-between items-center border-b border-slate-700/50 last:border-0 transition-colors text-sm';
                    
                    const isAlreadyAdded = activeZones.includes(tz);
                    
                    li.innerHTML = `
                        <span>${formatZoneName(tz)}</span>
                        ${isAlreadyAdded ? '<i class="fas fa-check text-blue-500"></i>' : '<i class="fas fa-plus text-slate-500"></i>'}
                    `;
                    
                    if (!isAlreadyAdded) {
                        li.onclick = () => addZone(tz);
                    } else {
                        li.classList.add('opacity-50', 'cursor-not-allowed');
                        li.classList.remove('hover:bg-blue-600/20', 'hover:text-blue-300');
                    }
                    
                    tzList.appendChild(li);
                });
            }
            
            dropdown.classList.remove('hidden');
        });

        // Close dropdown when clicking outside
        document.addEventListener('click', (e) => {
            if (!searchInput.contains(e.target) && !dropdown.contains(e.target)) {
                dropdown.classList.add('hidden');
            }
        });

        // Initialize
        renderClocks();
        setInterval(updateTimes, 1000); // Tick every second

    </script>
</body>
</html>

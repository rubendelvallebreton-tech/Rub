<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ServiceApp - Conecta y Ayuda</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome corregido -->
    <link rel="stylesheet" href="https://cloudflare.com">
    <style>
        .hidden { display: none; }
        body { max-width: 450px; margin: 0 auto; border-right: 1px solid #eee; border-left: 1px solid #eee; font-family: sans-serif; }
        .card-enter { animation: slideIn 0.3s ease-out; }
        @keyframes slideIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        /* Corrección de colores dinámicos para Tailwind */
        .bg-blue-100 { background-color: #dbeafe; } .text-blue-600 { color: #2563eb; } .text-blue-700 { color: #1d4ed8; }
        .bg-green-100 { background-color: #dcfce7; } .text-green-600 { color: #16a34a; } .text-green-700 { color: #15803d; }
    </style>
</head>
<body class="bg-gray-50 h-screen flex flex-col relative overflow-hidden">

    <header class="bg-white p-4 shadow-sm z-10">
        <div class="relative">
            <input type="text" id="searchInput" onkeyup="filterCards()" placeholder="Buscar fontanero, limpieza..."
                   class="w-full bg-gray-100 rounded-full py-2 px-10 focus:outline-none focus:ring-2 focus:ring-blue-500 border border-gray-200">
            <i class="fa-solid fa-magnifying-glass absolute left-4 top-3 text-gray-400"></i>
        </div>
    </header>

    <main class="flex-1 overflow-y-auto p-4 space-y-4 pb-24">
        <div class="flex justify-between items-center">
            <h2 class="text-xl font-black text-gray-800 uppercase tracking-tight">Cerca de ti</h2>
            <span id="counter" class="text-xs text-blue-600 font-bold bg-blue-50 px-2 py-1 rounded">0 resultados</span>
        </div>
        <div id="cardsContainer" class="space-y-4"></div>
    </main>

    <div id="formModal" class="hidden absolute inset-0 bg-white z-50 p-6 flex flex-col">
        <div class="flex justify-between items-center mb-8">
            <h2 class="text-2xl font-black">Nuevo Anuncio</h2>
            <button onclick="toggleForm()" class="bg-gray-100 w-10 h-10 rounded-full flex items-center justify-center text-gray-500">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <form id="jobForm" class="space-y-6">
            <div>
                <label class="block text-xs font-bold text-gray-400 uppercase mb-1">Nombre Completo</label>
                <input type="text" id="userName" placeholder="Ej. Juan Pérez" class="w-full border-b-2 py-2 outline-none focus:border-blue-500 transition-colors" required>
            </div>
            <div>
                <label class="block text-xs font-bold text-gray-400 uppercase mb-1">Categoría / Oficio</label>
                <input type="text" id="userJob" placeholder="Ej. Electricista" class="w-full border-b-2 py-2 outline-none focus:border-blue-500 transition-colors" required>
            </div>
            <div>
                <label class="block text-xs font-bold text-gray-400 uppercase mb-1">Descripción</label>
                <textarea id="userDesc" placeholder="Detalla tu oferta..." class="w-full border-b-2 py-2 outline-none focus:border-blue-500 h-24 resize-none" required></textarea>
            </div>
            <button type="submit" class="w-full bg-blue-600 text-white py-4 rounded-2xl font-bold shadow-lg hover:bg-blue-700 active:scale-95 transition-all">
                PUBLICAR AHORA
            </button>
        </form>
    </div>

    <button onclick="toggleForm()" class="absolute bottom-28 right-6 bg-black text-white w-14 h-14 rounded-full shadow-2xl flex items-center justify-center text-xl transition-transform active:scale-90 z-20">
        <i class="fa-solid fa-plus"></i>
    </button>

    <nav class="bg-white border-t flex justify-around py-4 absolute bottom-0 w-full z-10">
        <button class="text-blue-600 flex flex-col items-center"><i class="fa-solid fa-house text-xl"></i></button>
        <button class="text-gray-300 flex flex-col items-center"><i class="fa-solid fa-map-location-dot text-xl"></i></button>
        <button class="text-gray-300 flex flex-col items-center relative">
            <i class="fa-solid fa-message text-xl"></i>
            <span class="absolute top-0 right-0 bg-red-500 w-2 h-2 rounded-full border-2 border-white"></span>
        </button>
        <button class="text-gray-300 flex flex-col items-center"><i class="fa-solid fa-user text-xl"></i></button>
    </nav>

    <script>
        let ads = JSON.parse(localStorage.getItem('myAds')) || [
            { name: "Alfonso (43)", job: "Fontanería", desc: "Arreglo de tuberías y fugas en el centro.", color: "blue" },
            { name: "María (29)", job: "Limpieza", desc: "Limpieza profunda de hogar y oficinas.", color: "green" }
        ];

        function renderAds(data = ads) {
            const container = document.getElementById('cardsContainer');
            const counter = document.getElementById('counter');
            container.innerHTML = '';
            counter.innerText = `${data.length} resultados`;
           
            data.forEach(ad => {
                const color = ad.color || 'blue';
                container.innerHTML += `
                    <div class="bg-white p-4 rounded-2xl shadow-sm border border-gray-100 card-enter">
                        <div class="flex items-center space-x-3">
                            <div class="w-10 h-10 bg-${color}-100 rounded-full flex items-center justify-center text-${color}-600">
                                <i class="fa-solid fa-user"></i>
                            </div>
                            <div>
                                <h3 class="font-bold text-gray-800">${ad.name}</h3>
                                <span class="text-[10px] bg-${color}-100 text-${color}-700 px-2 py-0.5 rounded-full uppercase font-black">${ad.job}</span>
                            </div>
                        </div>
                        <p class="text-sm text-gray-600 mt-3 font-medium italic">"${ad.desc}"</p>
                        <div class="mt-4 pt-3 border-t flex justify-between items-center">
                            <span class="text-xs text-gray-400"><i class="fa-solid fa-location-dot mr-1"></i> A 2.5km</span>
                            <button class="text-blue-600 font-bold text-xs">CONTACTAR</button>
                        </div>
                    </div>
                `;
            });
        }

        function toggleForm() { document.getElementById('formModal').classList.toggle('hidden'); }

        document.getElementById('jobForm').onsubmit = function(e) {
            e.preventDefault();
            const newAd = {
                name: document.getElementById('userName').value,
                job: document.getElementById('userJob').value,
                desc: document.getElementById('userDesc').value,
                color: 'green'
            };
            ads.unshift(newAd);
            localStorage.setItem('myAds', JSON.stringify(ads));
            renderAds();
            toggleForm();
            this.reset();
        };

        function filterCards() {
            const query = document.getElementById('searchInput').value.toLowerCase();
            const filtered = ads.filter(ad =>
                ad.job.toLowerCase().includes(query) || ad.name.toLowerCase().includes(query)
            );
            renderAds(filtered);
        }

        renderAds();
    </script>
</body>
</html>

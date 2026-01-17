<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Enterprise STR Catalog | Your Hometowne Handyman LLC</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&family=JetBrains+Mono:wght@500&display=swap');
        :root { --brand-blue: #3b82f6; --bg-deep: #020617; }
        body { font-family: 'Inter', sans-serif; background-color: var(--bg-deep); color: #f8fafc; }
        .custom-scrollbar::-webkit-scrollbar { width: 6px; }
        .custom-scrollbar::-webkit-scrollbar-track { background: #020617; }
        .custom-scrollbar::-webkit-scrollbar-thumb { background: #1e293b; border-radius: 10px; }
        .service-card { transition: all 0.1s ease; border: 1px solid #1e293b; background: #0f172a; cursor: pointer; }
        .service-card:hover { border-color: var(--brand-blue); background: #1e293b; }
        .monospaced { font-family: 'JetBrains Mono', monospace; }
        @media print {
            .no-print { display: none !important; }
            body { background: white !important; color: black !important; }
            .print-container { box-shadow: none !important; border: 1px solid #000 !important; width: 100% !important; background: white !important; color: black !important; }
            .text-white, .text-slate-200, .text-blue-400, .text-slate-400, .text-emerald-500 { color: black !important; }
            .bg-slate-900, .bg-slate-950 { background: #fff !important; border-bottom: 1px solid #000 !important; }
        }
    </style>
</head>
<body class="min-h-screen">

    <nav class="no-print border-b border-slate-800 bg-slate-950/90 sticky top-0 z-50 backdrop-blur-md">
        <div class="max-w-[1600px] mx-auto px-6 h-16 flex items-center justify-between">
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 bg-blue-600 rounded flex items-center justify-center font-black text-white text-xl italic">H</div>
                <div class="leading-tight">
                    <span class="block font-black text-lg uppercase">Your Hometowne Handyman <span class="text-blue-500 italic">LLC</span></span>
                    <span class="text-[10px] font-bold text-slate-500 uppercase tracking-widest">Greenville/Easley Market • (821) 888-7726</span>
                </div>
            </div>
            <div class="flex gap-4">
                <button onclick="window.print()" class="bg-blue-600 hover:bg-blue-500 text-white px-5 py-2 rounded font-bold text-xs uppercase tracking-widest transition">Export Work Order</button>
            </div>
        </div>
    </nav>

    <main class="max-w-[1600px] mx-auto p-4 grid grid-cols-1 lg:grid-cols-12 gap-6">
        
        <!-- Left Side: Catalog -->
        <div class="lg:col-span-7 no-print space-y-4">
            <div class="bg-slate-900/50 p-4 rounded-xl border border-slate-800 flex flex-wrap gap-4">
                <div class="flex-grow min-w-[250px]">
                    <label class="text-[10px] font-black text-slate-500 uppercase tracking-widest mb-1 block">Property</label>
                    <input type="text" id="propName" oninput="update()" class="w-full bg-slate-950 border border-slate-700 rounded px-3 py-2 text-sm" placeholder="Address...">
                </div>
                <div class="w-48">
                    <label class="text-[10px] font-black text-slate-500 uppercase tracking-widest mb-1 block">STR Membership</label>
                    <select id="tier" onchange="update()" class="w-full bg-slate-950 border border-slate-700 rounded px-3 py-2 text-sm text-blue-400 font-bold">
                        <option value="1.00">Standard Rate</option>
                        <option value="0.95">Bronze (-5%)</option>
                        <option value="0.90">Silver (-10%)</option>
                        <option value="0.85">Gold (-15%)</option>
                        <option value="0.80">Diamond (-20%)</option>
                        <option value="0.75">Platinum (-25%)</option>
                    </select>
                </div>
                <div class="flex-grow min-w-[200px]">
                    <label class="text-[10px] font-black text-slate-500 uppercase tracking-widest mb-1 block">Search 200+ Services</label>
                    <input type="text" id="search" oninput="filter()" class="w-full bg-slate-950 border border-slate-700 rounded px-3 py-2 text-sm" placeholder="Filter by keyword...">
                </div>
            </div>

            <div id="catalog" class="h-[75vh] overflow-y-auto pr-2 custom-scrollbar space-y-6 pb-20">
                <!-- Massive Catalog Injected Here -->
            </div>
        </div>

        <!-- Right Side: Invoice -->
        <div class="lg:col-span-5 relative">
            <div id="invoice" class="print-container bg-slate-900 border border-slate-800 rounded-2xl overflow-hidden flex flex-col min-h-[850px] shadow-2xl sticky top-24">
                <div class="bg-slate-950 p-6 border-b border-slate-800">
                    <div class="flex justify-between items-start">
                        <div>
                            <h2 class="text-xl font-black text-white italic uppercase leading-none">Your Hometowne Handyman <span class="text-blue-500">LLC</span></h2>
                            <p class="text-[10px] font-bold text-slate-500 mt-2">schandyman4u@gmail.com | (821) 888-7726</p>
                        </div>
                        <div class="text-right">
                            <p id="tierBadge" class="text-[10px] font-black bg-blue-600 text-white px-2 py-1 rounded">WORK ORDER</p>
                        </div>
                    </div>
                    <div class="mt-8 flex justify-between items-end">
                        <div>
                            <p class="text-[10px] font-black text-slate-500 uppercase tracking-widest">Location</p>
                            <p id="outProp" class="text-lg font-extrabold text-white uppercase tracking-tight">Select Property</p>
                        </div>
                        <p id="outDate" class="text-[10px] font-bold text-slate-400"></p>
                    </div>
                </div>

                <div class="p-4 flex-grow overflow-y-auto">
                    <table class="w-full text-xs">
                        <thead>
                            <tr class="text-slate-500 font-black uppercase tracking-widest border-b border-slate-800">
                                <th class="text-left pb-3">Scope of Work</th>
                                <th class="text-right pb-3 px-4">Market</th>
                                <th class="text-right pb-3">STR Net</th>
                            </tr>
                        </thead>
                        <tbody id="lines" class="divide-y divide-slate-800/50"></tbody>
                    </table>
                </div>

                <div class="p-6 bg-slate-950 border-t border-slate-800">
                    <div class="space-y-2">
                        <div class="flex justify-between text-xs font-bold text-slate-500">
                            <span>Market Total</span>
                            <span id="outMarket">$0.00</span>
                        </div>
                        <div class="flex justify-between text-xs font-bold text-emerald-500">
                            <span>Partner Savings</span>
                            <span id="outDisc">-$0.00</span>
                        </div>
                        <div class="flex justify-between items-center pt-4 border-t border-slate-800 mt-2">
                            <div>
                                <p class="text-[10px] font-black text-slate-500 uppercase tracking-widest">Final Total</p>
                                <p id="outTotal" class="text-4xl font-black text-white monospaced tracking-tighter">$0.00</p>
                            </div>
                            <button onclick="clearAll()" class="no-print text-[10px] font-bold text-red-500 border border-red-500/20 px-3 py-1 rounded">Reset</button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </main>

    <script>
        const services = {
            "🔒 SMART ACCESS & SECURITY": [
                {n: "August/Yale Smart Lock Install & Config", p: 145},
                {n: "Schlage Encode Deadbolt Deployment", p: 155},
                {n: "Kwikset Halo Wi-Fi Lock Setup", p: 145},
                {n: "Keypad Entry Retrofit (Mechanical)", p: 95},
                {n: "Ring Video Doorbell (Hardwired)", p: 125},
                {n: "Ring Floodlight Camera Install", p: 185},
                {n: "Nest Cam (Outdoor/Battery) Mounting", p: 95},
                {n: "Security Gate Latch Realignment", p: 85},
                {n: "Smart Hub / Bridge Configuration", p: 75},
                {n: "Door Closer (Commercial Style) Install", p: 195},
                {n: "Peep-Hole Camera Deployment", p: 85},
                {n: "Panic Bar Hardware Service", p: 225},
                {n: "Secondary Entry Deadbolt Addition", p: 115},
                {n: "Lock Rekeying (Per Cylinder)", p: 45},
                {n: "Broken Key Extraction & Lube", p: 75}
            ],
            "⚡ ELECTRICAL & LIGHTING": [
                {n: "Ceiling Fan (Standard Replace)", p: 195},
                {n: "Ceiling Fan (New Install/Bracing)", p: 325},
                {n: "Light Fixture Swap (Interior)", p: 95},
                {n: "Chandelier Deployment (Over 10ft)", p: 350},
                {n: "Recessed Lighting (LED Retrofit/6pk)", p: 275},
                {n: "GFCI Receptacle Replacement (Safety)", p: 95},
                {n: "USB Wall Outlet Conversion", p: 65},
                {n: "Dimmer Switch (Smart/Manual) Install", p: 85},
                {n: "Bad Outlet / Switch Troubleshooting", p: 125},
                {n: "Exhaust Fan (Bathroom) Replacement", p: 225},
                {n: "Smoke/CO2 Integrated Detector (Unit)", p: 85},
                {n: "Main Panel Breaker Swap", p: 145},
                {n: "TV Power Relocation (In-Wall Kit)", p: 185},
                {n: "Undercabinet LED Strip Lighting", p: 165},
                {n: "Floodlight Bulb Service (Extension Pole)", p: 65},
                {n: "Exterior Post Light Installation", p: 245},
                {n: "Motion Sensor Security Light", p: 145},
                {n: "Attic Light / Socket Addition", p: 125},
                {n: "Hardwire Appliance Connection", p: 115},
                {n: "Whole House Surge Protection", p: 325}
            ],
            "💧 PLUMBING & BATHROOM": [
                {n: "Kitchen Faucet Replacement", p: 195},
                {n: "Bath Vanity Faucet Swap", p: 165},
                {n: "Garbage Disposal (1/2 HP Stainless)", p: 225},
                {n: "Garbage Disposal (Unjam/Service)", p: 85},
                {n: "Toilet Precision Re-seat (Wax/Bolts)", p: 185},
                {n: "Toilet Fill/Flush Valve Rebuild", p: 125},
                {n: "Toilet Full Unit Installation", p: 245},
                {n: "Sump Pump Replacement (Primary)", p: 375},
                {n: "Kitchen Sink Deep Basket Strainer", p: 95},
                {n: "Supply Line (Stainless) Swap", p: 65},
                {n: "P-Trap / Waste Line Reconstruction", p: 125},
                {n: "Shower Head / Wand Deployment", p: 75},
                {n: "Bathtub Perimeter Re-Caulking", p: 145},
                {n: "Shower Glass Door Realignment", p: 115},
                {n: "Dishwasher Installation (Full)", p: 225},
                {n: "Refrigerator Water Line (Copper/SS)", p: 165},
                {n: "Hose Bibb Replacement (Exterior)", p: 185},
                {n: "Drain Snake (Mechanical - Minor)", p: 125},
                {n: "Drain Snake (Main Line - Heavy)", p: 275},
                {n: "Water Heater Heating Element Swap", p: 195}
            ],
            "🔨 INTERIOR, DRYWALL & CARPENTRY": [
                {n: "Drywall Patch (Tennis Ball Size)", p: 125},
                {n: "Drywall Patch (Large/Sheetrock)", p: 295},
                {n: "Ceiling Texture Match (Popcorn/Orange)", p: 185},
                {n: "TV Wall Mounting (Up to 65in)", p: 145},
                {n: "TV Wall Mounting (70in+ Heavy)", p: 225},
                {n: "Door Trim / Casing Installation", p: 145},
                {n: "Baseboard Replacement (Per Room)", p: 195},
                {n: "Crown Molding Installation (Room)", p: 350},
                {n: "Door Slab Trim/Plane (Rubbing)", p: 95},
                {n: "Bifold Closet Door Alignment", p: 85},
                {n: "LVP Flooring Plank Swap (Small)", p: 225},
                {n: "Laminate Flooring Repair (Gap)", p: 125},
                {n: "Cabinet Handle/Hardware Template Drill", p: 145},
                {n: "Cabinet Hinge Realignment", p: 75},
                {n: "Drawer Slide Replacement", p: 95},
                {n: "Window Blind/Shade Installation", p: 65},
                {n: "Curtain Rod / Drapery Deployment", p: 75},
                {n: "Furniture Assembly (Desk/Bed)", p: 185},
                {n: "Furniture Assembly (Large Wardrobe)", p: 325},
                {n: "Stair Handrail Securement", p: 115}
            ],
            "🏡 EXTERIOR & GROUNDS": [
                {n: "Gutter Cleaning (Full House STR)", p: 275},
                {n: "Gutter Spike/Bracket Reinforcement", p: 125},
                {n: "Downspout Extension / Underground", p: 165},
                {n: "Pressure Wash Driveway & Entry", p: 225},
                {n: "Pressure Wash Whole House (Siding)", p: 450},
                {n: "Deck Board Replacement (Standard)", p: 145},
                {n: "Deck Railing Repair (Safety)", p: 185},
                {n: "Fence Gate Latch/Hinge Service", p: 95},
                {n: "Mailbox & Post (In-Ground Concrete)", p: 245},
                {n: "Window Screen Re-mesh (Per Unit)", p: 65},
                {n: "Exterior Caulk (Window/Door Seal)", p: 125},
                {n: "Siding Piece Replacement (Vinyl)", p: 165},
                {n: "Storm Door Installation", p: 275},
                {n: "House Number Deployment (Modern)", p: 75},
                {n: "Flagpole Mount / Bracket", p: 65},
                {n: "Shutter Securement / Replacement", p: 145}
            ],
            "🛋️ STR SPECIALIZED & AMENITY": [
                {n: "Grill Deep Clean & Degrease", p: 165},
                {n: "Propane Tank Station Setup", p: 75},
                {n: "Outdoor Furniture Set Assembly", p: 225},
                {n: "Fire Pit Area Setup & Leveling", p: 275},
                {n: "Kitchen Inventory Check & Fix", p: 125},
                {n: "Owner's Closet Partition / Lock", p: 185},
                {n: "Amenity Signage / Frame Mounting", p: 85},
                {n: "Game Room Table Assembly (Pool/Ping)", p: 350},
                {n: "Arcade Cabinet Build / Config", p: 225},
                {n: "Patio Umbrella / Base Setup", p: 65}
            ]
        };

        let currentOrder = [];
        const tripFee = 125.00;

        function renderCatalog() {
            const container = document.getElementById('catalog');
            container.innerHTML = '';
            Object.keys(services).forEach(category => {
                const wrap = document.createElement('div');
                wrap.innerHTML = `
                    <div class="flex items-center gap-4 mb-3">
                        <h3 class="text-[10px] font-black text-blue-500 uppercase tracking-[0.2em] whitespace-nowrap">${category}</h3>
                        <div class="h-px bg-slate-800 w-full"></div>
                    </div>
                    <div class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-2">
                        ${services[category].map(s => `
                            <div onclick="add('${s.n}', ${s.p})" class="service-card p-3 rounded-lg group">
                                <div class="flex justify-between items-start gap-2">
                                    <span class="text-[11px] font-bold text-slate-300 leading-tight group-hover:text-white">${s.n}</span>
                                    <span class="text-[10px] font-black text-slate-500 monospaced whitespace-nowrap">$${s.p}</span>
                                </div>
                            </div>
                        `).join('')}
                    </div>
                `;
                container.appendChild(wrap);
            });
        }

        function add(n, p) { currentOrder.push({n, p}); update(); }
        function remove(i) { currentOrder.splice(i, 1); update(); }
        function clearAll() { currentOrder = []; update(); }

        function update() {
            const tierEl = document.getElementById('tier');
            const tierMult = parseFloat(tierEl.value);
            const tierLabel = tierEl.options[tierEl.selectedIndex].text.toLowerCase();
            
            // Check if Diamond (0.80) or Platinum (0.75) for trip fee waiver
            const isTopTier = tierMult <= 0.80; 

            document.getElementById('outProp').innerText = document.getElementById('propName').value || "SELECT PROPERTY";
            document.getElementById('tierBadge').innerText = tierEl.options[tierEl.selectedIndex].text.toUpperCase();

            const tbody = document.getElementById('lines');
            tbody.innerHTML = '';

            // Mobilization Line
            const mobilizationNet = isTopTier ? 0 : tripFee;
            const mobilizationRow = document.createElement('tr');
            mobilizationRow.innerHTML = `
                <td class="py-3">
                    <p class="font-bold text-slate-400 italic">Service Call / Mobilization Base</p>
                    ${isTopTier ? `<p class="text-[9px] text-emerald-500 font-black uppercase tracking-widest mt-0.5">Complementary ${tierLabel.split(' ')[0]} Perk</p>` : ''}
                </td>
                <td class="text-right py-3 px-4 monospaced text-slate-500">$${tripFee.toFixed(2)}</td>
                <td class="text-right py-3 monospaced font-bold ${isTopTier ? 'text-emerald-500' : 'text-white'}">$${mobilizationNet.toFixed(2)}</td>
            `;
            tbody.appendChild(mobilizationRow);

            let market = tripFee;
            let net = mobilizationNet;

            currentOrder.forEach((item, i) => {
                const itemNet = item.p * tierMult;
                market += item.p;
                net += itemNet;
                const tr = document.createElement('tr');
                tr.innerHTML = `
                    <td class="py-3">
                        <p class="font-bold text-slate-200">${item.n}</p>
                        <button onclick="remove(${i})" class="no-print text-[8px] font-bold text-red-500 uppercase mt-1">[Remove]</button>
                    </td>
                    <td class="text-right py-3 px-4 monospaced text-slate-500">$${item.p.toFixed(2)}</td>
                    <td class="text-right py-3 monospaced font-bold text-blue-400">$${itemNet.toFixed(2)}</td>
                `;
                tbody.appendChild(tr);
            });

            document.getElementById('outMarket').innerText = `$${market.toFixed(2)}`;
            document.getElementById('outDisc').innerText = `-$${(market - net).toFixed(2)}`;
            document.getElementById('outTotal').innerText = `$${net.toFixed(2)}`;
            document.getElementById('outDate').innerText = new Date().toLocaleDateString();
        }

        function filter() {
            const q = document.getElementById('search').value.toLowerCase();
            document.querySelectorAll('.service-card').forEach(c => {
                c.style.display = c.innerText.toLowerCase().includes(q) ? 'block' : 'none';
            });
        }

        window.onload = renderCatalog;
    </script>
</body>
</html>



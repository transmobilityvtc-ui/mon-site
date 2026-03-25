<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Transmobility Excellence | Géométrie Sacrée & Prestige</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Syncopate:wght@400;700&family=Plus+Jakarta+Sans:wght@200;300;400;700;800&display=swap');

        :root {
            --phi: 1.618;
            --sacred-gold: #c5a059;
            --deep-black: #050505;
            --electric-green: #00ff88;
        }

        body {
            background-color: var(--deep-black);
            color: #ffffff;
            font-family: 'Plus Jakarta Sans', sans-serif;
            overflow-x: hidden;
            line-height: var(--phi);
        }

        .font-syncopate { font-family: 'Syncopate', sans-serif; }

        /* Trame Fleur de Vie */
        .flower-of-life {
            position: absolute;
            inset: 0;
            background-image: url("data:image/svg+xml,%3Csvg width='100' height='100' viewBox='0 0 100 100' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='%23c5a059' fill-opacity='0.05'%3E%3Ccircle cx='50' cy='50' r='30' stroke='%23c5a059' stroke-width='0.5' fill='none'/%3E%3Ccircle cx='50' cy='20' r='30' stroke='%23c5a059' stroke-width='0.5' fill='none'/%3E%3Ccircle cx='50' cy='80' r='30' stroke='%23c5a059' stroke-width='0.5' fill='none'/%3E%3Ccircle cx='24' cy='35' r='30' stroke='%23c5a059' stroke-width='0.5' fill='none'/%3E%3Ccircle cx='76' cy='35' r='30' stroke='%23c5a059' stroke-width='0.5' fill='none'/%3E%3Ccircle cx='24' cy='65' r='30' stroke='%23c5a059' stroke-width='0.5' fill='none'/%3E%3Ccircle cx='76' cy='65' r='30' stroke='%23c5a059' stroke-width='0.5' fill='none'/%3E%3C/g%3E%3C/svg%3E");
            opacity: 0.5;
            pointer-events: none;
        }

        /* Curseur Aura */
        #cursor {
            width: 20px;
            height: 20px;
            background: var(--sacred-gold);
            border-radius: 50%;
            position: fixed;
            pointer-events: none;
            z-index: 10000;
            mix-blend-mode: overlay;
            filter: blur(8px);
            transition: transform 0.1s ease-out;
        }

        /* Texte Or Radiant */
        .text-gold-radiant {
            background: linear-gradient(to right, #bf953f, #fcf6ba, #b38728, #fbf5b7, #aa771c);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            text-shadow: 0 0 20px rgba(197, 160, 89, 0.2);
        }

        .glass-sacred {
            background: rgba(255, 255, 255, 0.01);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(197, 160, 89, 0.1);
            border-radius: calc(1.5rem * var(--phi));
            transition: all 0.6s cubic-bezier(0.16, 1, 0.3, 1);
        }
        
        .glass-sacred:hover {
            border-color: var(--sacred-gold);
            background: rgba(197, 160, 89, 0.03);
            transform: translateY(-5px);
        }

        .phi-card {
            aspect-ratio: 1 / 0.618;
            display: flex;
            flex-direction: column;
            justify-content: center;
        }

        .qr-seal {
            position: relative;
            padding: 20px;
            background: white;
            border-radius: 2rem;
            box-shadow: 0 0 50px rgba(197, 160, 89, 0.3);
        }

        .qr-seal::before {
            content: '';
            position: absolute;
            inset: -15px;
            border: 2px solid var(--sacred-gold);
            border-radius: 2.5rem;
            animation: rotate-geo 20s linear infinite;
        }

        @keyframes rotate-geo {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }

        #loader-sacred {
            position: fixed;
            inset: 0;
            background: var(--deep-black);
            z-index: 9999;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .fibonacci-draw {
            stroke: var(--sacred-gold);
            stroke-dasharray: 1000;
            stroke-dashoffset: 1000;
            animation: draw 3s forwards ease-in-out;
        }

        @keyframes draw { to { stroke-dashoffset: 0; } }

        .dest-card {
            background: linear-gradient(135deg, rgba(255,255,255,0.03) 0%, rgba(197, 160, 89, 0.05) 100%);
            border: 1px solid rgba(197, 160, 89, 0.1);
        }

        .star-gold { color: var(--sacred-gold); text-shadow: 0 0 10px rgba(197, 160, 89, 0.5); }
    </style>
</head>
<body class="antialiased">

    <!-- Loader Spirale -->
    <div id="loader-sacred">
        <svg width="150" height="150" viewBox="0 0 100 100">
            <path class="fibonacci-draw" fill="none" stroke-width="0.5" d="M 50,50 m -0,0 a 1,1 0 1,0 2,0 a 2,2 0 1,0 -4,0 a 3,3 0 1,0 6,0 a 5,5 0 1,0 -10,0 a 8,8 0 1,0 16,0 a 13,13 0 1,0 -26,0 a 21,21 0 1,0 42,0" />
        </svg>
    </div>

    <div id="cursor"></div>

    <header class="fixed w-full z-[200] px-10 py-8 flex justify-between items-center transition-all duration-700">
        <div class="text-2xl font-syncopate font-bold tracking-tighter text-gold-radiant">
            TRANS<span class="text-white">MOBILITY</span>
        </div>
        <div class="flex items-center gap-12">
            <a href="tel:0665103118" class="hidden md:block text-[10px] font-bold tracking-[5px] hover:text-gold-radiant transition-all">06 65 10 31 18</a>
            <button class="w-12 h-12 glass-sacred rounded-full flex items-center justify-center group">
                <div class="w-5 h-px bg-white group-hover:bg-gold-radiant mb-1 transition-all"></div>
                <div class="w-5 h-px bg-white group-hover:bg-gold-radiant transition-all"></div>
            </button>
        </div>
    </header>

    <main>
        <!-- Hero: Architecture Divine -->
        <section class="min-h-screen relative flex items-center px-10 overflow-hidden">
            <div class="flower-of-life opacity-20"></div>
            
            <div class="container mx-auto grid lg:grid-cols-12 gap-10 items-center relative z-10">
                <div class="lg:col-span-8">
                    <div class="overflow-hidden mb-6">
                        <span class="text-gold-radiant font-bold tracking-[15px] uppercase text-[10px] block reveal-text">La Géométrie de l'Excellence</span>
                    </div>
                    <h1 class="text-[clamp(3.5rem,10vw,9rem)] font-syncopate font-bold leading-[0.8] mb-12">
                        PUR <br> <span class="text-gold-radiant">PRÉSTIGE</span>
                    </h1>
                    <div class="flex items-center gap-12">
                        <div class="w-32 h-px bg-gold-radiant/30"></div>
                        <p class="text-[11px] uppercase tracking-[5px] text-gray-400 max-w-sm leading-relaxed">
                            Transferts VIP, Navettes Événementielles & Conciergerie en Vendée.
                        </p>
                    </div>
                </div>

                <div class="lg:col-span-4">
                    <div class="glass-sacred p-12 relative">
                        <h4 class="font-syncopate text-[10px] text-gold-radiant font-bold tracking-[8px] mb-10 text-center uppercase">Devis Instantané</h4>
                        <div class="space-y-8">
                            <div class="group">
                                <label class="text-[8px] font-black uppercase tracking-[4px] text-gray-500 mb-2 block group-focus-within:text-gold-radiant transition-colors">Point de départ</label>
                                <input type="text" placeholder="Gare, Arena, Camping..." class="w-full bg-transparent border-b border-gold-radiant/20 py-3 focus:outline-none text-sm placeholder:text-white/10">
                            </div>
                            <button onclick="window.location.href='https://wa.me/33665103118'" class="w-full py-5 bg-gold-radiant text-black font-black text-[10px] tracking-[6px] uppercase rounded-full hover:bg-white transition-all shadow-2xl shadow-gold-radiant/20">
                                Réserver l'Exception
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- NOUVELLE SECTION : DESTINATIONS PHARES -->
        <section class="py-32 relative">
            <div class="container mx-auto px-10">
                <div class="text-center mb-20">
                    <h2 class="text-4xl font-syncopate font-bold text-gold-radiant uppercase tracking-widest">Destinations <br> <span class="text-white">Stratégiques</span></h2>
                </div>
                <div class="grid md:grid-cols-3 gap-8">
                    <div class="dest-card p-10 rounded-[2rem] hover:bg-gold-radiant/10 transition-all cursor-pointer">
                        <div class="flex justify-between items-start mb-6">
                            <i class="fas fa-tent text-3xl text-gold-radiant"></i>
                            <span class="text-[8px] border border-gold-radiant/30 px-3 py-1 rounded-full text-gold-radiant">NAVETTES</span>
                        </div>
                        <h4 class="font-syncopate text-xs font-bold mb-4">CAMPINGS LITTORAL</h4>
                        <p class="text-[10px] text-gray-400 uppercase tracking-widest">Desserte premium des campings 4 & 5 étoiles de Vendée. Voyages groupés ou privés.</p>
                    </div>
                    <div class="dest-card p-10 rounded-[2rem] hover:bg-gold-radiant/10 transition-all cursor-pointer">
                        <div class="flex justify-between items-start mb-6">
                            <i class="fas fa-theater-masks text-3xl text-gold-radiant"></i>
                            <span class="text-[8px] border border-gold-radiant/30 px-3 py-1 rounded-full text-gold-radiant">SPECTACLES</span>
                        </div>
                        <h4 class="font-syncopate text-xs font-bold mb-4">ARENA DES SABLES</h4>
                        <p class="text-[10px] text-gray-400 uppercase tracking-widest">Accès privilégié pour vos concerts et événements sportifs. Fin de soirée sécurisée.</p>
                    </div>
                    <div class="dest-card p-10 rounded-[2rem] hover:bg-gold-radiant/10 transition-all cursor-pointer">
                        <div class="flex justify-between items-start mb-6">
                            <i class="fas fa-monument text-3xl text-gold-radiant"></i>
                            <span class="text-[8px] border border-gold-radiant/30 px-3 py-1 rounded-full text-gold-radiant">BUSINESS</span>
                        </div>
                        <h4 class="font-syncopate text-xs font-bold mb-4">VENDÉE SPACE</h4>
                        <p class="text-[10px] text-gray-400 uppercase tracking-widest">Service VIP pour les délégations et séminaires d'entreprises au Vendée Space.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- NOUVELLE SECTION : AVIS CLIENTS 5 ETOILES -->
        <section class="py-32 bg-white/5 relative">
            <div class="flower-of-life opacity-5"></div>
            <div class="container mx-auto px-10">
                <div class="flex flex-col lg:flex-row justify-between items-end mb-16 gap-10">
                    <div class="max-w-2xl">
                        <span class="text-gold-radiant font-bold tracking-[8px] uppercase text-[10px] mb-4 block">Satisfaction</span>
                        <h2 class="text-5xl font-syncopate font-bold leading-tight text-white">L'AVIS DE <br> NOS <span class="text-gold-radiant">INVITÉS</span></h2>
                    </div>
                    <div class="flex items-center gap-4 bg-black/40 p-6 rounded-2xl border border-gold-radiant/20">
                        <div class="text-4xl font-bold text-gold-radiant">5.0</div>
                        <div class="text-[8px] uppercase tracking-[3px] text-gray-400">Note moyenne <br> Google & Trustpilot</div>
                    </div>
                </div>

                <div class="grid md:grid-cols-3 gap-10">
                    <!-- Avis 1 -->
                    <div class="glass-sacred p-12 relative overflow-hidden group">
                        <div class="absolute -top-10 -right-10 text-[8rem] text-gold-radiant/5 font-black">"</div>
                        <div class="flex gap-1 mb-6">
                            <i class="fas fa-star star-gold"></i><i class="fas fa-star star-gold"></i><i class="fas fa-star star-gold"></i><i class="fas fa-star star-gold"></i><i class="fas fa-star star-gold"></i>
                        </div>
                        <p class="text-xs text-gray-300 italic mb-8 leading-relaxed">"Une navette impeccable pour l'Arena des Sables. Chauffeur très courtois et véhicule d'une propreté rare. À recommander les yeux fermés."</p>
                        <div class="flex items-center gap-4">
                            <div class="w-10 h-10 rounded-full bg-gold-radiant/20 flex items-center justify-center text-[10px] font-bold">JD</div>
                            <span class="text-[10px] font-bold uppercase tracking-widest">Jean-David R.</span>
                        </div>
                    </div>
                    <!-- Avis 2 -->
                    <div class="glass-sacred p-12 relative overflow-hidden group">
                        <div class="absolute -top-10 -right-10 text-[8rem] text-gold-radiant/5 font-black">"</div>
                        <div class="flex gap-1 mb-6">
                            <i class="fas fa-star star-gold"></i><i class="fas fa-star star-gold"></i><i class="fas fa-star star-gold"></i><i class="fas fa-star star-gold"></i><i class="fas fa-star star-gold"></i>
                        </div>
                        <p class="text-xs text-gray-300 italic mb-8 leading-relaxed">"Transport entre notre camping et le Vendée Space parfait. Le confort de la Tesla est incroyable. Service vraiment prestigieux."</p>
                        <div class="flex items-center gap-4">
                            <div class="w-10 h-10 rounded-full bg-gold-radiant/20 flex items-center justify-center text-[10px] font-bold">ML</div>
                            <span class="text-[10px] font-bold uppercase tracking-widest">Marie-Laure B.</span>
                        </div>
                    </div>
                    <!-- Avis 3 -->
                    <div class="glass-sacred p-12 relative overflow-hidden group">
                        <div class="absolute -top-10 -right-10 text-[8rem] text-gold-radiant/5 font-black">"</div>
                        <div class="flex gap-1 mb-6">
                            <i class="fas fa-star star-gold"></i><i class="fas fa-star star-gold"></i><i class="fas fa-star star-gold"></i><i class="fas fa-star star-gold"></i><i class="fas fa-star star-gold"></i>
                        </div>
                        <p class="text-xs text-gray-300 italic mb-8 leading-relaxed">"Ponctualité sacrée ! Pour un transfert VIP vers les Sables, Transmobility est devenu mon seul contact. Géométrie et luxe au rendez-vous."</p>
                        <div class="flex items-center gap-4">
                            <div class="w-10 h-10 rounded-full bg-gold-radiant/20 flex items-center justify-center text-[10px] font-bold">PT</div>
                            <span class="text-[10px] font-bold uppercase tracking-widest">Philippe T.</span>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Section Nombre d'Or Cards -->
        <section class="py-40">
            <div class="container mx-auto px-10">
                <div class="grid md:grid-cols-3 gap-8">
                    <div class="glass-sacred p-10 phi-card group">
                        <i class="fas fa-crown text-gold-radiant text-3xl mb-8 group-hover:scale-110 transition-transform"></i>
                        <h3 class="font-syncopate text-sm font-bold mb-4">MISE À DISPOSITION</h3>
                        <p class="text-[10px] text-gray-500 uppercase tracking-widest leading-loose">Un chauffeur dédié pour vos événements les plus exclusifs en Vendée.</p>
                    </div>
                    <div class="glass-sacred p-10 phi-card group border-gold-radiant/40">
                        <i class="fas fa-plane text-gold-radiant text-3xl mb-8 group-hover:scale-110 transition-transform"></i>
                        <h3 class="font-syncopate text-sm font-bold mb-4">TRANSFERTS HUB</h3>
                        <p class="text-[10px] text-gray-500 uppercase tracking-widest leading-loose">Connexion sereine vers les gares et aéroports du Grand Ouest.</p>
                    </div>
                    <div class="glass-sacred p-10 phi-card group">
                        <i class="fas fa-concierge-bell text-gold-radiant text-3xl mb-8 group-hover:scale-110 transition-transform"></i>
                        <h3 class="font-syncopate text-sm font-bold mb-4">CONCIERGERIE</h3>
                        <p class="text-[10px] text-gray-500 uppercase tracking-widest leading-loose">Bien plus qu'un transport, une assistance personnalisée 24/7.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Section Paiements : Harmonie Totale -->
        <section class="py-40 relative overflow-hidden bg-white/5">
            <div class="container mx-auto px-10 text-center relative z-10">
                <span class="text-gold-radiant font-bold tracking-[10px] uppercase text-[10px] mb-6 block">Transactions</span>
                <h2 class="text-5xl md:text-7xl font-syncopate font-bold mb-20">LIBERTÉ <br> <span class="text-outline text-gold-radiant">À BORD</span></h2>
                
                <div class="flex flex-wrap justify-center gap-12 opacity-60">
                    <div class="flex flex-col items-center gap-4">
                        <i class="fab fa-apple-pay text-5xl hover:text-gold-radiant transition-colors"></i>
                        <span class="text-[8px] tracking-[3px] font-bold">APPLE PAY</span>
                    </div>
                    <div class="flex flex-col items-center gap-4">
                        <i class="fab fa-cc-amex text-5xl hover:text-gold-radiant transition-colors"></i>
                        <span class="text-[8px] tracking-[3px] font-bold">AMEX</span>
                    </div>
                    <div class="flex flex-col items-center gap-4">
                        <i class="fab fa-cc-visa text-5xl hover:text-gold-radiant transition-colors"></i>
                        <span class="text-[8px] tracking-[3px] font-bold">VISA</span>
                    </div>
                    <div class="flex flex-col items-center gap-4">
                        <i class="fas fa-mobile-alt text-5xl hover:text-gold-radiant transition-colors"></i>
                        <span class="text-[8px] tracking-[3px] font-bold">SANS CONTACT</span>
                    </div>
                </div>
            </div>
        </section>

        <!-- Final : Le Sceau WhatsApp -->
        <section id="contact" class="py-40">
            <div class="container mx-auto px-10">
                <div class="glass-sacred p-20 flex flex-col items-center text-center relative overflow-hidden">
                    <div class="flower-of-life opacity-10"></div>
                    <h2 class="text-5xl font-syncopate font-bold mb-16 relative z-10">CONTACT <br> <span class="text-gold-radiant">IMMÉDIAT</span></h2>
                    
                    <div class="qr-seal relative z-10 mb-12">
                        <img src="https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=https://wa.me/33665103118&color=000000" alt="WhatsApp QR Code" class="w-48 h-48">
                    </div>
                    
                    <div class="relative z-10 space-y-6">
                        <a href="tel:0665103118" class="text-3xl font-bold tracking-tighter hover:text-gold-radiant transition-colors">06 65 10 31 18</a>
                        <p class="text-[10px] uppercase tracking-[6px] text-gray-500">Scannez pour un devis sur mesure</p>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <footer class="py-12 border-t border-gold-radiant/10 px-10">
        <div class="container mx-auto flex flex-col md:flex-row justify-between items-center gap-6">
            <div class="text-[10px] font-syncopate font-bold text-gold-radiant tracking-[4px]">TRANSMOBILITY EXCELLENCE</div>
            <div class="text-[9px] text-gray-600 uppercase tracking-[4px]">L'équilibre sacré du voyage © 2024</div>
        </div>
    </footer>

    <script>
        window.addEventListener('load', () => {
            gsap.to("#loader-sacred", { opacity: 0, duration: 1.5, delay: 2, onComplete: () => {
                document.getElementById('loader-sacred').style.display = 'none';
                startAnimations();
            }});
        });

        const cursor = document.getElementById('cursor');
        document.addEventListener('mousemove', (e) => {
            gsap.to(cursor, { x: e.clientX, y: e.clientY, duration: 0.2 });
        });

        function startAnimations() {
            gsap.registerPlugin(ScrollTrigger);

            // Révélation au scroll
            gsap.utils.toArray('.glass-sacred, .dest-card').forEach(el => {
                gsap.from(el, {
                    scrollTrigger: { trigger: el, start: "top 90%" },
                    y: 60,
                    opacity: 0,
                    duration: 1.5,
                    ease: "expo.out"
                });
            });

            // Parallaxe Fleur de vie
            gsap.to(".flower-of-life", {
                scrollTrigger: {
                    trigger: "body",
                    start: "top top",
                    end: "bottom bottom",
                    scrub: true
                },
                y: 100
            });
        }
    </script>
</body>
</html>

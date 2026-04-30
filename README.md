<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>হরোর এক্সপ্্লেইন | Horror Explain - ভয়ের নতুন ঠিকানা</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@300;400;500;600;700&display=swap');
        
        body {
            font-family: 'Hind Siliguri', sans-serif;
            background-color: #0a0a0a;
            color: #e0e0e0;
        }

        .horror-gradient {
            background: linear-gradient(180deg, #1a0000 0%, #0a0a0a 100%);
        }

        .story-card:hover {
            transform: translateY(-5px);
            transition: all 0.3s ease;
            box-shadow: 0 10px 20px rgba(255, 0, 0, 0.1);
        }

        .sidebar-active {
            transform: translateX(0);
        }

        .modal-overlay {
            background-color: rgba(0, 0, 0, 0.8);
            backdrop-filter: blur(5px);
        }

        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #0a0a0a;
        }
        ::-webkit-scrollbar-thumb {
            background: #440000;
            border-radius: 10px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #660000;
        }
    </style>
</head>
<body class="horror-gradient min-h-screen">

    <!-- Navigation -->
    <nav class="sticky top-0 z-50 bg-black/80 backdrop-blur-md border-b border-red-900/30 px-4 py-3 flex justify-between items-center">
        <div class="flex items-center gap-4">
            <button onclick="toggleSidebar()" class="text-2xl text-red-600 hover:text-red-500 transition">
                <i class="fas fa-bars"></i>
            </button>
            <h1 class="text-2xl font-bold text-red-600 tracking-wider">হরোর এক্সপ্্লেইন</h1>
        </div>
        <div class="flex items-center gap-4">
            <button class="text-xl text-gray-400 hover:text-red-500"><i class="fas fa-search"></i></button>
            <button class="text-xl text-gray-400 hover:text-red-500 relative">
                <i class="fas fa-bell"></i>
                <span class="absolute -top-1 -right-1 bg-red-600 text-[10px] rounded-full w-4 h-4 flex items-center justify-center text-white">৩</span>
            </button>
            <div onclick="toggleProfileMenu()" class="w-10 h-10 rounded-full bg-red-900 border border-red-600 cursor-pointer overflow-hidden">
                <img src="https://ui-avatars.com/api/?name=User&background=800&color=fff" alt="Profile">
            </div>
        </div>
    </nav>

    <!-- Sidebar Menu (Phase 3) -->
    <div id="sidebar" class="fixed inset-y-0 left-0 w-64 bg-zinc-900 border-r border-red-900/30 z-[60] transform -translateX-full transition-transform duration-300 ease-in-out">
        <div class="p-6">
            <div class="flex justify-between items-center mb-8">
                <span class="text-xl font-bold text-red-600">মেনু</span>
                <button onclick="toggleSidebar()" class="text-gray-400 hover:text-white"><i class="fas fa-times"></i></button>
            </div>
            <ul class="space-y-4">
                <li><a href="#" class="flex items-center gap-3 text-gray-300 hover:text-red-500 py-2"><i class="fas fa-home w-6"></i> Home</a></li>
                <li><a href="#" onclick="showView('my-stories')" class="flex items-center gap-3 text-gray-300 hover:text-red-500 py-2"><i class="fas fa-book-open w-6"></i> My Stories</a></li>
                <li><a href="#" onclick="showView('monetization')" class="flex items-center gap-3 text-gray-300 hover:text-red-500 py-2"><i class="fas fa-hand-holding-usd w-6"></i> Monetization</a></li>
                <li><a href="#" class="flex items-center gap-3 text-gray-300 hover:text-red-500 py-2"><i class="fas fa-headset w-6"></i> Support</a></li>
                <li><a href="#" class="flex items-center gap-3 text-gray-300 hover:text-red-500 py-2"><i class="fas fa-user-friends w-6"></i> Referral</a></li>
                <hr class="border-zinc-800">
                <li><a href="#" class="flex items-center gap-3 text-gray-300 hover:text-red-500 py-2"><i class="fas fa-file-contract w-6"></i> Terms</a></li>
                <li><a href="#" onclick="showView('admin')" class="flex items-center gap-3 text-red-400 hover:text-red-300 py-2"><i class="fas fa-user-shield w-6"></i> Admin Panel</a></li>
            </ul>
        </div>
    </div>

    <!-- Main Content Area -->
    <main class="max-w-4xl mx-auto p-4 pb-24">
        
        <!-- View: Home / Story Feed (Phase 6) -->
        <div id="view-home" class="view-section">
            <div class="flex justify-between items-center mb-6">
                <h2 class="text-xl font-semibold text-gray-200">লেটেস্ট গল্পগুলো</h2>
                <div class="flex gap-2">
                    <span class="px-3 py-1 bg-zinc-800 rounded-full text-xs cursor-pointer hover:bg-red-900">প্যারানরমাল</span>
                    <span class="px-3 py-1 bg-zinc-800 rounded-full text-xs cursor-pointer hover:bg-red-900">জ্বীন</span>
                    <span class="px-3 py-1 bg-zinc-800 rounded-full text-xs cursor-pointer hover:bg-red-900">শহুরে মিথ</span>
                </div>
            </div>

            <!-- Story Cards -->
            <div class="grid gap-6">
                <!-- Example Card -->
                <div class="story-card bg-zinc-900/50 border border-zinc-800 rounded-xl overflow-hidden cursor-pointer" onclick="openStory()">
                    <img src="https://images.unsplash.com/photo-1505635330303-31953c29b04f?auto=format&fit=crop&w=800&q=80" class="w-full h-48 object-cover opacity-80" alt="Story Cover">
                    <div class="p-4">
                        <div class="flex justify-between items-start mb-2">
                            <h3 class="text-lg font-bold text-red-500">মধ্যরাতের সেই রহস্যময় ছায়া</h3>
                            <span class="text-[10px] bg-red-900/30 text-red-400 px-2 py-1 rounded">প্যারানরমাল</span>
                        </div>
                        <p class="text-sm text-gray-400 line-clamp-2 mb-4">শহরের শেষ প্রান্তে সেই পুরনো বাড়িটা নিয়ে অনেক কথা শোনা যায়। কেউ বলে সেখানে এক অতৃপ্ত আত্মা ঘুরে বেড়ায়...</p>
                        <div class="flex justify-between items-center text-xs text-gray-500">
                            <div class="flex items-center gap-3">
                                <span><i class="fas fa-user mr-1"></i> আরিয়ান খান</span>
                                <span><i class="fas fa-eye mr-1"></i> ১.২k</span>
                                <span><i class="fas fa-heart mr-1"></i> ৪৫০</span>
                            </div>
                            <span>২ ঘণ্টা আগে</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- View: Create Story (Phase 4) -->
        <div id="view-create" class="view-section hidden">
            <h2 class="text-2xl font-bold mb-6 text-red-600">নতুন গল্প লিখুন</h2>
            <div class="space-y-4">
                <div>
                    <label class="block text-sm text-gray-400 mb-1">গল্পের শিরোনাম</label>
                    <input type="text" placeholder="শিরোনাম দিন..." class="w-full bg-zinc-900 border border-zinc-800 rounded-lg p-3 focus:outline-none focus:border-red-600">
                </div>
                <div>
                    <label class="block text-sm text-gray-400 mb-1">ক্যাটাগরি</label>
                    <select class="w-full bg-zinc-900 border border-zinc-800 rounded-lg p-3 focus:outline-none focus:border-red-600">
                        <option>প্যারানরমাল</option>
                        <option>জ্বীন</option>
                        <option>শহুরে মিথ</option>
                        <option>অন্যান্য</option>
                    </select>
                </div>
                <div>
                    <label class="block text-sm text-gray-400 mb-1">কভার ফটো আপলোড</label>
                    <div class="border-2 border-dashed border-zinc-800 rounded-lg p-8 text-center cursor-pointer hover:border-red-600 transition">
                        <i class="fas fa-cloud-upload-alt text-3xl mb-2 text-gray-600"></i>
                        <p class="text-sm text-gray-500">ক্লিক করুন অথবা ড্র্যাগ করে আনুন</p>
                    </div>
                </div>
                <div>
                    <label class="block text-sm text-gray-400 mb-1">গল্পটি লিখুন (ন্যূনতম ২৫০ শব্দ)</label>
                    <textarea rows="10" placeholder="আপনার ভয়ংকর গল্পটি এখানে শুরু করুন..." class="w-full bg-zinc-900 border border-zinc-800 rounded-lg p-3 focus:outline-none focus:border-red-600"></textarea>
                    <div class="text-right text-xs text-gray-500 mt-1">শব্দ সংখ্যা: ০</div>
                </div>
                <button class="w-full bg-red-700 hover:bg-red-600 text-white font-bold py-3 rounded-lg transition">পাবলিশ করুন</button>
            </div>
        </div>

        <!-- View: Monetization (Phase 13) -->
        <div id="view-monetization" class="view-section hidden">
            <h2 class="text-2xl font-bold mb-6 text-yellow-500">মনিটাইজেশন ড্যাশবোর্ড</h2>
            <div class="bg-zinc-900 p-6 rounded-xl border border-yellow-900/30 mb-6">
                <h3 class="font-bold mb-4">আপনার অগ্রগতি</h3>
                <div class="space-y-4">
                    <div>
                        <div class="flex justify-between text-sm mb-1">
                            <span>ফলোয়ার (২৫০ প্রয়োজন)</span>
                            <span>১২০/২৫০</span>
                        </div>
                        <div class="w-full bg-zinc-800 h-2 rounded-full overflow-hidden">
                            <div class="bg-yellow-600 h-full" style="width: 48%"></div>
                        </div>
                    </div>
                    <div>
                        <div class="flex justify-between text-sm mb-1">
                            <span>ভিউ (১০০০ প্রয়োজন)</span>
                            <span>৮৫০/১০০০</span>
                        </div>
                        <div class="w-full bg-zinc-800 h-2 rounded-full overflow-hidden">
                            <div class="bg-yellow-600 h-full" style="width: 85%"></div>
                        </div>
                    </div>
                </div>
                <button disabled class="w-full mt-6 bg-zinc-800 text-gray-500 py-3 rounded-lg cursor-not-allowed">আবেদন করুন (যোগ্য নন)</button>
            </div>
        </div>

        <!-- View: Admin Panel (Phase 5/14) -->
        <div id="view-admin" class="view-section hidden">
            <h2 class="text-2xl font-bold mb-6 text-blue-500">অ্যাডমিন প্যানেল</h2>
            <div class="bg-zinc-900 rounded-xl overflow-hidden border border-zinc-800">
                <div class="p-4 border-b border-zinc-800 bg-zinc-800/50 font-bold">পেন্ডিং স্টোরি (৩)</div>
                <div class="divide-y divide-zinc-800">
                    <div class="p-4 flex justify-between items-center">
                        <div>
                            <p class="font-medium">অন্ধকার গলির রহস্য</p>
                            <p class="text-xs text-gray-500">লিখেছেন: সাব্বির আহমেদ</p>
                        </div>
                        <div class="flex gap-2">
                            <button class="bg-green-700 hover:bg-green-600 p-2 rounded text-xs">Approve</button>
                            <button class="bg-red-700 hover:bg-red-600 p-2 rounded text-xs">Reject</button>
                        </div>
                    </div>
                </div>
            </div>
        </div>

    </main>

    <!-- Bottom Navigation (Mobile) -->
    <div class="fixed bottom-0 inset-x-0 bg-black border-t border-zinc-800 px-6 py-3 flex justify-between items-center z-40">
        <button onclick="showView('home')" class="flex flex-col items-center gap-1 text-red-600">
            <i class="fas fa-home"></i>
            <span class="text-[10px]">হোম</span>
        </button>
        <button onclick="showView('trending')" class="flex flex-col items-center gap-1 text-gray-500">
            <i class="fas fa-fire"></i>
            <span class="text-[10px]">ট্রেন্ডিং</span>
        </button>
        <button onclick="showView('create')" class="flex flex-col items-center justify-center bg-red-700 w-12 h-12 rounded-full -mt-10 border-4 border-black text-white shadow-lg">
            <i class="fas fa-plus"></i>
        </button>
        <button onclick="showView('notifications')" class="flex flex-col items-center gap-1 text-gray-500">
            <i class="fas fa-bell"></i>
            <span class="text-[10px]">নোটিফিকেশন</span>
        </button>
        <button onclick="showView('profile')" class="flex flex-col items-center gap-1 text-gray-500">
            <i class="fas fa-user"></i>
            <span class="text-[10px]">প্রোফাইল</span>
        </button>
    </div>

    <!-- Login Modal (Phase 1) -->
    <div id="login-modal" class="fixed inset-0 z-[100] flex items-center justify-center p-4 hidden">
        <div class="absolute inset-0 modal-overlay" onclick="toggleLoginModal()"></div>
        <div class="bg-zinc-900 border border-red-900/50 w-full max-w-sm rounded-2xl p-8 relative z-10">
            <div class="text-center mb-8">
                <h2 class="text-3xl font-bold text-red-600 mb-2">স্বাগতম</h2>
                <p class="text-gray-400 text-sm">হরোর এক্সপ্্লেইন-এ যোগ দিতে লগইন করুন</p>
            </div>
            <button class="w-full flex items-center justify-center gap-3 bg-white text-black font-bold py-3 rounded-xl hover:bg-gray-200 transition mb-4">
                <img src="https://www.gstatic.com/firebasejs/ui/2.0.0/images/auth/google.svg" class="w-5 h-5">
                Google দিয়ে লগইন করুন
            </button>
            <p class="text-[10px] text-gray-500 text-center">লগইন করার মাধ্যমে আপনি আমাদের শর্তাবলীতে রাজি হচ্ছেন।</p>
        </div>
    </div>

    <script>
        function toggleSidebar() {
            const sidebar = document.getElementById('sidebar');
            sidebar.classList.toggle('-translate-x-full');
        }

        function toggleLoginModal() {
            const modal = document.getElementById('login-modal');
            modal.classList.toggle('hidden');
        }

        function showView(viewId) {
            // Hide all views
            document.querySelectorAll('.view-section').forEach(view => {
                view.classList.add('hidden');
            });
            // Show selected view
            const target = document.getElementById('view-' + viewId);
            if(target) target.classList.remove('hidden');
            
            // Close sidebar if open
            document.getElementById('sidebar').classList.add('-translate-x-full');
            
            // Scroll to top
            window.scrollTo(0, 0);
        }

        // Show login on first load (Simulating Phase 1)
        // setTimeout(toggleLoginModal, 1000);

        // Placeholder for story opening
        function openStory() {
            alert('গল্পটি লোড হচ্ছে... (Phase 6 implementation)');
        }
    </script>
</body>
</html>

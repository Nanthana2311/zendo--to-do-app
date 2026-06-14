# zendo-to-do-app
<!DOCTYPE html>
<html lang="en" data-theme="default">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ZenDo - Elegant Task Manager</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/lucide@latest"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    colors: {
                        brand: {
                            study: '#3b82f6',
                            exercise: '#10b981',
                            food: '#f59e0b',
                            professional: '#8b5cf6',
                            personal: '#ec4899'
                        }
                    }
                }
            }
        }
    </script>
    <style>
        * { transition: background-color 0.3s ease, border-color 0.3s ease; }
        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: transparent; }
        ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 4px; }
        .dark ::-webkit-scrollbar-thumb { background: #475569; }

        [data-theme="light"] { --bg-main: #f8fafc; --bg-card: #ffffff; --text-main: #0f172a; }
        [data-theme="dark"] { --bg-main: #0f172a; --bg-card: #1e293b; --text-main: #f8fafc; }
        [data-theme="default"] { 
            @media (prefers-color-scheme: dark) { --bg-main: #0f172a; --bg-card: #1e293b; --text-main: #f8fafc; }
            @media (prefers-color-scheme: light) { --bg-main: #f8fafc; --bg-card: #ffffff; --text-main: #0f172a; }
        }
    </style>
</head>
<body class="bg-[var(--bg-main)] text-[var(--text-main)] font-sans antialiased min-h-screen">

    <div class="flex h-screen overflow-hidden">
        
        <aside class="w-64 bg-[var(--bg-card)] border-r border-slate-200 dark:border-slate-800 flex flex-col justify-between p-6">
            <div>
                <div class="flex items-center gap-3 mb-8">
                    <div class="p-2 bg-indigo-600 text-white rounded-xl shadow-lg shadow-indigo-500/30">
                        <i data-lucide="check-square" class="w-6 h-6"></i>
                    </div>
                    <span class="text-xl font-bold tracking-tight bg-gradient-to-r from-indigo-500 to-purple-600 bg-clip-text text-transparent">ZenDo</span>
                </div>
                
                <nav class="space-y-2">
                    <button onclick="switchPage('home')" id="nav-home" class="w-full flex items-center gap-3 px-4 py-3 rounded-xl bg-indigo-50 text-indigo-600 dark:bg-indigo-950/50 dark:text-indigo-400 font-medium transition-all">
                        <i data-lucide="home" class="w-5 h-5"></i> Dashboard & Home
                    </button>
                    <button onclick="switchPage('completion')" id="nav-completion" class="w-full flex items-center gap-3 px-4 py-3 rounded-xl text-slate-500 hover:bg-slate-100 dark:hover:bg-slate-800/60 font-medium transition-all">
                        <i data-lucide="pie-chart" class="w-5 h-5"></i> Completion Page
                    </button>
                    <button onclick="switchPage('settings')" id="nav-settings" class="w-full flex items-center gap-3 px-4 py-3 rounded-xl text-slate-500 hover:bg-slate-100 dark:hover:bg-slate-800/60 font-medium transition-all">
                        <i data-lucide="settings" class="w-5 h-5"></i> Settings
                    </button>
                </nav>
            </div>

            <div class="bg-slate-100 dark:bg-slate-800/50 p-4 rounded-xl text-xs text-slate-400 flex items-center gap-2">
                <i data-lucide="bell" class="w-4 h-4 text-indigo-500 animate-pulse"></i>
                <span>Reminders Active</span>
            </div>
        </aside>

        <main class="flex-1 overflow-y-auto p-8 lg:p-12 relative">
            
            <section id="page-home" class="space-y-8">
                <div class="flex flex-col md:flex-row md:items-center justify-between gap-4">
                    <div>
                        <h1 class="text-3xl font-extrabold tracking-tight">Your Workspace</h1>
                        <p class="text-slate-400 text-sm mt-1">Add tasks and mark how much you achieved today.</p>
                    </div>
                    <div class="bg-[var(--bg-card)] border border-slate-200 dark:border-slate-800 rounded-2xl p-4 flex items-center gap-6 shadow-sm">
                        <div class="relative flex items-center justify-center">
                            <svg class="w-16 h-16 transform -rotate-90">
                                <circle cx="32" cy="32" r="28" stroke="currentColor" stroke-width="6" class="text-slate-200 dark:text-slate-800" fill="transparent"/>
                                <circle cx="32" cy="32" r="28" stroke="currentColor" stroke-width="6" class="text-indigo-600 transition-all duration-500" fill="transparent" stroke-dasharray="175.92" id="progress-circle-dash" stroke-dashoffset="175.92"/>
                            </svg>
                            <span class="absolute text-sm font-bold" id="progress-text-dash">0%</span>
                        </div>
                        <div>
                            <div class="text-xs font-semibold uppercase tracking-wider text-slate-400">Total Progress Done</div>
                            <div class="text-xl font-bold mt-0.5" id="progress-count-dash">0 Tasks Total</div>
                        </div>
                    </div>
                </div>

                <div class="grid grid-cols-1 xl:grid-cols-3 gap-8 items-start">
                    <div class="bg-[var(--bg-card)] p-6 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm space-y-4">
                        <h2 class="text-lg font-bold flex items-center gap-2"><i data-lucide="plus-circle" class="w-5 h-5 text-indigo-500"></i> Create New Task</h2>
                        <form id="todo-form" class="space-y-4" onsubmit="addTask(event)">
                            <div>
                                <label class="block text-xs font-semibold text-slate-400 mb-1">TASK NAME</label>
                                <input type="text" id="task-title" required placeholder="e.g., Read for 1 hour" class="w-full px-4 py-2.5 rounded-xl border border-slate-200 dark:border-slate-700 bg-transparent focus:outline-none focus:ring-2 focus:ring-indigo-500">
                            </div>
                            <div class="grid grid-cols-2 gap-3">
                                <div>
                                    <label class="block text-xs font-semibold text-slate-400 mb-1">CATEGORY</label>
                                    <select id="task-category" class="w-full px-3 py-2.5 rounded-xl border border-slate-200 dark:border-slate-700 bg-[var(--bg-card)] text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
                                        <option value="study">📚 Study</option>
                                        <option value="exercise">💪 Exercise</option>
                                        <option value="food">🍳 Food</option>
                                        <option value="professional">💼 Professional</option>
                                        <option value="personal">👤 Personal</option>
                                    </select>
                                </div>
                                <div>
                                    <label class="block text-xs font-semibold text-slate-400 mb-1">TIME</label>
                                    <input type="time" id="task-time" required class="w-full px-3 py-2 rounded-xl border border-slate-200 dark:border-slate-700 bg-transparent text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
                                </div>
                            </div>
                            <button type="submit" class="w-full bg-indigo-600 hover:bg-indigo-700 text-white font-medium py-2.5 px-4 rounded-xl shadow-lg shadow-indigo-600/20 transition-all flex items-center justify-center gap-2 text-sm">
                                Add Task
                            </button>
                        </form>
                    </div>

                    <div class="xl:col-span-2 space-y-4">
                        <h2 class="text-lg font-bold flex items-center gap-2"><i data-lucide="list-todo" class="w-5 h-5 text-indigo-500"></i> Task List Queue</h2>
                        <div id="active-tasks-container" class="space-y-3 max-h-[500px] overflow-y-auto pr-2"></div>
                    </div>
                </div>
            </section>

            <section id="page-completion" class="hidden space-y-8">
                <div>
                    <h1 class="text-3xl font-extrabold tracking-tight">Task Completion Tracker</h1>
                    <p class="text-slate-400 text-sm mt-1">Review the completion percentage of your tracked tasks.</p>
                </div>

                <div class="bg-[var(--bg-card)] border border-slate-200 dark:border-slate-800 rounded-2xl p-6 shadow-sm">
                    <div class="overflow-x-auto">
                        <table class="w-full text-left border-collapse">
                            <thead>
                                <tr class="border-b border-slate-200 dark:border-slate-800 text-slate-400 text-xs font-semibold uppercase tracking-wider">
                                    <th class="pb-4">Task Name</th>
                                    <th class="pb-4">Category</th>
                                    <th class="pb-4">Status Level</th>
                                    <th class="pb-4 text-right">Completion Action Progress</th>
                                </tr>
                            </thead>
                            <tbody id="matrix-table-body" class="divide-y divide-slate-100 dark:divide-slate-800/60 text-sm"></tbody>
                        </table>
                    </div>
                </div>
            </section>

            <section id="page-settings" class="hidden space-y-8">
                <div>
                    <h1 class="text-3xl font-extrabold tracking-tight">App Settings</h1>
                    <p class="text-slate-400 text-sm mt-1">Customize your visual interface layout instantly.</p>
                </div>

                <div class="bg-[var(--bg-card)] border border-slate-200 dark:border-slate-800 rounded-2xl p-6 max-w-2xl shadow-sm space-y-6">
                    <div>
                        <h3 class="text-base font-bold mb-3 flex items-center gap-2"><i data-lucide="palette" class="w-4 h-4 text-indigo-500"></i> Theme Mode</h3>
                        <div class="grid grid-cols-3 gap-4">
                            <button onclick="setTheme('light')" id="theme-light" class="p-4 border rounded-xl flex flex-col items-center gap-2 hover:bg-slate-50 dark:hover:bg-slate-800 font-medium text-sm">
                                <i data-lucide="sun" class="w-5 h-5 text-amber-500"></i> Light Mode
                            </button>
                            <button onclick="setTheme('dark')" id="theme-dark" class="p-4 border rounded-xl flex flex-col items-center gap-2 hover:bg-slate-50 dark:hover:bg-slate-800 font-medium text-sm">
                                <i data-lucide="moon" class="w-5 h-5 text-indigo-400"></i> Dark Mode
                            </button>
                            <button onclick="setTheme('default')" id="theme-default" class="p-4 border rounded-xl flex flex-col items-center gap-2 hover:bg-slate-50 dark:hover:bg-slate-800 font-medium text-sm">
                                <i data-lucide="monitor" class="w-5 h-5 text-emerald-500"></i> System Default
                            </button>
                        </div>
                    </div>
                </div>
            </section>
        </main>
    </div>

    <div id="completion-modal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-sm hidden items-center justify-center p-4 z-50">
        <div class="bg-[var(--bg-card)] max-w-md w-full rounded-2xl p-6 border border-slate-200 dark:border-slate-800 shadow-2xl space-y-4 animate-in fade-in zoom-in duration-200">
            <h3 class="text-lg font-bold" id="modal-task-title">How much did you complete?</h3>
            <p class="text-slate-400 text-sm">Select the completion status for this task. 100% completed tasks will be deleted automatically.</p>
            
            <div class="grid grid-cols-1 gap-2">
                <button onclick="submitTaskCompletion(25)" class="w-full text-left p-3 rounded-xl border border-slate-200 dark:border-slate-700 hover:bg-emerald-50/20 flex items-center justify-between">
                    <div>
                        <div class="font-semibold text-sm">Low Progress (25% or less)</div>
                        <div class="text-xs text-slate-400">e.g., Covered just a small portion</div>
                    </div>
                    <span class="text-xs bg-emerald-100 dark:bg-emerald-950 px-2 py-1 rounded text-emerald-600 font-bold">Low</span>
                </button>
                <button onclick="submitTaskCompletion(50)" class="w-full text-left p-3 rounded-xl border border-slate-200 dark:border-slate-700 hover:bg-emerald-50/20 flex items-center justify-between">
                    <div>
                        <div class="font-semibold text-sm">Medium Progress (50%)</div>
                        <div class="text-xs text-slate-400">e.g., 30 mins out of a 1 hour target</div>
                    </div>
                    <span class="text-xs bg-amber-100 dark:bg-amber-950 px-2 py-1 rounded text-amber-600 font-bold">Medium</span>
                </button>
                <button onclick="submitTaskCompletion(100)" class="w-full text-left p-3 rounded-xl border border-indigo-200 dark:border-indigo-900 bg-indigo-50/10 hover:bg-indigo-50/30 flex items-center justify-between">
                    <div>
                        <div class="font-semibold text-sm">Fully Completed (100%)</div>
                        <div class="text-xs text-slate-400">Finishes everything & automatically removes task</div>
                    </div>
                    <span class="text-xs bg-indigo-600 px-2 py-1 rounded text-white font-bold">High</span>
                </button>
            </div>
            <div class="flex justify-end pt-2">
                <button onclick="closeCompletionModal()" class="text-xs font-semibold text-slate-400 hover:text-slate-600 px-4 py-2">Cancel</button>
            </div>
        </div>
    </div>

    <div id="toast" class="fixed bottom-6 right-6 transform translate-y-20 opacity-0 bg-slate-900 text-white text-sm font-medium px-5 py-3 rounded-xl shadow-2xl flex items-center gap-3 transition-all duration-300 z-50">
        <i data-lucide="bell" class="w-4 h-4 text-amber-400"></i>
        <span id="toast-message">Task alert trigger!</span>
    </div>

    <script>
        let state = {
            tasks: JSON.parse(localStorage.getItem('zendo_tasks_v3')) || [],
            theme: localStorage.getItem('zendo_theme') || 'default'
        };

        let currentModalTaskId = null;

        document.addEventListener('DOMContentLoaded', () => {
            applyThemeUI(state.theme);
            render();
            setInterval(checkReminders, 10000); // Check tasks against current time every 10 seconds
        });

        function saveState() {
            localStorage.setItem('zendo_tasks_v3', JSON.stringify(state.tasks));
        }

        function addTask(e) {
            e.preventDefault();
            const title = document.getElementById('task-title').value.trim();
            const category = document.getElementById('task-category').value;
            const time = document.getElementById('task-time').value;

            const newTask = {
                id: Date.now().toString(),
                title,
                category,
                time,
                percentage: 0, 
                priority: 'None', 
                completed: false,
                reminded: false
            };

            state.tasks.push(newTask);
            saveState();
            render();
            document.getElementById('todo-form').reset();
            showToast(`Task added safely.`);
        }

        function openCompletionModal(id) {
            const task = state.tasks.find(t => t.id === id);
            if(!task) return;
            
            if(task.completed) {
                // If clicked while already checked, reset its state back to incomplete
                task.completed = false;
                task.percentage = 0;
                task.priority = 'None';
                saveState();
                render();
            } else {
                // Otherwise, open the modal to record progress values
                currentModalTaskId = id;
                document.getElementById('modal-task-title').innerText = `Log Progress: "${task.title}"`;
                document.getElementById('completion-modal').style.display = 'flex';
            }
        }

        function closeCompletionModal() {
            document.getElementById('completion-modal').style.display = 'none';
            currentModalTaskId = null;
            render(); // Re-render to clear the checkbox visually if the modal was closed out
        }

        function submitTaskCompletion(percent) {
            if(!currentModalTaskId) return;
            const taskIndex = state.tasks.findIndex(t => t.id === currentModalTaskId);
            if(taskIndex === -1) return;

            const task = state.tasks[taskIndex];
            task.percentage = percent;
            task.completed = true;

            if (percent === 100) {
                task.priority = 'High';
                showToast(`"${task.title}" complete (100%) and automatically removed.`);
                state.tasks.splice(taskIndex, 1); // Delete completely if finished
            } else if (percent === 50) {
                task.priority = 'Medium';
                showToast(`Saved progress: Medium (50%)`);
            } else {
                task.priority = 'Low';
                showToast(`Saved progress: Low (25%)`);
            }

            closeCompletionModal();
            saveState();
            render();
        }

        function checkReminders() {
            const now = new Date();
            const currentTimeStr = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;
            
            state.tasks.forEach(task => {
                if(task.time === currentTimeStr && !task.reminded && !task.completed) {
                    task.reminded = true;
                    showToast(`⏰ Reminder: [${task.category.toUpperCase()}] ${task.title}`);
                    saveState();
                }
            });
        }

        function render() {
            // Dashboard Circular Ring Math 
            const total = state.tasks.length;
            let totalPercentageSum = 0;
            state.tasks.forEach(t => { if(t.completed) totalPercentageSum += t.percentage; });
            const cumulativeProgress = total > 0 ? Math.min(Math.round(totalPercentageSum / total), 100) : 0;

            document.getElementById('progress-count-dash').innerText = `${state.tasks.filter(t=>t.completed).length} / ${total} Tasks Tracked`;
            document.getElementById('progress-text-dash').innerText = `${cumulativeProgress}%`;
            
            const circle = document.getElementById('progress-circle-dash');
            const circumference = 2 * Math.PI * 28;
            circle.style.strokeDashoffset = circumference - (cumulativeProgress / 100) * circumference;

            // Render Queue UI List
            const container = document.getElementById('active-tasks-container');
            container.innerHTML = '';

            if(total === 0) {
                container.innerHTML = `
                    <div class="text-center py-12 border-2 border-dashed border-slate-200 dark:border-slate-800 rounded-2xl text-slate-400">
                        <i data-lucide="inbox" class="w-10 h-10 mx-auto mb-2 stroke-1"></i>
                        <p class="text-sm">No tasks pending. Time to take a break!</p>
                    </div>`;
            } else {
                state.tasks.forEach(task => {
                    const badgeColor = getCategoryColor(task.category);
                    let pillStyle = "bg-slate-100 text-slate-500 dark:bg-slate-800";
                    if(task.priority === 'Medium') pillStyle = "bg-amber-100 text-amber-700 dark:bg-amber-950 dark:text-amber-400";
                    if(task.priority === 'Low') pillStyle = "bg-emerald-100 text-emerald-700 dark:bg-emerald-950 dark:text-emerald-400";

                    container.insertAdjacentHTML('beforeend', `
                        <div class="group flex items-center justify-between p-4 rounded-xl bg-[var(--bg-card)] border ${task.completed ? 'border-amber-200 bg-amber-50/5' : 'border-slate-200 dark:border-slate-800'} shadow-sm">
                            <div class="flex items-center gap-4 flex-1 min-w-0">
                                <label class="relative flex items-center cursor-pointer">
                                    <input type="checkbox" ${task.completed ? 'checked' : ''} onchange="openCompletionModal('${task.id}')" class="peer sr-only">
                                    <div class="w-6 h-6 border-2 border-slate-300 dark:border-slate-600 rounded-lg flex items-center justify-center peer-checked:bg-indigo-600 peer-checked:border-indigo-600 transition-all">
                                        <i data-lucide="check" class="w-4 h-4 text-white opacity-0 peer-checked:opacity-100 transition-opacity"></i>
                                    </div>
                                </label>
                                <div class="min-w-0 flex-1">
                                    <p class="text-sm font-semibold truncate ${task.completed ? 'text-slate-400 line-through' : ''}">${task.title}</p>
                                    <div class="flex items-center gap-2 mt-1 flex-wrap text-xs">
                                        <span class="text-[10px] uppercase font-bold tracking-wider px-2 py-0.5 rounded text-white" style="background-color: ${badgeColor}">${task.category}</span>
                                        <span class="text-slate-400 flex items-center gap-1"><i data-lucide="clock" class="w-3 h-3"></i> ${task.time}</span>
                                        ${task.completed ? `<span class="text-[10px] font-bold px-2 py-0.5 rounded ${pillStyle}">${task.priority} (${task.percentage}%)</span>` : ''}
                                    </div>
                                </div>
                            </div>
                            <button onclick="deleteTask('${task.id}')" class="text-slate-400 hover:text-red-500 p-1.5 rounded-lg transition-all"><i data-lucide="trash-2" class="w-4 h-4"></i></button>
                        </div>
                    `);
                });
            }

            // Render Dedicated Completion Page Matrix
            const tableBody = document.getElementById('matrix-table-body');
            tableBody.innerHTML = '';
            if(state.tasks.length === 0) {
                tableBody.innerHTML = `<tr><td colspan="4" class="text-center py-8 text-slate-400 text-sm">No recorded data in progress tracking views.</td></tr>`;
            } else {
                state.tasks.forEach(task => {
                    tableBody.insertAdjacentHTML('beforeend', `
                        <tr class="border-b border-slate-100 dark:border-slate-800/40">
                            <td class="py-4 font-semibold">${task.title}</td>
                            <td class="py-4"><span class="text-xs uppercase font-bold px-2 py-0.5 rounded text-white" style="background-color: ${getCategoryColor(task.category)}">${task.category}</span></td>
                            <td class="py-4"><span class="font-medium text-xs">${task.completed ? task.priority : 'Pending Action'}</span></td>
                            <td class="py-4 text-right">
                                <div class="flex items-center justify-end gap-3">
                                    <span class="text-xs font-bold text-slate-500">${task.percentage}%</span>
                                    <div class="w-24 bg-slate-200 dark:bg-slate-800 h-2 rounded-full overflow-hidden">
                                        <div class="h-full bg-indigo-600 transition-all duration-300" style="width: ${task.percentage}%"></div>
                                    </div>
                                </div>
                            </td>
                        </tr>
                    `);
                });
            }
            lucide.createIcons();
        }

        function deleteTask(id) {
            state.tasks = state.tasks.filter(t => t.id !== id);
            saveState();
            render();
            showToast("Task discarded.");
        }

        function getCategoryColor(cat) {
            const colors = { study: '#3b82f6', exercise: '#10b981', food: '#f59e0b', professional: '#8b5cf6', personal: '#ec4899' };
            return colors[cat] || '#64748b';
        }

        function switchPage(pageId) {
            ['home', 'completion', 'settings'].forEach(p => {
                document.getElementById(`page-${p}`).classList.add('hidden');
                document.getElementById(`nav-${p}`).className = "w-full flex items-center gap-3 px-4 py-3 rounded-xl text-slate-500 hover:bg-slate-100 dark:hover:bg-slate-800/60 font-medium transition-all";
            });
            document.getElementById(`page-${pageId}`).classList.remove('hidden');
            document.getElementById(`nav-${pageId}`).className = "w-full flex items-center gap-3 px-4 py-3 rounded-xl bg-indigo-50 text-indigo-600 dark:bg-indigo-950/50 dark:text-indigo-400 font-medium transition-all";
        }

        function setTheme(mode) {
            state.theme = mode;
            localStorage.setItem('zendo_theme', mode);
            applyThemeUI(mode);
        }

        function applyThemeUI(mode) {
            const htmlEl = document.documentElement;
            htmlEl.setAttribute('data-theme', mode);
            if (mode === 'dark' || (mode === 'default' && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
                htmlEl.classList.add('dark');
            } else {
                htmlEl.classList.remove('dark');
            }
            ['light', 'dark', 'default'].forEach(m => {
                const btn = document.getElementById(`theme-${m}`);
                if(btn) btn.className = m === mode ? "p-4 border-2 border-indigo-500 bg-indigo-50/20 rounded-xl flex flex-col items-center gap-2 font-semibold text-sm" : "p-4 border border-slate-200 dark:border-slate-800 rounded-xl flex flex-col items-center gap-2 hover:bg-slate-50 dark:hover:bg-slate-800 font-medium text-sm";
            });
        }

        function showToast(msg) {
            const toast = document.getElementById('toast');
            document.getElementById('toast-message').innerText = msg;
            toast.className = "fixed bottom-6 right-6 transform translate-y-0 opacity-100 bg-slate-900 text-white text-sm font-medium px-5 py-3 rounded-xl shadow-2xl flex items-center gap-3 transition-all duration-300 z-50";
            setTimeout(() => {
                toast.className = "fixed bottom-6 right-6 transform translate-y-20 opacity-0 bg-slate-900 text-white text-sm font-medium px-5 py-3 rounded-xl shadow-2xl flex items-center gap-3 transition-all duration-300 z-50";
            }, 4000);
        }
    </script>
</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Journal Entry Practice Worksheet</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background-color: #f1f5f9; /* Subtle desk gray */
            color: #1e293b;
        }
        /* Crisp document paper shadow */
        .paper-sheet {
            box-shadow: 0 4px 24px -4px rgba(15, 23, 42, 0.08), 0 1px 3px rgba(15, 23, 42, 0.05);
        }
        /* Smooth transitions for validation states */
        .worksheet-row {
            transition: background-color 0.2s ease, border-color 0.2s ease;
        }
        .field-input {
            transition: border-color 0.15s ease, background-color 0.15s ease, box-shadow 0.15s ease;
        }
        /* Print styles for A4 worksheet feel */
        @media print {
            body { background-color: #ffffff; }
            .no-print { display: none !important; }
            .paper-sheet { box-shadow: none; border: none; }
        }
    </style>
</head>
<body class="min-h-screen py-4 px-2 sm:py-8 sm:px-6">

    <!-- Main A4-Style Document Container -->
    <main class="max-w-6xl mx-auto bg-white paper-sheet rounded-2xl border border-slate-200 overflow-hidden">
        
        <!-- Document Header -->
        <header class="border-b border-slate-200 bg-slate-50/70 px-4 py-5 sm:px-8 sm:py-6">
            <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-4">
                <div>
                    <div class="flex items-center gap-2 text-xs font-semibold uppercase tracking-wider text-indigo-600 mb-1">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"></path>
                        </svg>
                        <span>Accounting Practice Sheet</span>
                    </div>
                    <h1 class="text-2xl sm:text-3xl font-bold text-slate-900 tracking-tight">
                        Journal Entry Practice Worksheet
                    </h1>
                    <p class="text-sm text-slate-500 mt-1">
                        Fill in the Debit Account, Credit Account, and Amount (₹) for each transaction. Answers are checked automatically.
                    </p>
                </div>

                <!-- Live Scoreboard & Controls -->
                <div class="flex flex-wrap items-center gap-3 no-print">
                    <!-- Score Counter -->
                    <div class="flex items-center gap-3 bg-white border border-slate-200 rounded-xl px-4 py-2.5 shadow-sm">
                        <div class="text-center">
                            <div class="text-[11px] font-medium uppercase tracking-wide text-slate-400">Completed</div>
                            <div class="text-base font-bold text-slate-800">
                                <span id="completed-count">0</span> / <span id="total-count">30</span>
                            </div>
                        </div>
                        <div class="h-7 w-px bg-slate-200"></div>
                        <div class="text-center">
                            <div class="text-[11px] font-medium uppercase tracking-wide text-emerald-600">Correct</div>
                            <div class="text-base font-bold text-emerald-600" id="correct-count">0</div>
                        </div>
                    </div>

                    <!-- Reset All Button -->
                    <button id="reset-btn" type="button"
                        class="inline-flex items-center gap-1.5 px-4 py-2.5 text-sm font-medium text-slate-700 bg-white border border-slate-300 rounded-xl hover:bg-slate-50 hover:text-rose-600 hover:border-rose-300 active:scale-[0.98] transition cursor-pointer">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"></path>
                        </svg>
                        Reset All
                    </button>
                </div>
            </div>

            <!-- Secondary Toolbar: Filter Pills + Auto-fill Suggestions Toggle -->
            <div class="mt-5 pt-4 border-t border-slate-200/80 flex flex-col md:flex-row md:items-center md:justify-between gap-4 no-print">
                <!-- Category Filter Pills -->
                <div id="filter-container" class="flex flex-wrap gap-2" role="tablist" aria-label="Filter transactions by category">
                    <!-- Populated by JS -->
                </div>

                <!-- Auto-fill Suggestions Toggle -->
                <label class="inline-flex items-center gap-2.5 cursor-pointer select-none self-start md:self-auto bg-white border border-slate-200 rounded-xl px-3.5 py-2 shadow-sm">
                    <span class="text-xs sm:text-sm font-medium text-slate-700">Account Suggestions:</span>
                    <div class="relative inline-flex items-center">
                        <input type="checkbox" id="suggestions-toggle" class="sr-only peer">
                        <div class="w-9 h-5 bg-slate-200 peer-focus:outline-none peer-focus:ring-2 peer-focus:ring-indigo-300 rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-slate-300 after:border after:rounded-full after:h-4 after:w-4 after:transition-all peer-checked:bg-indigo-600"></div>
                    </div>
                    <span id="suggestions-status" class="text-xs font-semibold text-slate-400 w-6">OFF</span>
                </label>
            </div>
        </header>

        <!-- Datalist for Account Name Suggestions (attached only when toggle is ON) -->
        <datalist id="account-suggestions-list"></datalist>

        <!-- Worksheet Table Header (Desktop) -->
        <div class="hidden md:grid md:grid-cols-12 gap-3 bg-slate-100/90 border-b border-slate-200 px-6 py-3 text-xs font-bold uppercase tracking-wider text-slate-600">
            <div class="col-span-1 text-center">No.</div>
            <div class="col-span-3">Transaction (Question)</div>
            <div class="col-span-2">Debit Account (Dr.)</div>
            <div class="col-span-2">Credit Account (Cr.)</div>
            <div class="col-span-2">Amount (₹)</div>
            <div class="col-span-2 text-center">Result</div>
        </div>

        <!-- Worksheet Rows Container -->
        <div id="worksheet-body" class="divide-y divide-slate-200">
            <!-- Rows dynamically generated by JavaScript -->
        </div>

        <!-- Footer -->
        <footer class="bg-slate-50 border-t border-slate-200 px-4 py-4 sm:px-8 text-center text-xs text-slate-500">
            Tip: You don't need to type "A/c", "To", or commas in amounts — e.g., typing <span class="font-semibold text-slate-700">Cash</span>, <span class="font-semibold text-slate-700">Capital</span>, and <span class="font-semibold text-slate-700">100000</span> works automatically.
        </footer>
    </main>

    <!-- Custom Reset Confirmation Modal (No browser confirm()) -->
    <div id="reset-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/40 backdrop-blur-xs p-4">
        <div class="bg-white rounded-2xl shadow-xl border border-slate-200 max-w-sm w-full p-6">
            <h2 class="text-lg font-bold text-slate-900">Reset Worksheet?</h2>
            <p class="text-sm text-slate-600 mt-1.5">
                This will clear all your entered answers and reset your score to zero.
            </p>
            <div class="mt-5 flex items-center justify-end gap-2.5">
                <button id="cancel-reset-btn" type="button"
                    class="px-4 py-2 text-sm font-medium text-slate-700 bg-slate-100 hover:bg-slate-200 rounded-xl transition cursor-pointer">
                    Cancel
                </button>
                <button id="confirm-reset-btn" type="button"
                    class="px-4 py-2 text-sm font-medium text-white bg-rose-600 hover:bg-rose-700 rounded-xl transition cursor-pointer">
                    Yes, Reset All
                </button>
            </div>
        </div>
    </div>

    <script>
        // --- 1. QUESTIONS DATASET (30 Exam-Important Journal Entries) ---
        const QUESTIONS = [
            // Basic & Banking
            {
                id: 1,
                category: "Basic & Banking",
                question: "Started business with cash ₹1,00,000",
                debit: ["cash"],
                credit: ["capital"],
                amount: 100000,
                displayDr: "Cash A/c",
                displayCr: "Capital A/c",
                displayAmt: "1,00,000"
            },
            {
                id: 2,
                category: "Basic & Banking",
                question: "Deposited cash into bank ₹25,000",
                debit: ["bank"],
                credit: ["cash"],
                amount: 25000,
                displayDr: "Bank A/c",
                displayCr: "Cash A/c",
                displayAmt: "25,000"
            },
            {
                id: 3,
                category: "Basic & Banking",
                question: "Withdrew cash from bank for office use ₹10,000",
                debit: ["cash"],
                credit: ["bank"],
                amount: 10000,
                displayDr: "Cash A/c",
                displayCr: "Bank A/c",
                displayAmt: "10,000"
            },
            {
                id: 10,
                category: "Basic & Banking",
                question: "Purchased furniture for cash ₹40,000",
                debit: ["furniture"],
                credit: ["cash"],
                amount: 40000,
                displayDr: "Furniture A/c",
                displayCr: "Cash A/c",
                displayAmt: "40,000"
            },
            {
                id: 19,
                category: "Basic & Banking",
                question: "Received cash from Meera ₹10,000",
                debit: ["cash"],
                credit: ["meera"],
                amount: 10000,
                displayDr: "Cash A/c",
                displayCr: "Meera's A/c",
                displayAmt: "10,000"
            },
            {
                id: 20,
                category: "Basic & Banking",
                question: "Paid cash to Arun ₹15,000",
                debit: ["arun"],
                credit: ["cash"],
                amount: 15000,
                displayDr: "Arun's A/c",
                displayCr: "Cash A/c",
                displayAmt: "15,000"
            },

            // Purchases & Sales
            {
                id: 4,
                category: "Purchases & Sales",
                question: "Purchased goods for cash ₹15,000",
                debit: ["purchases", "purchase"],
                credit: ["cash"],
                amount: 15000,
                displayDr: "Purchases A/c",
                displayCr: "Cash A/c",
                displayAmt: "15,000"
            },
            {
                id: 5,
                category: "Purchases & Sales",
                question: "Purchased goods on credit from Arun ₹20,000",
                debit: ["purchases", "purchase"],
                credit: ["arun"],
                amount: 20000,
                displayDr: "Purchases A/c",
                displayCr: "Arun's A/c",
                displayAmt: "20,000"
            },
            {
                id: 6,
                category: "Purchases & Sales",
                question: "Sold goods for cash ₹30,000",
                debit: ["cash"],
                credit: ["sales", "sale"],
                amount: 30000,
                displayDr: "Cash A/c",
                displayCr: "Sales A/c",
                displayAmt: "30,000"
            },
            {
                id: 7,
                category: "Purchases & Sales",
                question: "Sold goods on credit to Meera ₹18,000",
                debit: ["meera"],
                credit: ["sales", "sale"],
                amount: 18000,
                displayDr: "Meera's A/c",
                displayCr: "Sales A/c",
                displayAmt: "18,000"
            },
            {
                id: 8,
                category: "Purchases & Sales",
                question: "Returned goods to Arun (Purchase Return) ₹2,000",
                debit: ["arun"],
                credit: ["purchase returns", "purchase return", "purchases return", "purchases returns", "return outwards", "returns outward", "return outward", "returns outwards"],
                amount: 2000,
                displayDr: "Arun's A/c",
                displayCr: "Purchase Returns A/c",
                displayAmt: "2,000"
            },
            {
                id: 9,
                category: "Purchases & Sales",
                question: "Meera returned goods to us (Sales Return) ₹1,500",
                debit: ["sales returns", "sales return", "sale return", "sale returns", "return inwards", "returns inward", "return inward", "returns inwards"],
                credit: ["meera"],
                amount: 1500,
                displayDr: "Sales Returns A/c",
                displayCr: "Meera's A/c",
                displayAmt: "1,500"
            },

            // Expenses & Incomes
            {
                id: 11,
                category: "Expenses & Incomes",
                question: "Paid telephone expenses ₹1,200",
                debit: ["telephone expenses", "telephone expense", "telephone exp", "telephone charges", "telephone"],
                credit: ["cash"],
                amount: 1200,
                displayDr: "Telephone Expenses A/c",
                displayCr: "Cash A/c",
                displayAmt: "1,200"
            },
            {
                id: 12,
                category: "Expenses & Incomes",
                question: "Paid salary ₹15,000 to Kiran",
                debit: ["salary", "salaries", "salary paid", "salaries paid"],
                credit: ["cash"],
                amount: 15000,
                displayDr: "Salary A/c",
                displayCr: "Cash A/c",
                displayAmt: "15,000"
            },
            {
                id: 13,
                category: "Expenses & Incomes",
                question: "Paid rent by cheque ₹8,000",
                debit: ["rent", "rent paid", "rent expense", "rent expenses"],
                credit: ["bank"],
                amount: 8000,
                displayDr: "Rent A/c",
                displayCr: "Bank A/c",
                displayAmt: "8,000"
            },
            {
                id: 14,
                category: "Expenses & Incomes",
                question: "Paid electricity charges ₹2,500",
                debit: ["electricity charges", "electricity charge", "electricity expenses", "electricity expense", "electricity exp", "electricity"],
                credit: ["cash"],
                amount: 2500,
                displayDr: "Electricity Charges A/c",
                displayCr: "Cash A/c",
                displayAmt: "2,500"
            },
            {
                id: 15,
                category: "Expenses & Incomes",
                question: "Paid wages ₹3,500",
                debit: ["wages", "wage", "wages paid"],
                credit: ["cash"],
                amount: 3500,
                displayDr: "Wages A/c",
                displayCr: "Cash A/c",
                displayAmt: "3,500"
            },
            {
                id: 16,
                category: "Expenses & Incomes",
                question: "Paid commission ₹2,000",
                debit: ["commission paid", "commission", "commission expense", "commission expenses"],
                credit: ["cash"],
                amount: 2000,
                displayDr: "Commission Paid A/c",
                displayCr: "Cash A/c",
                displayAmt: "2,000"
            },
            {
                id: 17,
                category: "Expenses & Incomes",
                question: "Received commission ₹3,000",
                debit: ["cash"],
                credit: ["commission received", "commission", "commission income"],
                amount: 3000,
                displayDr: "Cash A/c",
                displayCr: "Commission Received A/c",
                displayAmt: "3,000"
            },
            {
                id: 18,
                category: "Expenses & Incomes",
                question: "Received interest ₹4,000",
                debit: ["cash"],
                credit: ["interest received", "interest", "interest income"],
                amount: 4000,
                displayDr: "Cash A/c",
                displayCr: "Interest Received A/c",
                displayAmt: "4,000"
            },

            // Discounts & Special
            {
                id: 21,
                category: "Discounts & Special",
                question: "Bought goods of list price ₹20,000 at 10% trade discount for cash",
                debit: ["purchases", "purchase"],
                credit: ["cash"],
                amount: 18000,
                displayDr: "Purchases A/c",
                displayCr: "Cash A/c",
                displayAmt: "18,000"
            },
            {
                id: 22,
                category: "Discounts & Special",
                question: "Withdrew cash for personal use ₹5,000",
                debit: ["drawings", "drawing"],
                credit: ["cash"],
                amount: 5000,
                displayDr: "Drawings A/c",
                displayCr: "Cash A/c",
                displayAmt: "5,000"
            },
            {
                id: 23,
                category: "Discounts & Special",
                question: "Withdrew goods for personal use ₹3,000",
                debit: ["drawings", "drawing"],
                credit: ["purchases", "purchase"],
                amount: 3000,
                displayDr: "Drawings A/c",
                displayCr: "Purchases A/c",
                displayAmt: "3,000"
            },
            {
                id: 24,
                category: "Discounts & Special",
                question: "Goods given as charity ₹1,000",
                debit: ["charity", "donations", "donation"],
                credit: ["purchases", "purchase"],
                amount: 1000,
                displayDr: "Charity A/c",
                displayCr: "Purchases A/c",
                displayAmt: "1,000"
            },
            {
                id: 25,
                category: "Discounts & Special",
                question: "Goods lost by fire ₹4,000",
                debit: ["loss by fire", "fire loss", "loss due to fire"],
                credit: ["purchases", "purchase"],
                amount: 4000,
                displayDr: "Loss by Fire A/c",
                displayCr: "Purchases A/c",
                displayAmt: "4,000"
            },
            {
                id: 26,
                category: "Discounts & Special",
                question: "Bad debts written off from Ravi ₹2,000",
                debit: ["bad debts", "bad debt"],
                credit: ["ravi"],
                amount: 2000,
                displayDr: "Bad Debts A/c",
                displayCr: "Ravi's A/c",
                displayAmt: "2,000"
            },

            // Adjustments
            {
                id: 27,
                category: "Adjustments",
                question: "Depreciation charged on machinery ₹5,000",
                debit: ["depreciation", "depreciation on machinery"],
                credit: ["machinery", "machine"],
                amount: 5000,
                displayDr: "Depreciation A/c",
                displayCr: "Machinery A/c",
                displayAmt: "5,000"
            },
            {
                id: 28,
                category: "Adjustments",
                question: "Outstanding salary (due but unpaid) ₹6,000",
                debit: ["salary", "salaries"],
                credit: ["outstanding salary", "salary outstanding", "outstanding salaries", "salaries outstanding"],
                amount: 6000,
                displayDr: "Salary A/c",
                displayCr: "Outstanding Salary A/c",
                displayAmt: "6,000"
            },
            {
                id: 29,
                category: "Adjustments",
                question: "Prepaid insurance (paid in advance) ₹2,000",
                debit: ["prepaid insurance", "insurance prepaid", "unexpired insurance"],
                credit: ["insurance", "insurance expense", "insurance expenses"],
                amount: 2000,
                displayDr: "Prepaid Insurance A/c",
                displayCr: "Insurance A/c",
                displayAmt: "2,000"
            },
            {
                id: 30,
                category: "Adjustments",
                question: "Interest on capital ₹3,000",
                debit: ["interest on capital"],
                credit: ["capital"],
                amount: 3000,
                displayDr: "Interest on Capital A/c",
                displayCr: "Capital A/c",
                displayAmt: "3,000"
            }
        ];

        // Sort questions by their original ID (1 to 30)
        QUESTIONS.sort((a, b) => a.id - b.id);

        // Common account names for optional auto-fill suggestions
        const ACCOUNT_SUGGESTIONS = [
            "Cash", "Bank", "Capital", "Purchases", "Sales",
            "Purchase Returns", "Sales Returns", "Furniture", "Machinery",
            "Arun", "Meera", "Ravi", "Telephone Expenses", "Salary", "Rent",
            "Electricity Charges", "Wages", "Commission Paid", "Commission Received",
            "Interest Received", "Drawings", "Charity", "Loss by Fire", "Bad Debts",
            "Depreciation", "Outstanding Salary", "Prepaid Insurance", "Insurance",
            "Interest on Capital"
        ];

        const CATEGORIES = [
            "All",
            "Basic & Banking",
            "Purchases & Sales",
            "Expenses & Incomes",
            "Discounts & Special",
            "Adjustments"
        ];

        // --- 2. APPLICATION STATE ---
        let activeCategory = "All";
        let suggestionsEnabled = false;
        // Store user inputs & validation status per question ID
        const userState = {};
        QUESTIONS.forEach(q => {
            userState[q.id] = {
                dr: "",
                cr: "",
                amt: "",
                status: "empty", // 'empty' | 'correct' | 'incorrect'
                cue: "",
                drError: false,
                crError: false,
                amtError: false,
                showAnswer: false
            };
        });

        // --- 3. SMART NORMALIZATION & MATCHING ---
        function normalizeAccountName(input) {
            if (!input) return "";
            let s = input.toLowerCase().trim();
            // Remove leading "to "
            s = s.replace(/^to\s+/i, "");
            // Remove possessive "'s" or "’s"
            s = s.replace(/['’]s\b/g, "");
            // Remove dots/periods
            s = s.replace(/\./g, " ");
            // Remove common accounting suffixes/tokens: a/c, ac, account, dr, cr
            s = s.replace(/\b(a\/c|ac|account|accounts|dr|cr)\b/gi, "");
            // Collapse multiple spaces
            s = s.replace(/\s+/g, " ").trim();
            return s;
        }

        function normalizeAmount(input) {
            if (!input) return NaN;
            // Strip ₹, Rs, commas, spaces
            const cleaned = String(input).replace(/[₹,\s]/g, "").replace(/^rs\.?/i, "").trim();
            if (!cleaned) return NaN;
            const num = Number(cleaned);
            return isNaN(num) ? NaN : num;
        }

        function validateRow(qId, isBlur = false) {
            const q = QUESTIONS.find(item => item.id === qId);
            const st = userState[qId];

            const drFilled = st.dr.trim().length > 0;
            const crFilled = st.cr.trim().length > 0;
            const amtFilled = st.amt.trim().length > 0;

            // If completely empty, reset status
            if (!drFilled && !crFilled && !amtFilled) {
                st.status = "empty";
                st.cue = "";
                st.drError = false;
                st.crError = false;
                st.amtError = false;
                updateRowUI(qId);
                updateScoreboard();
                return;
            }

            const normDr = normalizeAccountName(st.dr);
            const normCr = normalizeAccountName(st.cr);
            const normAmt = normalizeAmount(st.amt);

            const isDrOk = q.debit.includes(normDr);
            const isCrOk = q.credit.includes(normCr);
            const isAmtOk = normAmt === q.amount;

            // If all 3 are correct -> immediately mark Correct!
            if (isDrOk && isCrOk && isAmtOk) {
                st.status = "correct";
                st.cue = "";
                st.drError = false;
                st.crError = false;
                st.amtError = false;
                updateRowUI(qId);
                updateScoreboard();
                return;
            }

            // Show errors if all 3 fields are filled, OR on blur after typing
            const allFilled = drFilled && crFilled && amtFilled;
            if (allFilled || isBlur) {
                st.status = "incorrect";
                st.drError = drFilled ? !isDrOk : allFilled;
                st.crError = crFilled ? !isCrOk : allFilled;
                st.amtError = amtFilled ? !isAmtOk : allFilled;

                // Build concise helpful cue without spoiling the answer
                const cues = [];
                if (st.drError) cues.push("Debit A/c");
                if (st.crError) cues.push("Credit A/c");
                if (st.amtError) cues.push("Amount");

                if (cues.length > 0) {
                    st.cue = "Check " + cues.join(", ");
                } else {
                    // User blurred after filling 1 or 2 correct fields, still needs remaining fields
                    st.status = "empty";
                    st.cue = "";
                }
            } else {
                // Still typing and not all fields filled yet
                st.status = "empty";
                st.cue = "";
                st.drError = false;
                st.crError = false;
                st.amtError = false;
            }

            updateRowUI(qId);
            updateScoreboard();
        }

        // --- 4. UI RENDERING ---
        function populateDatalist() {
            const datalist = document.getElementById("account-suggestions-list");
            datalist.innerHTML = ACCOUNT_SUGGESTIONS
                .map(name => `<option value="${name}"></option>`)
                .join("");
        }

        function renderFilters() {
            const container = document.getElementById("filter-container");
            container.innerHTML = "";

            CATEGORIES.forEach(cat => {
                const count = cat === "All"
                    ? QUESTIONS.length
                    : QUESTIONS.filter(q => q.category === cat).length;

                const isActive = activeCategory === cat;
                const btn = document.createElement("button");
                btn.type = "button";
                btn.className = isActive
                    ? "px-3.5 py-1.5 rounded-full text-xs sm:text-sm font-semibold bg-indigo-600 text-white shadow-sm transition cursor-pointer"
                    : "px-3.5 py-1.5 rounded-full text-xs sm:text-sm font-medium bg-white text-slate-600 border border-slate-200 hover:bg-slate-50 hover:text-slate-900 transition cursor-pointer";
                btn.textContent = `${cat} (${count})`;
                btn.addEventListener("click", () => {
                    activeCategory = cat;
                    renderFilters();
                    renderWorksheet();
                });
                container.appendChild(btn);
            });
        }

        function renderWorksheet() {
            const body = document.getElementById("worksheet-body");
            body.innerHTML = "";

            const filtered = activeCategory === "All"
                ? QUESTIONS
                : QUESTIONS.filter(q => q.category === activeCategory);

            filtered.forEach(q => {
                const st = userState[q.id];
                const listAttr = suggestionsEnabled ? 'list="account-suggestions-list"' : '';

                const row = document.createElement("div");
                row.id = `row-${q.id}`;
                row.className = "worksheet-row p-4 sm:px-6 sm:py-4 md:grid md:grid-cols-12 md:gap-3 md:items-center";

                row.innerHTML = `
                    <!-- Number & Mobile Header -->
                    <div class="flex items-center justify-between md:block md:col-span-1 md:text-center mb-2 md:mb-0">
                        <span class="inline-flex items-center justify-center w-7 h-7 rounded-lg bg-slate-100 text-slate-700 font-bold text-xs border border-slate-200">
                            ${q.id}
                        </span>
                        <span class="md:hidden text-[11px] font-medium px-2 py-0.5 rounded-full bg-slate-100 text-slate-500">
                            ${q.category}
                        </span>
                    </div>

                    <!-- Transaction Question -->
                    <div class="md:col-span-3 mb-3 md:mb-0">
                        <p class="text-sm font-medium text-slate-800 leading-snug">${q.question}</p>
                        <!-- Inline Answer Reveal Box (Hidden by default) -->
                        <div id="answer-box-${q.id}" class="${st.showAnswer ? '' : 'hidden'} mt-2 p-2.5 rounded-lg bg-indigo-50/80 border border-indigo-200 text-xs text-indigo-900">
                            <div class="font-semibold text-indigo-700 mb-0.5">Correct Entry:</div>
                            <div><span class="font-medium">${q.displayDr}</span> Dr. &nbsp;₹${q.displayAmt}</div>
                            <div class="pl-3">To <span class="font-medium">${q.displayCr}</span> &nbsp;₹${q.displayAmt}</div>
                        </div>
                    </div>

                    <!-- Inputs Grid (Responsive: stacked nicely on mobile, columns on desktop) -->
                    <div class="grid grid-cols-1 sm:grid-cols-3 md:contents gap-2.5 mb-3 md:mb-0">
                        <!-- Debit Account -->
                        <div class="md:col-span-2">
                            <label for="dr-${q.id}" class="block md:hidden text-[11px] font-semibold uppercase tracking-wide text-slate-500 mb-1">
                                Debit Account (Dr.)
                            </label>
                            <input
                                id="dr-${q.id}"
                                type="text"
                                ${listAttr}
                                value="${escapeHtml(st.dr)}"
                                placeholder="e.g. Cash"
                                autocomplete="off"
                                class="field-input w-full px-3 py-2 text-sm rounded-lg border border-slate-300 bg-white focus:outline-none focus:ring-2 focus:ring-indigo-500/30 focus:border-indigo-500"
                            />
                        </div>

                        <!-- Credit Account -->
                        <div class="md:col-span-2">
                            <label for="cr-${q.id}" class="block md:hidden text-[11px] font-semibold uppercase tracking-wide text-slate-500 mb-1">
                                Credit Account (Cr.)
                            </label>
                            <input
                                id="cr-${q.id}"
                                type="text"
                                ${listAttr}
                                value="${escapeHtml(st.cr)}"
                                placeholder="e.g. Capital"
                                autocomplete="off"
                                class="field-input w-full px-3 py-2 text-sm rounded-lg border border-slate-300 bg-white focus:outline-none focus:ring-2 focus:ring-indigo-500/30 focus:border-indigo-500"
                            />
                        </div>

                        <!-- Amount -->
                        <div class="md:col-span-2">
                            <label for="amt-${q.id}" class="block md:hidden text-[11px] font-semibold uppercase tracking-wide text-slate-500 mb-1">
                                Amount (₹)
                            </label>
                            <input
                                id="amt-${q.id}"
                                type="text"
                                inputmode="numeric"
                                value="${escapeHtml(st.amt)}"
                                placeholder="e.g. 100000"
                                autocomplete="off"
                                class="field-input w-full px-3 py-2 text-sm rounded-lg border border-slate-300 bg-white focus:outline-none focus:ring-2 focus:ring-indigo-500/30 focus:border-indigo-500"
                            />
                        </div>
                    </div>

                    <!-- Result & Hint/Show Button -->
                    <div class="md:col-span-2 flex items-center justify-between md:flex-col md:justify-center gap-1.5">
                        <div id="status-${q.id}" class="text-xs font-semibold text-center min-h-[20px] flex items-center justify-center">
                            <!-- Filled dynamically -->
                        </div>
                        <button
                            id="show-btn-${q.id}"
                            type="button"
                            class="no-print px-2.5 py-1 text-xs font-medium rounded-lg border border-slate-200 bg-slate-50 text-slate-600 hover:bg-indigo-50 hover:text-indigo-700 hover:border-indigo-200 transition cursor-pointer"
                        >
                            ${st.showAnswer ? 'Hide' : 'Show'}
                        </button>
                    </div>
                `;

                body.appendChild(row);

                // Attach event listeners
                const drInput = document.getElementById(`dr-${q.id}`);
                const crInput = document.getElementById(`cr-${q.id}`);
                const amtInput = document.getElementById(`amt-${q.id}`);
                const showBtn = document.getElementById(`show-btn-${q.id}`);

                const handleInput = () => {
                    st.dr = drInput.value;
                    st.cr = crInput.value;
                    st.amt = amtInput.value;
                    validateRow(q.id, false);
                };

                const handleBlur = () => {
                    st.dr = drInput.value;
                    st.cr = crInput.value;
                    st.amt = amtInput.value;
                    validateRow(q.id, true);
                };

                [drInput, crInput, amtInput].forEach(el => {
                    el.addEventListener("input", handleInput);
                    el.addEventListener("blur", handleBlur);
                });

                showBtn.addEventListener("click", () => {
                    st.showAnswer = !st.showAnswer;
                    const ansBox = document.getElementById(`answer-box-${q.id}`);
                    ansBox.classList.toggle("hidden", !st.showAnswer);
                    showBtn.textContent = st.showAnswer ? "Hide" : "Show";
                });

                // Apply current visual state
                updateRowUI(q.id);
            });
        }

        function updateRowUI(qId) {
            const row = document.getElementById(`row-${qId}`);
            if (!row) return; // Row might be filtered out

            const st = userState[qId];
            const drInput = document.getElementById(`dr-${qId}`);
            const crInput = document.getElementById(`cr-${qId}`);
            const amtInput = document.getElementById(`amt-${qId}`);
            const statusEl = document.getElementById(`status-${qId}`);

            // Reset row background
            row.classList.remove("bg-emerald-50/70", "bg-rose-50/30");

            // Helper to style individual input
            const styleField = (el, isError, isCorrect) => {
                el.classList.remove(
                    "border-slate-300", "bg-white",
                    "border-emerald-400", "bg-emerald-50/50", "text-emerald-900",
                    "border-rose-400", "bg-rose-50/60", "text-rose-900"
                );
                if (isCorrect) {
                    el.classList.add("border-emerald-400", "bg-emerald-50/50", "text-emerald-900");
                } else if (isError) {
                    el.classList.add("border-rose-400", "bg-rose-50/60", "text-rose-900");
                } else {
                    el.classList.add("border-slate-300", "bg-white");
                }
            };

            if (st.status === "correct") {
                row.classList.add("bg-emerald-50/70");
                styleField(drInput, false, true);
                styleField(crInput, false, true);
                styleField(amtInput, false, true);
                statusEl.innerHTML = `<span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-700 font-semibold">✅ Correct!</span>`;
            } else if (st.status === "incorrect") {
                row.classList.add("bg-rose-50/30");
                styleField(drInput, st.drError, false);
                styleField(crInput, st.crError, false);
                styleField(amtInput, st.amtError, false);
                statusEl.innerHTML = `<span class="text-rose-600 leading-tight">${st.cue}</span>`;
            } else {
                styleField(drInput, false, false);
                styleField(crInput, false, false);
                styleField(amtInput, false, false);
                statusEl.innerHTML = `<span class="text-slate-400 font-normal">—</span>`;
            }
        }

        function updateScoreboard() {
            let completed = 0;
            let correct = 0;

            QUESTIONS.forEach(q => {
                const st = userState[q.id];
                if (st.status === "correct") {
                    completed++;
                    correct++;
                } else if (st.dr.trim() && st.cr.trim() && st.amt.trim()) {
                    completed++;
                }
            });

            document.getElementById("completed-count").textContent = completed;
            document.getElementById("total-count").textContent = QUESTIONS.length;
            document.getElementById("correct-count").textContent = correct;
        }

        function escapeHtml(str) {
            return String(str)
                .replace(/&/g, "&amp;")
                .replace(/</g, "&lt;")
                .replace(/>/g, "&gt;")
                .replace(/"/g, "&quot;");
        }

        // --- 5. CONTROLS & MODAL HANDLERS ---
        document.getElementById("suggestions-toggle").addEventListener("change", (e) => {
            suggestionsEnabled = e.target.checked;
            const statusLabel = document.getElementById("suggestions-status");
            statusLabel.textContent = suggestionsEnabled ? "ON" : "OFF";
            statusLabel.classList.toggle("text-indigo-600", suggestionsEnabled);
            statusLabel.classList.toggle("text-slate-400", !suggestionsEnabled);

            // Attach or remove datalist on all visible account inputs
            QUESTIONS.forEach(q => {
                const drInput = document.getElementById(`dr-${q.id}`);
                const crInput = document.getElementById(`cr-${q.id}`);
                if (drInput && crInput) {
                    if (suggestionsEnabled) {
                        drInput.setAttribute("list", "account-suggestions-list");
                        crInput.setAttribute("list", "account-suggestions-list");
                    } else {
                        drInput.removeAttribute("list");
                        crInput.removeAttribute("list");
                    }
                }
            });
        });

        const resetModal = document.getElementById("reset-modal");
        document.getElementById("reset-btn").addEventListener("click", () => {
            resetModal.classList.remove("hidden");
            resetModal.classList.add("flex");
        });

        document.getElementById("cancel-reset-btn").addEventListener("click", () => {
            resetModal.classList.add("hidden");
            resetModal.classList.remove("flex");
        });

        document.getElementById("confirm-reset-btn").addEventListener("click", () => {
            QUESTIONS.forEach(q => {
                userState[q.id] = {
                    dr: "",
                    cr: "",
                    amt: "",
                    status: "empty",
                    cue: "",
                    drError: false,
                    crError: false,
                    amtError: false,
                    showAnswer: false
                };
            });
            resetModal.classList.add("hidden");
            resetModal.classList.remove("flex");
            renderWorksheet();
            updateScoreboard();
        });

        // Close modal on backdrop click
        resetModal.addEventListener("click", (e) => {
            if (e.target === resetModal) {
                resetModal.classList.add("hidden");
                resetModal.classList.remove("flex");
            }
        });

        // --- 6. INITIALIZE ---
        window.addEventListener("DOMContentLoaded", () => {
            populateDatalist();
            renderFilters();
            renderWorksheet();
            updateScoreboard();
        });
    </script>
</body>
</html>

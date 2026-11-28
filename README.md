```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="theme-color" content="#0d0d0f">
    <title>Арагато — Калькулятор</title>
    <!-- Подключение шрифта Inter и Tailwind CSS -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        * {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            -webkit-tap-highlight-color: transparent;
            user-select: none;
        }

        body {
            background-color: #09090b;
            color: #ffffff;
            min-height: 100vh;
            min-height: 100dvh;
            margin: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow-x: hidden;
        }

        /* Стилизация скроллбара для истории */
        .history-scroll::-webkit-scrollbar {
            width: 4px;
        }
        .history-scroll::-webkit-scrollbar-track {
            background: transparent;
        }
        .history-scroll::-webkit-scrollbar-thumb {
            background: #27272a;
            border-radius: 9999px;
        }

        /* Анимация нажатия кнопок */
        .calc-btn {
            transition: transform 0.08s cubic-bezier(0.4, 0, 0.2, 1), background-color 0.15s ease, box-shadow 0.15s ease;
        }
        .calc-btn:active {
            transform: scale(0.93);
        }

        /* Плавное появление панели истории */
        @keyframes slideDown {
            from { opacity: 0; transform: translateY(-10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .animate-slide-down {
            animation: slideDown 0.2s ease-out forwards;
        }
    </style>
</head>
<body class="p-3 sm:p-6">

    <!-- Основной контейнер приложения -->
    <main class="w-full max-w-[400px] bg-[#141417] rounded-[32px] p-5 sm:p-6 shadow-[0_25px_60px_rgba(0,0,0,0.85)] border border-zinc-800/80 relative flex flex-col justify-between">
        
        <!-- Верхняя шапка с логотипом «Арагато» и кнопкой истории -->
        <header class="flex items-center justify-between mb-4 px-1">
            <div class="flex items-center gap-2.5">
                <!-- Кастомный SVG логотип Арагато -->
                <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-amber-400 to-orange-500 flex items-center justify-center shadow-lg shadow-amber-500/20">
                    <svg class="w-5 h-5 text-zinc-950" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
                        <path d="M12 3L4 21h4.5l1.5-3.5h4L15.5 21H20L12 3z"/>
                        <path d="M10.5 13.5h3"/>
                    </svg>
                </div>
                <div>
                    <h1 class="text-lg font-bold tracking-tight text-white leading-none">Арагато</h1>
                    <span class="text-[11px] font-medium text-zinc-400 tracking-wider uppercase">Калькулятор</span>
                </div>
            </div>

            <!-- Кнопка открытия/закрытия истории -->
            <button type="button" id="toggle-history-btn" aria-label="История вычислений" class="p-2.5 rounded-2xl bg-zinc-800/80 hover:bg-zinc-700/80 text-zinc-300 hover:text-amber-400 transition-colors flex items-center gap-1.5 text-xs font-medium">
                <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <circle cx="12" cy="12" r="10"/>
                    <polyline points="12 6 12 12 16 14"/>
                </svg>
                <span>История</span>
                <span id="history-badge" class="hidden bg-amber-500 text-zinc-950 text-[10px] font-bold px-1.5 py-0.5 rounded-full">0</span>
            </button>
        </header>

        <!-- Выдвижная панель истории вычислений -->
        <section id="history-panel" class="hidden mb-4 bg-[#0d0d0f] border border-zinc-800/90 rounded-2xl p-3.5 animate-slide-down">
            <div class="flex items-center justify-between mb-2.5 pb-2 border-b border-zinc-800/80">
                <span class="text-xs font-semibold text-zinc-400">Последние расчёты (нажмите для вставки)</span>
                <button type="button" id="clear-history-btn" class="text-xs text-rose-400 hover:text-rose-300 font-medium px-2 py-1 rounded-lg hover:bg-rose-500/10 transition-colors">
                    Очистить
                </button>
            </div>
            <div id="history-list" class="max-h-36 overflow-y-auto history-scroll space-y-1.5 pr-1">
                <p class="text-xs text-zinc-500 text-center py-4">История пока пуста</p>
            </div>
        </section>

        <!-- Экран дисплея -->
        <section class="w-full bg-[#0d0d0f] rounded-2xl p-4 sm:p-5 mb-5 border border-zinc-800/70 flex flex-col justify-end items-end min-h-[124px] relative overflow-hidden">
            <!-- Уведомление о копировании/вставке -->
            <div id="toast-msg" class="opacity-0 transition-opacity duration-200 absolute top-2.5 left-3.5 text-[11px] font-medium text-amber-400 bg-amber-500/10 px-2.5 py-0.5 rounded-full pointer-events-none">
                Подставлено
            </div>
            
            <!-- Предыдущее выражение -->
            <div id="previous-operand" class="text-zinc-400 text-base sm:text-lg font-normal min-h-[26px] mb-1 break-all text-right"></div>
            
            <!-- Текущее число -->
            <div id="current-operand" class="text-white text-4xl sm:text-[42px] font-semibold tracking-tight leading-none break-all text-right">0</div>
        </section>

        <!-- Сетка кнопок калькулятора -->
        <section class="grid grid-cols-4 gap-3">
            <!-- Ряд 1: Функциональные кнопки -->
            <button type="button" data-action="clear" class="calc-btn h-16 sm:h-[68px] rounded-2xl bg-zinc-800 hover:bg-zinc-700/90 text-amber-400 text-xl font-semibold">AC</button>
            <button type="button" data-action="delete" aria-label="Удалить символ" class="calc-btn h-16 sm:h-[68px] rounded-2xl bg-zinc-800 hover:bg-zinc-700/90 text-amber-400 text-xl font-semibold flex items-center justify-center">
                <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M21 4H8l-7 8 7 8h13a2 2 0 0 0 2-2V6a2 2 0 0 0-2-2z"/>
                    <line x1="18" y1="9" x2="12" y2="15"/>
                    <line x1="12" y1="9" x2="18" y2="15"/>
                </svg>
            </button>
            <button type="button" data-action="percent" class="calc-btn h-16 sm:h-[68px] rounded-2xl bg-zinc-800 hover:bg-zinc-700/90 text-amber-400 text-xl font-semibold">%</button>
            <button type="button" data-op="÷" class="calc-btn h-16 sm:h-[68px] rounded-2xl bg-gradient-to-b from-amber-400 to-amber-500 hover:from-amber-300 hover:to-amber-400 text-zinc-950 text-2xl font-bold shadow-md shadow-amber-500/15">÷</button>

            <!-- Ряд 2: 7, 8, 9, × -->
            <button type="button" data-num="7" class="calc-btn h-16 sm:h-[68px] rounded-2xl bg-zinc-800/55 hover:bg-zinc-700/60 text-white text-2xl font-medium">7</button>
            <button type="button" data-num="8" class="calc-btn h-16 sm:h-[68px] rounded-2xl bg-zinc-800/55 hover:bg-zinc-700/60 text-white text-2xl font-medium">8</button>
            <button type="button" data-num="9" class="calc-btn h-16 sm:h-[68px] rounded-2xl bg-zinc-800/55 hover:bg-zinc-700/60 text-white text-2xl font-medium">9</button>
            <button type="button" data-op="×" class="calc-btn h-16 sm:h-[68px] rounded-2xl bg-gradient-to-b from-amber-400 to-amber-500 hover:from-amber-300 hover:to-amber-400 text-zinc-950 text-2xl font-bold shadow-md shadow-amber-500/15">×</button>

            <!-- Ряд 3: 4, 5, 6, − -->
            <button type="button" data-num="4" class="calc-btn h-16 sm:h-[68px] rounded-2xl bg-zinc-800/55 hover:bg-zinc-700/60 text-white text-2xl font-medium">4</button>
            <button type="button" data-num="5" class="calc-btn h-16 sm:h-[68px] rounded-2xl bg-zinc-800/55 hover:bg-zinc-700/60 text-white text-2xl font-medium">5</button>
            <button type="button" data-num="6" class="calc-btn h-16 sm:h-[68px] rounded-2xl bg-zinc-800/55 hover:bg-zinc-700/60 text-white text-2xl font-medium">6</button>
            <button type="button" data-op="−" class="calc-btn h-16 sm:h-[68px] rounded-2xl bg-gradient-to-b from-amber-400 to-amber-500 hover:from-amber-300 hover:to-amber-400 text-zinc-950 text-2xl font-bold shadow-md shadow-amber-500/15">−</button>

            <!-- Ряд 4: 1, 2, 3, + -->
            <button type="button" data-num="1" class="calc-btn h-16 sm:h-[68px] rounded-2xl bg-zinc-800/55 hover:bg-zinc-700/60 text-white text-2xl font-medium">1</button>
            <button type="button" data-num="2" class="calc-btn h-16 sm:h-[68px] rounded-2xl bg-zinc-800/55 hover:bg-zinc-700/60 text-white text-2xl font-medium">2</button>
            <button type="button" data-num="3" class="calc-btn h-16 sm:h-[68px] rounded-2xl bg-zinc-800/55 hover:bg-zinc-700/60 text-white text-2xl font-medium">3</button>
            <button type="button" data-op="+" class="calc-btn h-16 sm:h-[68px] rounded-2xl bg-gradient-to-b from-amber-400 to-amber-500 hover:from-amber-300 hover:to-amber-400 text-zinc-950 text-2xl font-bold shadow-md shadow-amber-500/15">+</button>

            <!-- Ряд 5: 0 (широкая), точка, равно -->
            <button type="button" data-num="0" class="calc-btn col-span-2 h-16 sm:h-[68px] rounded-2xl bg-zinc-800/55 hover:bg-zinc-700/60 text-white text-2xl font-medium">0</button>
            <button type="button" data-num="." class="calc-btn h-16 sm:h-[68px] rounded-2xl bg-zinc-800/55 hover:bg-zinc-700/60 text-white text-2xl font-semibold">.</button>
            <button type="button" data-action="equals" class="calc-btn h-16 sm:h-[68px] rounded-2xl bg-gradient-to-b from-emerald-400 to-emerald-500 hover:from-emerald-300 hover:to-emerald-400 text-zinc-950 text-2xl font-bold shadow-md shadow-emerald-500/20">=</button>
        </section>
    </main>

    <script>
        /**
         * Логика калькулятора «Арагато»
         * Включает защиту от ошибок плавающей точки, историю вычислений и адаптивное масштабирование шрифта.
         */
        (function () {
            // Состояние калькулятора
            let currentOperand = '0';
            let previousOperand = '';
            let operation = null;
            let shouldResetScreen = false;
            let history = [];

            // Элементы DOM
            const currentOperandEl = document.getElementById('current-operand');
            const previousOperandEl = document.getElementById('previous-operand');
            const historyPanel = document.getElementById('history-panel');
            const historyList = document.getElementById('history-list');
            const historyBadge = document.getElementById('history-badge');
            const toggleHistoryBtn = document.getElementById('toggle-history-btn');
            const clearHistoryBtn = document.getElementById('clear-history-btn');
            const toastMsg = document.getElementById('toast-msg');

            // Загрузка сохранённой истории из localStorage (с обработкой ошибок)
            try {
                const saved = localStorage.getItem('aragato_calc_history');
                if (saved) {
                    history = JSON.parse(saved);
                    renderHistory();
                }
            } catch (e) {
                console.warn('Не удалось загрузить историю:', e);
            }

            // Форматирование числа с пробелами между разрядами
            function formatDisplayNumber(numStr) {
                if (numStr === 'Ошибка' || numStr === '') return numStr;
                const isNegative = numStr.startsWith('-');
                const cleanStr = isNegative ? numStr.slice(1) : numStr;
                const parts = cleanStr.split('.');
                const integerPart = parseFloat(parts[0]);

                let formattedInt = isNaN(integerPart)
                    ? ''
                    : integerPart.toLocaleString('ru-RU', { maximumFractionDigits: 0 });

                if (isNegative && formattedInt !== '') {
                    formattedInt = '-' + formattedInt;
                } else if (isNegative && formattedInt === '') {
                    formattedInt = '-';
                }

                if (parts[1] !== undefined) {
                    return `${formattedInt}.${parts[1]}`;
                }
                return formattedInt;
            }

            // Адаптивный размер шрифта на дисплее для длинных чисел
            function adjustFontSize() {
                const len = currentOperand.length;
                currentOperandEl.classList.remove('text-4xl', 'sm:text-[42px]', 'text-3xl', 'text-2xl');
                if (len > 12) {
                    currentOperandEl.classList.add('text-2xl');
                } else if (len > 9) {
                    currentOperandEl.classList.add('text-3xl');
                } else {
                    currentOperandEl.classList.add('text-4xl', 'sm:text-[42px]');
                }
            }

            // Обновление экрана
            function updateDisplay() {
                currentOperandEl.textContent = formatDisplayNumber(currentOperand);
                adjustFontSize();

                if (operation !== null) {
                    previousOperandEl.textContent = `${formatDisplayNumber(previousOperand)} ${operation}`;
                } else {
                    previousOperandEl.textContent = '';
                }
            }

            // Ввод цифры или точки
            function appendNumber(number) {
                if (currentOperand === 'Ошибка') clearAll();
                if (shouldResetScreen) {
                    currentOperand = '';
                    shouldResetScreen = false;
                }
                if (number === '.' && currentOperand.includes('.')) return;
                if (number === '.' && currentOperand === '') {
                    currentOperand = '0.';
                    updateDisplay();
                    return;
                }
                if (currentOperand === '0' && number !== '.') {
                    currentOperand = number;
                } else {
                    if (currentOperand.replace(/[^0-9]/g, '').length >= 15) return;
                    currentOperand += number;
                }
                updateDisplay();
            }

            // Выбор арифметической операции
            function chooseOperation(op) {
                if (currentOperand === 'Ошибка') return;
                if (currentOperand === '' && previousOperand !== '') {
                    operation = op;
                    updateDisplay();
                    return;
                }
                if (previousOperand !== '' && !shouldResetScreen) {
                    compute();
                }
                operation = op;
                previousOperand = currentOperand;
                shouldResetScreen = true;
                updateDisplay();
            }

            // Вычисление результата
            function compute() {
                const prev = parseFloat(previousOperand);
                const current = parseFloat(currentOperand);
                if (isNaN(prev) || isNaN(current) || !operation) return;

                let result;
                switch (operation) {
                    case '+':
                        result = prev + current;
                        break;
                    case '−':
                        result = prev - current;
                        break;
                    case '×':
                        result = prev * current;
                        break;
                    case '÷':
                        if (current === 0) {
                            currentOperand = 'Ошибка';
                            previousOperand = '';
                            operation = null;
                            shouldResetScreen = true;
                            updateDisplay();
                            return;
                        }
                        result = prev / current;
                        break;
                    default:
                        return;
                }

                // Округление для устранения погрешностей JS (например, 0.1 + 0.2)
                const cleanResult = (Math.round(result * 1e10) / 1e10).toString();
                const expressionStr = `${formatDisplayNumber(previousOperand)} ${operation} ${formatDisplayNumber(currentOperand)}`;

                addToHistory(expressionStr, cleanResult);

                currentOperand = cleanResult;
                operation = null;
                previousOperand = '';
                shouldResetScreen = true;
                updateDisplay();
            }

            // Вычисление процента
            function applyPercent() {
                if (currentOperand === 'Ошибка' || currentOperand === '') return;
                const val = parseFloat(currentOperand);
                if (isNaN(val)) return;

                // Если есть первое число и операция + или −, считаем процент от первого числа
                if (previousOperand !== '' && (operation === '+' || operation === '−')) {
                    const prevVal = parseFloat(previousOperand);
                    const percentVal = (prevVal * val) / 100;
                    currentOperand = (Math.round(percentVal * 1e10) / 1e10).toString();
                } else {
                    currentOperand = (Math.round((val / 100) * 1e10) / 1e10).toString();
                }
                updateDisplay();
            }

            // Полная очистка (AC)
            function clearAll() {
                currentOperand = '0';
                previousOperand = '';
                operation = null;
                shouldResetScreen = false;
                updateDisplay();
            }

            // Удаление последнего символа
            function deleteLast() {
                if (currentOperand === 'Ошибка' || shouldResetScreen) {
                    clearAll();
                    return;
                }
                currentOperand = currentOperand.slice(0, -1);
                if (currentOperand === '' || currentOperand === '-') {
                    currentOperand = '0';
                }
                updateDisplay();
            }

            // Добавление записи в историю
            function addToHistory(expression, result) {
                history.unshift({ expression, result });
                if (history.length > 20) history.pop();
                try {
                    localStorage.setItem('aragato_calc_history', JSON.stringify(history));
                } catch (e) {}
                renderHistory();
            }

            // Отрисовка списка истории
            function renderHistory() {
                if (history.length > 0) {
                    historyBadge.textContent = history.length;
                    historyBadge.classList.remove('hidden');
                } else {
                    historyBadge.classList.add('hidden');
                }

                if (history.length === 0) {
                    historyList.innerHTML = '<p class="text-xs text-zinc-500 text-center py-4">История пока пуста</p>';
                    return;
                }

                historyList.innerHTML = '';
                history.forEach((item) => {
                    const row = document.createElement('button');
                    row.type = 'button';
                    row.className = 'w-full text-right p-2 rounded-xl bg-zinc-900/80 hover:bg-zinc-800 border border-zinc-800/60 transition-colors flex flex-col items-end group';
                    row.innerHTML = `
                        <span class="text-[11px] text-zinc-400 group-hover:text-zinc-300">${item.expression} =</span>
                        <span class="text-sm font-semibold text-amber-400">${formatDisplayNumber(item.result)}</span>
                    `;
                    row.addEventListener('click', () => {
                        currentOperand = item.result;
                        shouldResetScreen = false;
                        updateDisplay();
                        showToast('Подставлено из истории');
                    });
                    historyList.appendChild(row);
                });
            }

            // Всплывающее уведомление на экране
            let toastTimer;
            function showToast(text) {
                toastMsg.textContent = text;
                toastMsg.classList.remove('opacity-0');
                clearTimeout(toastTimer);
                toastTimer = setTimeout(() => {
                    toastMsg.classList.add('opacity-0');
                }, 1400);
            }

            // Обработка нажатий на кнопки калькулятора
            document.querySelectorAll('button[data-num]').forEach(btn => {
                btn.addEventListener('click', () => appendNumber(btn.dataset.num));
            });

            document.querySelectorAll('button[data-op]').forEach(btn => {
                btn.addEventListener('click', () => chooseOperation(btn.dataset.op));
            });

            document.querySelector('button[data-action="clear"]').addEventListener('click', clearAll);
            document.querySelector('button[data-action="delete"]').addEventListener('click', deleteLast);
            document.querySelector('button[data-action="percent"]').addEventListener('click', applyPercent);
            document.querySelector('button[data-action="equals"]').addEventListener('click', compute);

            // Переключение панели истории
            toggleHistoryBtn.addEventListener('click', () => {
                historyPanel.classList.toggle('hidden');
            });

            // Очистка истории
            clearHistoryBtn.addEventListener('click', () => {
                history = [];
                try {
                    localStorage.removeItem('aragato_calc_history');
                } catch (e) {}
                renderHistory();
            });

            // Поддержка аппаратной клавиатуры
            window.addEventListener('keydown', (e) => {
                if ((e.key >= '0' && e.key <= '9') || e.key === '.') appendNumber(e.key);
                if (e.key === ',') appendNumber('.');
                if (e.key === '=' || e.key === 'Enter') {
                    e.preventDefault();
                    compute();
                }
                if (e.key === 'Backspace') deleteLast();
                if (e.key === 'Escape') clearAll();
                if (e.key === '+') chooseOperation('+');
                if (e.key === '-') chooseOperation('−');
                if (e.key === '*') chooseOperation('×');
                if (e.key === '/') {
                    e.preventDefault();
                    chooseOperation('÷');
                }
                if (e.key === '%') applyPercent();
            });

            // Инициализация экрана
            updateDisplay();
        })();
    </script>
</body>
</html>
```

# fitnesstrainer.ai
вас личный фитнес тренер
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Coach Pro: Smart Analytics & Icons</title>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        :root {
            --bg-color: #0f0f12;
            --card-bg: #16161a;
            --accent-color: #00e676;
            --accent-hover: #00b359;
            --text-color: #ffffff;
            --text-muted: #8e8e93;
            --border-color: #2c2c35;
            --danger: #ff453a;
            --warning: #ff9f0a;
            --blue: #0a84ff;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
        }

        .app-container {
            width: 100%;
            max-width: 600px;
            padding: 20px;
            box-sizing: border-box;
            padding-bottom: 80px;
        }

        h1, h2, h3, h4 { margin-top: 0; color: #fff; }

        h2 {
            color: var(--accent-color);
            font-size: 1.4rem;
            border-bottom: 1px solid var(--border-color);
            padding-bottom: 8px;
            margin-bottom: 15px;
        }

        .card {
            background-color: var(--card-bg);
            border: 1px solid var(--border-color);
            border-radius: 14px;
            padding: 20px;
            margin-bottom: 20px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.4);
        }

        .form-group { margin-bottom: 15px; }

        label {
            display: block;
            margin-bottom: 6px;
            color: var(--text-muted);
            font-size: 0.9rem;
        }

        input, select, textarea {
            width: 100%;
            padding: 12px;
            background-color: var(--bg-color);
            border: 1px solid var(--border-color);
            color: var(--text-color);
            border-radius: 8px;
            font-size: 1rem;
            box-sizing: border-box;
        }

        input:focus, select:focus { outline: none; border-color: var(--accent-color); }

        button {
            background-color: var(--accent-color);
            color: #000;
            border: none;
            padding: 14px;
            font-size: 1rem;
            font-weight: bold;
            border-radius: 8px;
            cursor: pointer;
            width: 100%;
            transition: all 0.2s ease;
        }

        button:hover { background-color: var(--accent-hover); }

        .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }

        .bottom-nav {
            position: fixed; bottom: 0; left: 50%; transform: translateX(-50%);
            width: 100%; max-width: 600px; background-color: var(--card-bg);
            border-top: 1px solid var(--border-color); display: flex;
            justify-content: space-around; padding: 10px 0; z-index: 1000;
        }

        .nav-btn {
            background: none; color: var(--text-muted); font-size: 0.85rem;
            border: none; padding: 5px; width: auto; cursor: pointer;
        }

        .nav-btn.active { color: var(--accent-color); font-weight: bold; }
        .screen { display: none; }
        .screen.active { display: block; }

        .ex-card { background: var(--bg-color); border: 1px solid var(--border-color); border-radius: 10px; padding: 15px; margin-bottom: 15px; }
        .ex-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 8px; }
        .ex-title-container { display: flex; align-items: center; gap: 10px; }
        .ex-title { font-weight: bold; color: var(--accent-color); font-size: 1.1rem; }
        .ex-desc { font-size: 0.85rem; color: var(--text-muted); margin-bottom: 12px; line-height: 1.3; }

        /* Иконки упражнений */
        .ex-icon {
            width: 32px; height: 32px; background: #2c2c35; border-radius: 6px;
            display: flex; justify-content: center; align-items: center; fill: var(--accent-color);
        }

        .change-btn {
            background: #2c2c35; color: #00e676; border: 1px solid var(--border-color);
            padding: 6px 12px; font-size: 0.8rem; border-radius: 6px; width: auto;
        }
        .change-btn:hover { background: #3a3a45; }

        .set-row { display: grid; grid-template-columns: 1fr 2fr 2fr; gap: 10px; align-items: center; margin-bottom: 8px; }
        .set-label { font-size: 0.9rem; color: var(--text-muted); }

        .coach-tip { background-color: rgba(0, 230, 118, 0.1); border-left: 4px solid var(--accent-color); padding: 12px; border-radius: 4px; margin-bottom: 20px; font-size: 0.95rem; }
        
        /* Стили Календаря */
        .calendar-grid { display: grid; grid-template-columns: repeat(7, 1fr); gap: 6px; text-align: center; margin-top: 15px; }
        .calendar-day-name { font-size: 0.8rem; color: var(--text-muted); font-weight: bold; padding-bottom: 5px; }
        .calendar-cell {
            background: var(--bg-color); border: 1px solid var(--border-color); border-radius: 6px;
            padding: 8px 2px; font-size: 0.85rem; position: relative; min-height: 40px;
            display: flex; flex-direction: column; justify-content: space-between; align-items: center;
        }
        .calendar-cell.today { border-color: #fff; font-weight: bold; }
        .calendar-cell.future-workout { border-color: rgba(0, 230, 118, 0.4); background: rgba(0, 230, 118, 0.05); }
        .calendar-cell.done-good { background: rgba(0, 230, 118, 0.15); border-color: var(--accent-color); }
        .calendar-cell.done-normal { background: rgba(255, 159, 10, 0.15); border-color: var(--warning); }
        .calendar-cell.done-bad { background: rgba(255, 69, 58, 0.15); border-color: var(--danger); }
        .cell-emoji { font-size: 0.8rem; margin-top: 2px; }

        /* Переключатели аналитики */
        .chart-selector-container {
            display: flex; flex-wrap: wrap; gap: 6px; margin-bottom: 12px;
        }
        .chart-select-btn {
            background: var(--bg-color); border: 1px solid var(--border-color); color: var(--text-muted);
            padding: 6px 12px; font-size: 0.8rem; border-radius: 6px; cursor: pointer; font-weight: 500;
            transition: all 0.2s ease; width: auto;
        }
        .chart-select-btn.active {
            background: rgba(0, 230, 118, 0.15); border-color: var(--accent-color); color: #fff;
        }
        .chart-select-btn.total-btn.active {
            background: rgba(10, 132, 255, 0.15); border-color: var(--blue); color: #fff;
        }

        /* Модальное окно замены */
        .modal {
            display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.8); z-index: 2000; justify-content: center; align-items: center;
        }
        .modal-content { background: var(--card-bg); border: 1px solid var(--border-color); padding: 20px; border-radius: 14px; width: 90%; max-width: 450px; }
    </style>
</head>
<body>

<div class="app-container">

    <!-- ================= СТАРТОВЫЙ ЭКРАН ================= -->
    <div id="screen-welcome" class="screen">
        <div class="card">
            <h1 style="text-align: center; color: var(--accent-color);">AI COACH</h1>
            <p style="text-align: center; color: var(--text-muted);" id="welcome-sub"></p>
            
            <div class="form-group">
                <label>Language</label>
                <select id="reg-lang" onchange="changeLanguage(this.value)">
                    <option value="ru" selected>Русский</option>
                    <option value="en">English</option>
                    <option value="de">Deutsch</option>
                </select>
            </div>
            
            <div class="grid-2">
                <div class="form-group">
                    <label id="lbl-age"></label>
                    <input type="number" id="reg-age" placeholder="35" value="30">
                </div>
                <div class="form-group">
                    <label id="lbl-weight"></label>
                    <input type="number" id="reg-weight" placeholder="80" step="0.1" value="75">
                </div>
            </div>

            <div class="form-group">
                <label id="lbl-goal"></label>
                <select id="reg-goal">
                    <option value="power" id="opt-power"></option>
                    <option value="hypertrophy" id="opt-hyper"></option>
                    <option value="functional" id="opt-func"></option>
                    <option value="health" id="opt-health"></option>
                </select>
            </div>

            <div class="grid-2">
                <div class="form-group">
                    <label id="lbl-days"></label>
                    <select id="reg-days">
                        <option value="2">2</option>
                        <option value="3" selected>3</option>
                        <option value="4">4</option>
                    </select>
                </div>
                <div class="form-group">
                    <label id="lbl-ex-count"></label>
                    <select id="reg-ex-count">
                        <option value="3">3</option>
                        <option value="4" selected>4</option>
                        <option value="5">5</option>
                    </select>
                </div>
            </div>

            <button onclick="submitRegistration()" id="btn-start"></button>
        </div>
    </div>

    <!-- ================= КАЛИБРОВКА ================= -->
    <div id="screen-calibration" class="screen">
        <div class="card">
            <h2 id="calib-title"></h2>
            <p id="calib-desc" style="color:var(--text-muted); font-size:0.9rem;"></p>
            <div id="calibration-fields"></div>
            <button onclick="submitCalibration()" id="btn-save-calib" style="margin-top:15px;"></button>
        </div>
    </div>

    <!-- ================= ТРЕНИРОВКА ТЕКУЩЕГО ДНЯ ================= -->
    <div id="screen-workout" class="screen">
        <div class="coach-tip" id="coach-advice"></div>
        <div class="card">
            <h2 id="workout-title"></h2>
            <div id="workout-exercises"></div>
            <button onclick="finishWorkout()" id="btn-finish-workout"></button>
        </div>
    </div>

    <!-- ================= КАЛЕНДАРЬ И ИСТОРИЯ ================= -->
    <div id="screen-calendar" class="screen">
        <div class="card">
            <h2 id="cal-screen-title">Календарь тренировок</h2>
            <h3 id="calendar-month-year" style="text-align: center; color: var(--accent-color); font-size:1.1rem; margin-bottom:10px;"></h3>
            <div class="calendar-grid" id="calendar-container"></div>
        </div>
        <div class="card">
            <h2 id="chart-title">Прогресс и аналитика сил</h2>
            <!-- Селектор графиков -->
            <div class="chart-selector-container" id="chart-buttons-area"></div>
            <div style="position: relative; width:100%; height:240px;">
                <canvas id="progressChart"></canvas>
            </div>
        </div>
    </div>

    <!-- ================= НАСТРОЙКИ ПРОФИЛЯ ================= -->
    <div id="screen-profile" class="screen">
        <div class="card">
            <h2 id="prof-title"></h2>
            <div class="form-group">
                <label id="lbl-prof-lang"></label>
                <select id="prof-lang" onchange="updateProfileLanguage(this.value)">
                    <option value="ru">Русский</option>
                    <option value="en">English</option>
                    <option value="de">Deutsch</option>
                </select>
            </div>
            <div class="grid-2">
                <div class="form-group">
                    <label id="lbl-prof-age"></label>
                    <input type="number" id="prof-age">
                </div>
                <div class="form-group">
                    <label id="lbl-prof-weight"></label>
                    <input type="number" id="prof-weight" step="0.1">
                </div>
            </div>
            <div class="form-group">
                <label id="lbl-prof-goal"></label>
                <select id="prof-goal">
                    <option value="power" id="opt-p2"></option>
                    <option value="hypertrophy" id="opt-h2"></option>
                    <option value="functional" id="opt-f2"></option>
                    <option value="health" id="opt-he2"></option>
                </select>
            </div>
            <button onclick="saveProfileChanges()" id="btn-save-prof"></button>
        </div>
    </div>

    <!-- ================= ОКНО ЗАМЕНЫ УПРАЖНЕНИЙ ================= -->
    <div id="exercise-modal" class="modal">
        <div class="modal-content">
            <h3 style="color:var(--accent-color);" id="modal-title">Замена упражнения</h3>
            <div class="form-group">
                <label id="modal-select-label">Выберите аналог:</label>
                <select id="modal-select-options"></select>
            </div>
            <div class="form-group">
                <label id="modal-calib-label">Ваш 1ПМ для нового упражнения (кг):</label>
                <input type="number" id="modal-new-1rm" value="50">
            </div>
            <div class="grid-2">
                <button onclick="confirmExerciseSwap()" style="background:var(--accent-color); color:#000;" id="modal-btn-ok">Заменить</button>
                <button onclick="closeModal()" style="background:#2c2c35; color:#fff;" id="modal-btn-cancel">Отмена</button>
            </div>
        </div>
    </div>

    <!-- Нижнее меню навигации -->
    <nav class="bottom-nav" id="app-nav" style="display:none;">
        <button class="nav-btn active" id="nav-workout" onclick="switchTab('workout')">🏋️‍♂️ <span id="txt-nav-w"></span></button>
        <button class="nav-btn" id="nav-calendar" onclick="switchTab('calendar')">📅 <span id="txt-nav-c">Календарь</span></button>
        <button class="nav-btn" id="nav-profile" onclick="switchTab('profile')">⚙️ <span id="txt-nav-p"></span></button>
    </nav>

</div>

<script>
// SVG Картинки-Иконки для групп упражнений
const iconsSVG = {
    barbell: `<svg viewBox="0 0 24 24" width="20" height="20"><path d="M22,11H20V7a1,1,0,0,0-1-1H18a1,1,0,0,0-1,1v4H7V7A1,1,0,0,0,6,6H5A1,1,0,0,0,4,7v4H2a1,1,0,0,0,0,2H4v4a1,1,0,0,0,1,1H6a1,1,0,0,0,1-1V13H17v4a1,1,0,0,0,1,1H19a1,1,0,0,0,1-1V13h2a1,1,0,0,0,0-2Z"/></svg>`,
    dumbbell: `<svg viewBox="0 0 24 24" width="20" height="20"><path d="M22,9H20a2,2,0,0,0-2,2V13a2,2,0,0,0,2,2h2a1,1,0,0,0,1-1V10A1,1,0,0,0,22,9ZM6,11V13a2,2,0,0,0,2,2h2a1,1,0,0,0,1-1V10A1,1,0,0,0,10,9H8A2,2,0,0,0,6,11ZM16,11H8v2h8Z"/></svg>`,
    body: `<svg viewBox="0 0 24 24" width="20" height="20"><path d="M12,2A3,3,0,1,0,15,5,3,3,0,0,0,12,2Zm5,7H14v11a1,1,0,0,1-2,0V15H12v5a1,1,0,0,1-2,0V9H7A2,2,0,0,0,5,11v3a1,1,0,0,0,2,0V11H17v3a1,1,0,0,0,2,0V11A2,2,0,0,0,17,9Z"/></svg>`,
    kettlebell: `<svg viewBox="0 0 24 24" width="20" height="20"><path d="M12,2a5,5,0,0,0-5,5V9a6,6,0,0,0-4,5.65v2A4.32,4.32,0,0,0,7.35,21h9.3A4.32,4.32,0,0,0,21,16.65v-2A6,6,0,0,0,17,9V7A5,5,0,0,0,12,2ZM9,7a3,3,0,0,1,6,0V9H9Z"/></svg>`,
    mat: `<svg viewBox="0 0 24 24" width="20" height="20"><path d="M21,16H3a1,1,0,0,0,0,2H21a1,1,0,0,0,0-2Zm1-4H2a1,1,0,0,0,0,2H22a1,1,0,0,0,0-2Zm-1-4H3a1,1,0,0,0,0,2H21a1,1,0,0,0,0-2Z"/></svg>`
};

const exerciseIconsMap = {
    bench: 'barbell', bench_dumbbells: 'dumbbell', pushups_weighted: 'body',
    squat: 'barbell', legpress: 'barbell', goblet_squat: 'kettlebell',
    deadlift: 'barbell', deadlift_romanian: 'barbell', hyperext_weighted: 'body',
    overhead: 'barbell', overhead_dumbbells: 'dumbbell', lateral_raises: 'dumbbell',
    pullup: 'body', lat_pulldown: 'body', rows: 'barbell', tbar_rows: 'barbell',
    kettlebell: 'kettlebell', dumbbell_snatch: 'dumbbell', boxjump: 'body', stepups: 'body',
    pushups: 'body', bench_press_light: 'barbell', plank: 'mat', ab_roller: 'mat',
    lunge: 'dumbbell', split_squat: 'dumbbell', hyperext: 'body', bird_dog: 'mat'
};

const langData = {
    ru: {
        welcome_sub: "Ваш умный персональный фитнес-наставник",
        lbl_age: "Возраст", lbl_weight: "Вес (кг)", lbl_goal: "Цель тренировок",
        lbl_days: "Дней в неделю", lbl_ex_count: "Упражнений за тренировку",
        opt_power: "Сила (Пауэрлифтинг)", opt_hyper: "Объем (Бодибилдинг)",
        opt_func: "Функциональный тренинг", opt_health: "Здоровье и тонус",
        btn_start: "Создать программу", calib_title: "Калибровка сил",
        calib_desc: "Укажите Ваш максимальный вес на 1 повторение (1ПМ).",
        btn_save_calib: "Открыть тренировки!", workout_title: "Сегодняшняя программа",
        btn_finish_workout: "Завершить тренировку", chart_title: "Анализ прогресса сил",
        prof_title: "Мой профиль", lbl_prof_lang: "Язык приложения", btn_save_prof: "Сохранить изменения",
        txt_nav_w: "Тренировка", txt_nav_c: "Календарь", txt_nav_p: "Профиль",
        tip_elder: "⚠️ Режим 40+: увеличен отдых, снижена осевая нагрузка ради суставов.",
        tip_young: "🚀 Организм молод и полон сил. Работаем в полную мощность!",
        alert_fill: "Пожалуйста, заполните все поля корректно.", alert_saved: "Настройки сохранены!",
        set: "Подход", req: "План", fact: "Факт", cal_screen_title: "Календарь тренировок",
        btn_swap: "🔄 Заменить", modal_title: "Замена упражнения", modal_select_label: "Выберите альтернативу:",
        modal_calib_label: "Укажите ваш 1ПМ для нового упражнения (кг):", modal_btn_ok: "Заменить навсегда", modal_btn_cancel: "Отмена",
        total_strength: "Общий индекс силы",
        
        ex_bench: "Жим штанги лежа", ex_bench_dumbbells: "Жим гантелей лежа", ex_pushups_weighted: "Отжимания на брусьях с весом",
        ex_squat: "Приседания со штангой", ex_legpress: "Жим ногами в тренажере", ex_goblet_squat: "Кубковые приседания с гирей",
        ex_deadlift: "Становая тяга классическая", ex_deadlift_romanian: "Румынская тяга", ex_hyperext_weighted: "Гиперэкстензия с весом",
        ex_overhead: "Армейский жим стоя", ex_overhead_dumbbells: "Жим гантелей сидя", ex_lateral_raises: "Махи гантелями в стороны",
        ex_pullup: "Подтягивания на турнике", ex_lat_pulldown: "Тяга верхнего блока", ex_rows: "Тяга штанги к поясу", ex_tbar_rows: "Тяга Т-грифа",
        ex_kettlebell: "Махи гирей", ex_dumbbell_snatch: "Рывок гантели одной рукой", ex_boxjump: "Прыжки на тумбу", ex_stepups: "Зашагивания на платформу",
        ex_pushups: "Взрывные отжимания", ex_bench_press_light: "Быстрый жим легкой штанги", ex_plank: "Динамическая планка", ex_ab_roller: "Пресс с роликом",
        ex_lunge: "Выпады с гантелями", ex_split_squat: "Болгарские сплит-приседания", ex_hyperext: "Гиперэкстензия без веса", ex_bird_dog: "Упражнение 'Птица-собака'",

        desc_bench: "Грудные мышцы, трицепс. Лопатки сведены.", desc_bench_dumbbells: "Глубокая амплитуда для груди, безопаснее для плеч.", desc_pushups_weighted: "Мощная база для низа груди и трицепсов.",
        desc_squat: "Квадрицепсы и ягодицы. Держите спину ровно.", desc_legpress: "Безопасно для спины, вся нагрузка в ноги.", desc_goblet_squat: "Снижает нагрузку на поясницу, учит глубине седа.",
        desc_deadlift: "Вся задняя цепочка мышц. Спину не округлять!", desc_deadlift_romanian: "Акцент на бицепс бедра и ягодицы.", desc_hyperext_weighted: "Мягкая закачка низа спины и ягодиц.",
        desc_overhead: "Плечевой пояс. Пресс напряжен.", desc_overhead_dumbbells: "Мягкая нагрузка на дельты без прогиба в спине.", desc_lateral_raises: "Изолированная проработка средней дельты.",
        desc_pullup: "Широчайшие мышцы спины. Тяга до подбородка.", desc_lat_pulldown: "Идеальный контроль мышц спины вместо подтягиваний.",
        desc_rows: "Толщина спины. Тяга к низу живота.", desc_tbar_rows: "Удобный хват, минимизирует нагрузку на поясницу.",
        desc_kettlebell: "Координация и выносливость всего тела.", desc_dumbbell_snatch: "Развивает взрывную силу плеч и ног.",
        desc_boxjump: "Развитие взрывной скорости ног.", desc_stepups: "Мягкое развитие силы ног без прыжковых ударов.",
        desc_pushups: "Толкающая сила груди и рук.", desc_bench_press_light: "Тренировка скорости мышечных волокон.",
        desc_plank: "Укрепление мышечного корсета и баланса.", desc_ab_roller: "Глубокое укрепление пресса и мышц кора.",
        desc_lunge: "Безопасная прокачка ног и баланса.", desc_split_squat: "Убирает мышечный дисбаланс ног.",
        desc_hyperext: "Безопасное укрепление поясницы.", desc_bird_dog: "Реабилитация и здоровье позвоночника."
    },
    en: {
        welcome_sub: "Your smart personal fitness mentor",
        lbl_age: "Age", lbl_weight: "Weight (kg)", lbl_goal: "Workout Goal",
        lbl_days: "Days per week", lbl_ex_count: "Exercises per workout",
        opt_power: "Power & Density (Powerlifting)", opt_hyper: "Hypertrophy (Bodybuilding)",
        opt_func: "Functional & Speed", opt_health: "Tone & Longevity",
        btn_start: "Create Program", calib_title: "Strength Calibration",
        calib_desc: "Enter your 1-Rep Max (1RM) for these exercises.",
        btn_save_calib: "Ready, Start Workouts!", workout_title: "Today's Workout",
        btn_finish_workout: "Finish Workout", chart_title: "Weight Progress",
        prof_title: "My Profile", lbl_prof_lang: "App Language", btn_save_prof: "Save Changes",
        txt_nav_w: "Workout", txt_nav_c: "Calendar", txt_nav_p: "Profile",
        tip_elder: "⚠️ Mode 40+: increased rest periods, reduced joint-heavy axial loads.",
        tip_young: "🚀 Your body is young and full of energy. Push to maximum capacity!",
        alert_fill: "Please fill in all fields correctly.", alert_saved: "Settings successfully saved!",
        set: "Set", req: "Plan", fact: "Fact", cal_screen_title: "Workout Calendar",
        btn_swap: "🔄 Replace", modal_title: "Replace Exercise", modal_select_label: "Select alternative:",
        modal_calib_label: "Enter your 1RM for the new exercise (kg):", modal_btn_ok: "Replace permanently", modal_btn_cancel: "Cancel",
        total_strength: "Total Strength Score",
        
        ex_bench: "Bench Press", ex_bench_dumbbells: "Dumbbell Bench Press", ex_pushups_weighted: "Weighted Dips",
        ex_squat: "Barbell Squats", ex_legpress: "Leg Press", ex_goblet_squat: "Kettlebell Goblet Squats",
        ex_deadlift: "Classic Deadlift", ex_deadlift_romanian: "Romanian Deadlift", ex_hyperext_weighted: "Weighted Hyperextensions",
        ex_overhead: "Overhead Barbell Press", ex_overhead_dumbbells: "Seated Dumbbell Press", ex_lateral_raises: "Dumbbell Lateral Raises",
        ex_pullup: "Pull-ups", ex_lat_pulldown: "Lat Pulldown", ex_rows: "Barbell Rows", ex_tbar_rows: "T-Bar Rows",
        ex_kettlebell: "Kettlebell Swings", ex_dumbbell_snatch: "Single Arm Dumbbell Snatch",
        ex_boxjump: "Box Jumps", ex_stepups: "Platform Step-ups", ex_pushups: "Explosive Push-ups",
        ex_bench_press_light: "Speed Bench Press", ex_plank: "Dynamic Plank", ex_ab_roller: "Ab Roller Wheel",
        ex_lunge: "Dumbbell Lunges", ex_split_squat: "Bulgarian Split Squats", ex_hyperext: "Back Hyperextensions", ex_bird_dog: "Bird-Dog Exercise"
    }
};

const exerciseAlternatives = {
    'bench': ['bench', 'bench_dumbbells', 'pushups_weighted'], 'bench_dumbbells': ['bench', 'bench_dumbbells', 'pushups_weighted'], 'pushups_weighted': ['bench', 'bench_dumbbells', 'pushups_weighted'],
    'squat': ['squat', 'legpress', 'goblet_squat'], 'legpress': ['squat', 'legpress', 'goblet_squat'], 'goblet_squat': ['squat', 'legpress', 'goblet_squat'],
    'deadlift': ['deadlift', 'deadlift_romanian', 'hyperext_weighted'], 'deadlift_romanian': ['deadlift', 'deadlift_romanian', 'hyperext_weighted'], 'hyperext_weighted': ['deadlift', 'deadlift_romanian', 'hyperext_weighted'],
    'overhead': ['overhead', 'overhead_dumbbells', 'lateral_raises'], 'overhead_dumbbells': ['overhead', 'overhead_dumbbells', 'lateral_raises'], 'lateral_raises': ['overhead', 'overhead_dumbbells', 'lateral_raises'],
    'pullup': ['pullup', 'lat_pulldown'], 'lat_pulldown': ['pullup', 'lat_pulldown'], 'rows': ['rows', 'tbar_rows'], 'tbar_rows': ['rows', 'tbar_rows'],
    'kettlebell': ['kettlebell', 'dumbbell_snatch'], 'dumbbell_snatch': ['kettlebell', 'dumbbell_snatch'], 'boxjump': ['boxjump', 'stepups'], 'stepups': ['boxjump', 'stepups'],
    'pushups': ['pushups', 'bench_press_light'], 'bench_press_light': ['pushups', 'bench_press_light'], 'plank': ['plank', 'ab_roller'], 'ab_roller': ['plank', 'ab_roller'],
    'lunge': ['lunge', 'split_squat'], 'split_squat': ['lunge', 'split_squat'], 'hyperext': ['hyperext', 'bird_dog'], 'bird_dog': ['hyperext', 'bird_dog']
};

let appState = {
    lang: 'ru',
    user: { age: 30, weight: 75, goal: 'power', days: 3, exCount: 4 },
    activeExercises: [],
    oneRepMax: {},
    workingWeights: {},
    history: []
};

let chartInstance = null;
let currentSwappingIndex = null;
let activeChartMode = 'total'; // 'total' или конкретный ID упражнения

window.onload = function() {
    const saved = localStorage.getItem('ai_coach_v5_auto');
    if (saved) {
        appState = JSON.parse(saved);
        changeLanguage(appState.lang);
        document.getElementById('app-nav').style.display = 'flex';
        switchTab('workout');
    } else {
        changeLanguage('ru');
        document.getElementById('screen-welcome').classList.add('active');
    }
};

function saveToStorage() {
    localStorage.setItem('ai_coach_v5_auto', JSON.stringify(appState));
}

function changeLanguage(lang) {
    appState.lang = lang;
    const t = langData[lang];
    if(!t) return;
    
    document.getElementById('welcome-sub').innerText = t.welcome_sub;
    document.getElementById('lbl-age').innerText = t.lbl_age;
    document.getElementById('lbl-weight').innerText = t.lbl_weight;
    document.getElementById('lbl-goal').innerText = t.lbl_goal;
    document.getElementById('lbl-days').innerText = t.lbl_days;
    document.getElementById('lbl-ex-count').innerText = t.lbl_ex_count;
    document.getElementById('opt-power').innerText = t.opt_power;
    document.getElementById('opt-hyper').innerText = t.opt_hyper;
    document.getElementById('opt-func').innerText = t.opt_func;
    document.getElementById('opt-health').innerText = t.opt_health;
    document.getElementById('btn-start').innerText = t.btn_start;

    document.getElementById('calib-title').innerText = t.calib_title;
    document.getElementById('calib-desc').innerText = t.calib_desc;
    document.getElementById('btn-save-calib').innerText = t.btn_save_calib;
    document.getElementById('workout-title').innerText = t.workout_title;
    document.getElementById('btn-finish-workout').innerText = t.btn_finish_workout;
    document.getElementById('chart-title').innerText = t.chart_title;
    document.getElementById('cal-screen-title').innerText = t.cal_screen_title;

    document.getElementById('prof-title').innerText = t.prof_title;
    document.getElementById('lbl-prof-lang').innerText = t.lbl_prof_lang;
    document.getElementById('lbl-prof-age').innerText = t.lbl_prof_age;
    document.getElementById('lbl-prof-weight').innerText = t.lbl_prof_weight;
    document.getElementById('lbl-prof-goal').innerText = t.lbl_prof_goal;
    document.getElementById('opt-p2').innerText = t.opt_power;
    document.getElementById('opt-h2').innerText = t.opt_hyper;
    document.getElementById('opt-f2').innerText = t.opt_func;
    document.getElementById('opt-he2').innerText = t.opt_health;
    document.getElementById('btn-save-prof').innerText = t.btn_save_prof;

    document.getElementById('txt-nav-w').innerText = t.txt_nav_w;
    document.getElementById('txt-nav-c').innerText = t.txt_nav_c;
    document.getElementById('txt-nav-p').innerText = t.txt_nav_p;

    document.getElementById('modal-title').innerText = t.modal_title;
    document.getElementById('modal-select-label').innerText = t.modal_select_label;
    document.getElementById('modal-calib-label').innerText = t.modal_calib_label;
    document.getElementById('modal-btn-ok').innerText = t.modal_btn_ok;
    document.getElementById('modal-btn-cancel').innerText = t.modal_btn_cancel;
}

const defaultPool = {
    power: ['bench', 'squat', 'deadlift', 'overhead'],
    hypertrophy: ['pullup', 'bench', 'rows', 'squat'],
    functional: ['kettlebell', 'boxjump', 'pushups', 'plank'],
    health: ['lunge', 'pullup', 'pushups', 'hyperext']
};

function submitRegistration() {
    const age = parseInt(document.getElementById('reg-age').value);
    const weight = parseFloat(document.getElementById('reg-weight').value);
    const goal = document.getElementById('reg-goal').value;
    const days = parseInt(document.getElementById('reg-days').value);
    const exCount = parseInt(document.getElementById('reg-ex-count').value);

    if (!age || !weight) { alert(langData[appState.lang].alert_fill); return; }
    appState.user = { age, weight, goal, days, exCount };
    appState.activeExercises = [...defaultPool[goal]].slice(0, exCount);

    document.getElementById('screen-welcome').classList.remove('active');
    buildCalibrationScreen();
}

function buildCalibrationScreen() {
    document.getElementById('screen-calibration').classList.add('active');
    const container = document.getElementById('calibration-fields');
    container.innerHTML = '';

    appState.activeExercises.forEach(exKey => {
        const div = document.createElement('div');
        div.className = 'form-group';
        div.innerHTML = `
            <label><strong>${langData[appState.lang]['ex_' + exKey]}</strong> - 1ПМ (кг)</label>
            <input type="number" class="calib-input" data-ex="${exKey}" value="60">
        `;
        container.appendChild(div);
    });
}

function submitCalibration() {
    const inputs = document.querySelectorAll('.calib-input');
    let pct = appState.user.goal === 'power' ? 0.82 : (appState.user.age >= 40 ? 0.65 : 0.75);

    inputs.forEach(input => {
        const exKey = input.getAttribute('data-ex');
        const val = parseFloat(input.value) || 0;
        appState.oneRepMax[exKey] = val;
        appState.workingWeights[exKey] = Math.round(val * pct * 2) / 2; 
    });

    document.getElementById('screen-calibration').classList.remove('active');
    document.getElementById('app-nav').style.display = 'flex';
    saveToStorage();
    switchTab('workout');
}

function switchTab(tabName) {
    document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
    document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));

    document.getElementById(`screen-${tabName}`).classList.add('active');
    document.getElementById(`nav-${tabName}`).classList.add('active');

    if (tabName === 'workout') renderWorkout();
    if (tabName === 'calendar') renderCalendarAndAnalytics();
    if (tabName === 'profile') loadProfileData();
}

function renderWorkout() {
    const t = langData[appState.lang];
    document.getElementById('coach-advice').innerText = appState.user.age >= 40 ? t.tip_elder : t.tip_young;

    const container = document.getElementById('workout-exercises');
    container.innerHTML = '';

    let targetReps = appState.user.goal === 'power' ? 5 : (appState.user.goal === 'hypertrophy' ? 10 : 12);
    let targetSets = appState.user.age >= 40 ? 3 : 4;

    appState.activeExercises.forEach((exKey, index) => {
        const curWeight = appState.workingWeights[exKey] || 0;
        const iconType = exerciseIconsMap[exKey] || 'barbell';
        const exCard = document.createElement('div');
        exCard.className = 'ex-card';
        
        let setsHtml = '';
        for(let s = 1; s <= targetSets; s++) {
            setsHtml += `
                <div class="set-row">
                    <span class="set-label">${t.set} ${s}</span>
                    <span style="font-size:0.85rem; color:var(--accent-color);">${t.req}: ${curWeight}кг х ${targetReps}</span>
                    <div style="display:flex; gap:4px;">
                        <input type="number" class="fact-w" data-ex="${exKey}" data-set="${s}" value="${curWeight}">
                        <input type="number" class="fact-r" data-ex="${exKey}" data-set="${s}" value="${targetReps}">
                    </div>
                </div>
            `;
        }

        exCard.innerHTML = `
            <div class="ex-header">
                <div class="ex-title-container">
                    <div class="ex-icon">${iconsSVG[iconType]}</div>
                    <span class="ex-title">${t['ex_' + exKey]}</span>
                </div>
                <button class="change-btn" onclick="openSwapModal(${index}, '${exKey}')">${t.btn_swap}</button>
            </div>
            <div class="ex-desc">${t['desc_' + exKey]}</div>
            <div>${setsHtml}</div>
        `;
        container.appendChild(exCard);
    });
}

function openSwapModal(index, exKey) {
    currentSwappingIndex = index;
    const alternatives = exerciseAlternatives[exKey] || [exKey];
    const select = document.getElementById('modal-select-options');
    select.innerHTML = '';

    alternatives.forEach(altKey => {
        const opt = document.createElement('option');
        opt.value = altKey;
        opt.innerText = langData[appState.lang]['ex_' + altKey];
        if (altKey === exKey) opt.selected = true;
        select.appendChild(opt);
    });

    const chosenEx = select.value;
    document.getElementById('modal-new-1rm').value = appState.oneRepMax[chosenEx] || 60;
    select.onchange = function() { document.getElementById('modal-new-1rm').value = appState.oneRepMax[this.value] || 60; };

    document.getElementById('exercise-modal').style.display = 'flex';
}

function closeModal() { document.getElementById('exercise-modal').style.display = 'none'; }

function confirmExerciseSwap() {
    const select = document.getElementById('modal-select-options');
    const newExKey = select.value;
    const new1RM = parseFloat(document.getElementById('modal-new-1rm').value) || 0;

    appState.oneRepMax[newExKey] = new1RM;
    let pct = appState.user.goal === 'power' ? 0.82 : (appState.user.age >= 40 ? 0.65 : 0.75);
    appState.workingWeights[newExKey] = Math.round(new1RM * pct * 2) / 2;
    appState.activeExercises[currentSwappingIndex] = newExKey;

    saveToStorage(); closeModal(); renderWorkout();
}

// АВТОМАТИЧЕСКИЙ АНАЛИЗ РЕЗУЛЬТАТОВ ТРЕНИРОВКИ
function finishWorkout() {
    let targetReps = appState.user.goal === 'power' ? 5 : (appState.user.goal === 'hypertrophy' ? 10 : 12);
    let targetSets = appState.user.age >= 40 ? 3 : 4;
    
    const today = new Date();
    const dateStr = today.getFullYear() + '-' + String(today.getMonth()+1).padStart(2, '0') + '-' + String(today.getDate()).padStart(2, '0');

    let totalPlannedVolumeReps = 0;
    let totalDoneVolumeReps = 0;

    let workoutRecord = { date: dateStr, data: {} };

    appState.activeExercises.forEach(exKey => {
        let totalPlannedReps = targetSets * targetReps;
        let totalDoneReps = 0;
        let avgWeight = 0;

        for(let s = 1; s <= targetSets; s++) {
            const wInput = document.querySelector(`.fact-w[data-ex="${exKey}"][data-set="${s}"]`);
            const rInput = document.querySelector(`.fact-r[data-ex="${exKey}"][data-set="${s}"]`);
            const doneReps = parseInt(rInput.value) || 0;
            totalDoneReps += doneReps;
            avgWeight += parseFloat(wInput.value) || 0;
        }
        avgWeight = avgWeight / targetSets;
        workoutRecord.data[exKey] = avgWeight;

        totalPlannedVolumeReps += totalPlannedReps;
        totalDoneVolumeReps += totalDoneReps;

        let oldWeight = appState.workingWeights[exKey] || 0;
        if (totalDoneReps >= totalPlannedReps) {
            appState.workingWeights[exKey] = Math.round((oldWeight * 1.025) * 2) / 2;
        } else if (totalDoneReps < totalPlannedReps * 0.8) {
            appState.workingWeights[exKey] = Math.round((oldWeight * 0.95) * 2) / 2;
        }
    });

    // АВТО-ОЦЕНКА: Сравнение сделанного объёма с запланированным
    const performancePct = totalDoneVolumeReps / totalPlannedVolumeReps;
    if (performancePct >= 1.0) {
        workoutRecord.rating = 'good'; // Отлично
    } else if (performancePct >= 0.8) {
        workoutRecord.rating = 'normal'; // Средне
    } else {
        workoutRecord.rating = 'bad'; // Тяжело/Плохо
    }

    appState.history = appState.history.filter(h => h.date !== dateStr);
    appState.history.push(workoutRecord);
    saveToStorage();
    
    alert(appState.lang === 'ru' ? 'Завершено! ИИ проанализировал ваши показатели в Календаре.' : 'Completed! AI rated your workout volume in Calendar.');
    switchTab('calendar');
}

// ================= КАЛЕНДАРЬ И ИНТЕРАКТИВНЫЙ ГРАФИК =================
function renderCalendarAndAnalytics() {
    const container = document.getElementById('calendar-container');
    container.innerHTML = '';
    const now = new Date();
    const currentYear = now.getFullYear();
    const currentMonth = now.getMonth();

    const monthNames = {
        ru: ["Январь", "Февраль", "Март", "Апрель", "Май", "Июнь", "Июль", "Август", "Сентябрь", "Октябрь", "Ноябрь", "Декабрь"],
        en: ["January", "February", "March", "April", "May", "June", "July", "August", "September", "October", "November", "December"]
    };
    const dayNames = {
        ru: ["Пн", "Вт", "Ср", "Чт", "Пт", "Сб", "Вс"], en: ["Mo", "Tu", "We", "Th", "Fr", "Sa", "Su"]
    };

    document.getElementById('calendar-month-year').innerText = `${monthNames[appState.lang][currentMonth]} ${currentYear}`;

    dayNames[appState.lang].forEach(name => {
        const d = document.createElement('div'); d.className = 'calendar-day-name'; d.innerText = name; container.appendChild(d);
    });

    const firstDayIndex = new Date(currentYear, currentMonth, 1).getDay();
    const startOffset = firstDayIndex === 0 ? 6 : firstDayIndex - 1; 
    const daysInMonth = new Date(currentYear, currentMonth + 1, 0).getDate();

    for (let i = 0; i < startOffset; i++) { container.appendChild(document.createElement('div')); }

    const workoutSchedulePattern = appState.user.days === 2 ? [1, 4] : (appState.user.days === 3 ? [0, 2, 4] : [0, 2, 4, 5]);

    for (let day = 1; day <= daysInMonth; day++) {
        const cell = document.createElement('div'); cell.className = 'calendar-cell'; cell.innerText = day;
        const dateStr = `${currentYear}-${String(currentMonth+1).padStart(2, '0')}-${String(day).padStart(2, '0')}`;
        const doneWorkout = appState.history.find(h => h.date === dateStr);
        
        if (day === now.getDate()) cell.classList.add('today');

        if (doneWorkout) {
            if (doneWorkout.rating === 'good') { cell.classList.add('done-good'); cell.innerHTML += `<span class="cell-emoji">🔥</span>`; }
            if (doneWorkout.rating === 'normal') { cell.classList.add('done-normal'); cell.innerHTML += `<span class="cell-emoji">😐</span>`; }
            if (doneWorkout.rating === 'bad') { cell.classList.add('done-bad'); cell.innerHTML += `<span class="cell-emoji">😞</span>`; }
        } else if (day >= now.getDate()) {
            const testDate = new Date(currentYear, currentMonth, day);
            let dayOfWeek = testDate.getDay() === 0 ? 6 : testDate.getDay() - 1;
            if (workoutSchedulePattern.includes(dayOfWeek)) cell.classList.add('future-workout');
        }
        container.appendChild(cell);
    }

    buildChartSelectors();
    renderChart();
}

// Генерация кнопок для выбора линий на графике
function buildChartSelectors() {
    const area = document.getElementById('chart-buttons-area');
    area.innerHTML = '';
    const t = langData[appState.lang];

    // Кнопка общей шкалы силы
    const totalBtn = document.createElement('button');
    totalBtn.className = `chart-select-btn total-btn ${activeChartMode === 'total' ? 'active' : ''}`;
    totalBtn.innerText = `📈 ${t.total_strength}`;
    totalBtn.onclick = () => { activeChartMode = 'total'; buildChartSelectors(); renderChart(); };
    area.appendChild(totalBtn);

    // Кнопки по отдельным упражнениям из текущего плана
    appState.activeExercises.forEach(exKey => {
        const btn = document.createElement('button');
        btn.className = `chart-select-btn ${activeChartMode === exKey ? 'active' : ''}`;
        btn.innerText = t['ex_' + exKey] || exKey;
        btn.onclick = () => { activeChartMode = exKey; buildChartSelectors(); renderChart(); };
        area.appendChild(btn);
    });
}

function renderChart() {
    if(appState.history.length === 0) return;
    
    const labels = appState.history.map(h => h.date.split('-').slice(1).reverse().join('.'));
    let dataPoints = [];
    let labelTitle = "";
    let color = '#00e676';

    if (activeChartMode === 'total') {
        // РАСЧЁТ ОБЩЕЙ ШКАЛЫ СИЛЫ: средний вес всех упражнений за тренировку, нормированный на вес пользователя
        labelTitle = langData[appState.lang].total_strength;
        color = '#0a84ff';
        dataPoints = appState.history.map(h => {
            let sum = 0;
            let count = 0;
            for (let key in h.data) {
                sum += h.data[key];
                count++;
            }
            let avg = count > 0 ? (sum / count) : 0;
            // Переводим в относительный индекс силы (процент от веса тела)
            return Math.round((avg / (appState.user.weight || 70)) * 100);
        });
    } else {
        // Конкретное выбранное упражнение
        labelTitle = langData[appState.lang]['ex_' + activeChartMode];
        dataPoints = appState.history.map(h => h.data[activeChartMode] || 0);
    }

    if (chartInstance) chartInstance.destroy();

    const ctx = document.getElementById('progressChart').getContext('2d');
    chartInstance = new Chart(ctx, {
        type: 'line',
        data: {
            labels: labels,
            datasets: [{
                label: labelTitle,
                data: dataPoints,
                borderColor: color,
                backgroundColor: color === '#0a84ff' ? 'rgba(10, 132, 255, 0.1)' : 'rgba(0, 230, 118, 0.1)',
                borderWidth: 3, tension: 0.2, fill: true
            }]
        },
        options: {
            responsive: true, maintainAspectRatio: false,
            scales: {
                y: { 
                    grid: { color: '#2c2c35' }, 
                    ticks: { color: '#8e8e93' },
                    title: { display: true, text: activeChartMode === 'total' ? '%' : 'кг', color: '#8e8e93' }
                },
                x: { grid: { color: '#2c2c35' }, ticks: { color: '#8e8e93' } }
            },
            plugins: { legend: { labels: { color: '#fff' } } }
        }
    });
}

function loadProfileData() {
    document.getElementById('prof-lang').value = appState.lang;
    document.getElementById('prof-age').value = appState.user.age;
    document.getElementById('prof-weight').value = appState.user.weight;
    document.getElementById('prof-goal').value = appState.user.goal;
}

function updateProfileLanguage(lang) { changeLanguage(lang); loadProfileData(); }

function saveProfileChanges() {
    const age = parseInt(document.getElementById('prof-age').value);
    const weight = parseFloat(document.getElementById('prof-weight').value);
    const goal = document.getElementById('prof-goal').value;

    if (!age || !weight) { alert(langData[appState.lang].alert_fill); return; }

    const isGoalChanged = (appState.user.goal !== goal);
    appState.user.age = age;
    appState.user.weight = weight;
    appState.user.goal = goal;

    if (isGoalChanged) {
        appState.activeExercises = [...defaultPool[goal]].slice(0, appState.user.exCount);
        saveToStorage();
        document.getElementById('screen-profile').classList.remove('active');
        buildCalibrationScreen();
    } else {
        saveToStorage();
        alert(langData[appState.lang].alert_saved);
        switchTab('workout');
    }
}
</script>
</body>
</html>

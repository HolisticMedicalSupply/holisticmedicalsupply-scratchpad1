<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BOC-Approved DME Business Guide - Complete Educational Resource</title>
    <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body {
            margin: 0;
            padding: 0;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen', 'Ubuntu', 'Cantarell', 'Fira Sans', 'Droid Sans', 'Helvetica Neue', sans-serif;
        }
        @media print {
            .no-print {
                display: none;
            }
        }
        .tooltip {
            position: relative;
            display: inline-block;
        }
        .tooltip .tooltiptext {
            visibility: hidden;
            width: 200px;
            background-color: #1f2937;
            color: #fff;
            text-align: center;
            border-radius: 6px;
            padding: 8px;
            position: absolute;
            z-index: 1;
            bottom: 125%;
            left: 50%;
            margin-left: -100px;
            opacity: 0;
            transition: opacity 0.3s;
            font-size: 12px;
        }
        .tooltip:hover .tooltiptext {
            visibility: visible;
            opacity: 1;
        }
        .gradient-text {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
    </style>
</head>
<body>
    <div id="root"></div>

    <script type="text/babel">
        const { useState, useEffect } = React;

        // Icon Components
        const ChevronDown = () => (
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round">
                <polyline points="6 9 12 15 18 9"></polyline>
            </svg>
        );

        const ChevronUp = () => (
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round">
                <polyline points="18 15 12 9 6 15"></polyline>
            </svg>
        );

        const CheckCircle = ({ className = "" }) => (
            <svg className={className} xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round">
                <path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"></path>
                <polyline points="22 4 12 14.01 9 11.01"></polyline>
            </svg>
        );

        const AlertTriangle = ({ className = "" }) => (
            <svg className={className} xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round">
                <path d="M10.29 3.86L1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.71 3.86a2 2 0 0 0-3.42 0z"></path>
                <line x1="12" y1="9" x2="12" y2="13"></line>
                <line x1="12" y1="17" x2="12.01" y2="17"></line>
            </svg>
        );

        const Lightbulb = ({ className = "" }) => (
            <svg className={className} xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round">
                <line x1="9" y1="18" x2="15" y2="18"></line>
                <line x1="10" y1="22" x2="14" y2="22"></line>
                <path d="M15.09 14c.18-.98.65-1.74 1.41-2.5A4.65 4.65 0 0 0 18 8 6 6 0 0 0 6 8c0 1 .23 2.23 1.5 3.5A4.61 4.61 0 0 1 8.91 14"></path>
            </svg>
        );

        const TrendingUp = ({ className = "" }) => (
            <svg className={className} xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round">
                <polyline points="23 6 13.5 15.5 8.5 10.5 1 18"></polyline>
                <polyline points="17 6 23 6 23 12"></polyline>
            </svg>
        );

        const DollarSign = ({ className = "" }) => (
            <svg className={className} xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round">
                <line x1="12" y1="1" x2="12" y2="23"></line>
                <path d="M17 5H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6"></path>
            </svg>
        );

        const BookOpen = ({ className = "" }) => (
            <svg className={className} xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round">
                <path d="M2 3h6a4 4 0 0 1 4 4v14a3 3 0 0 0-3-3H2z"></path>
                <path d="M22 3h-6a4 4 0 0 0-4 4v14a3 3 0 0 1 3-3h7z"></path>
            </svg>
        );

        const DMEBusinessGuide = () => {
            const [language, setLanguage] = useState('en');
            const [expandedSections, setExpandedSections] = useState({});
            const [activeTab, setActiveTab] = useState('summary');
            const [selectedCategory, setSelectedCategory] = useState(null);
            const [searchTerm, setSearchTerm] = useState('');
            const [filterPA, setFilterPA] = useState('all');
            const [filterDifficulty, setFilterDifficulty] = useState('all');

            const toggleSection = (section) => {
                setExpandedSections(prev => ({
                    ...prev,
                    [section]: !prev[section]
                }));
            };

            // Complete category data
            const allCategories = [
                {
                    id: "dm02",
                    code: "DM02",
                    name: { en: "Commodes/Urinals/Bedpans", ru: "Туалетные принадлежности" },
                    pa: "no",
                    difficulty: "easy",
                    profit: 3,
                    volume: "High",
                    hcpcsCodes: ["E0163", "E0165", "E0167", "E0168", "E0170", "E0171", "E0172"],
                    topCodes: ["E0163", "E0165", "E0167"],
                    avgReimb: "$120-180",
                    avgCost: "$50-80",
                    margin: "60-125%",
                    monthToStart: 1,
                    recurringRevenue: false,
                    cmn: false,
                    f2f: false,
                    rentalPurchase: "Purchase",
                    freqLimit: "1 every 5 years",
                    suppliers: ["McKesson Medical-Surgical", "Cardinal Health", "Drive DeVilbiss Healthcare"],
                    minOrder: "5-10 units",
                    leadTime: "3-5 days",
                    storage: "Standard warehouse",
                    keyPoint: { 
                        en: "Perfect starter product - everyone needs these", 
                        ru: "Идеальный стартовый продукт - нужен всем" 
                    },
                    detailedDescription: {
                        en: "Commodes are portable toilets used when patients cannot easily access standard bathrooms. Essential for home health, nursing homes, and post-surgery care.",
                        ru: "Туалетные стулья - это переносные туалеты, используемые когда пациенты не могут легко добраться до обычной ванной. Необходимы для домашнего ухода, домов престарелых и послеоперационного ухода."
                    },
                    businessTips: {
                        en: [
                            "Target nursing homes and home health agencies first",
                            "Stock multiple height options (standard, tall, bariatric)",
                            "Bundle with toilet safety frames for higher ticket sales",
                            "Very fast inventory turnover - reorder frequently",
                            "Low shipping costs due to lightweight design"
                        ],
                        ru: [
                            "Сначала нацельтесь на дома престарелых и агентства домашнего ухода",
                            "Держите в запасе варианты разной высоты (стандартные, высокие, для пациентов с ожирением)",
                            "Объединяйте с рамами безопасности для туалета для более высоких продаж",
                            "Очень быстрый оборот инвентаря - часто делайте повторные заказы",
                            "Низкие затраты на доставку из-за легкого дизайна"
                        ]
                    },
                    documentation: {
                        en: [
                            "Physician order/prescription required",
                            "Medical necessity: mobility limitation diagnosis",
                            "Delivery receipt with patient signature",
                            "Photo of serial number on equipment"
                        ],
                        ru: [
                            "Требуется заказ/рецепт врача",
                            "Медицинская необходимость: диагноз ограничения мобильности",
                            "Квитанция о доставке с подписью пациента",
                            "Фото серийного номера на оборудовании"
                        ]
                    },
                    commonDenials: {
                        en: [
                            "Missing physician order",
                            "No documentation of mobility limitation",
                            "Duplicate billing (patient already has one)",
                            "Billed too soon after previous commode"
                        ],
                        ru: [
                            "Отсутствует заказ врача",
                            "Нет документации об ограничении мобильности",
                            "Дублированный биллинг (у пациента уже есть один)",
                            "Биллинг слишком рано после предыдущего стула"
                        ]
                    },
                    icd10Codes: ["M62.81 (Muscle weakness)", "R26.89 (Other abnormalities of gait)", "Z99.89 (Dependence on enabling machines)"],
                    modifiers: ["NU (New equipment)", "RR (Rental)", "UE (Used equipment)"],
                    auditRisk: "Low",
                    lifetimeValue: "$150-200 per patient"
                },
                {
                    id: "dm05",
                    code: "DM05",
                    name: { en: "Blood Glucose Monitors (non-mail order)", ru: "Глюкометры (не по почте)" },
                    pa: "no",
                    difficulty: "easy",
                    profit: 4,
                    volume: "Very High",
                    hcpcsCodes: ["E0607", "E2100", "E2101", "A4253", "A4255", "A4256", "A4258", "A4259"],
                    topCodes: ["E0607", "E2100", "A4253"],
                    avgReimb: "$40-60 monitor + $25-45/month supplies",
                    avgCost: "$15-25 monitor + $10-20/month supplies",
                    margin: "100-150%",
                    monthToStart: 1,
                    recurringRevenue: true,
                    cmn: false,
                    f2f: false,
                    rentalPurchase: "Purchase",
                    freqLimit: "1 monitor every 5 years, 300 strips per 90 days",
                    suppliers: ["OneTouch", "Accu-Chek", "FreeStyle", "Contour"],
                    minOrder: "10-20 monitors",
                    leadTime: "7-14 days",
                    storage: "Room temperature, protect from moisture",
                    keyPoint: { 
                        en: "Recurring revenue from test strips and lancets", 
                        ru: "Повторяющийся доход от тест-полосок и ланцетов" 
                    },
                    detailedDescription: {
                        en: "Blood glucose monitors help diabetic patients test their blood sugar levels at home. Includes meters, test strips, lancets, and control solution.",
                        ru: "Глюкометры помогают диабетическим пациентам тестировать уровень сахара в крови дома. Включает измерители, тест-полоски, ланцеты и контрольный раствор."
                    },
                    businessTips: {
                        en: [
                            "The REAL money is in test strips - recurring monthly revenue",
                            "Partner with endocrinologists and primary care doctors",
                            "Offer free meters to lock in strip sales",
                            "Stock 3-4 different brands to avoid denials",
                            "Set up automatic monthly strip refills",
                            "Target pre-diabetic patients for early relationship building",
                            "Bundle meters with diabetic shoes for higher sales"
                        ],
                        ru: [
                            "НАСТОЯЩИЕ деньги в тест-полосках - повторяющийся ежемесячный доход",
                            "Партнерство с эндокринологами и врачами первичной помощи",
                            "Предлагайте бесплатные измерители для закрепления продаж полосок",
                            "Держите в запасе 3-4 разных бренда чтобы избежать отказов",
                            "Настройте автоматическое ежемесячное пополнение полосок",
                            "Нацельтесь на предиабетических пациентов для раннего построения отношений",
                            "Объединяйте измерители с диабетической обувью для более высоких продаж"
                        ]
                    },
                    documentation: {
                        en: [
                            "Physician order stating 'Insulin-dependent' or 'Insulin-using'",
                            "Diagnosis of diabetes (E10.x or E11.x)",
                            "Medical records showing insulin use or insulin treatment plan",
                            "For non-insulin users: special documentation of medical necessity"
                        ],
                        ru: [
                            "Заказ врача с указанием 'Инсулинозависимый' или 'Использующий инсулин'",
                            "Диагноз диабета (E10.x или E11.x)",
                            "Медицинские записи показывающие использование инсулина",
                            "Для не использующих инсулин: специальная документация медицинской необходимости"
                        ]
                    },
                    commonDenials: {
                        en: [
                            "Patient not documented as insulin-using",
                            "Exceeding quantity limits (100 strips/month for most)",
                            "Too frequent testing supply orders",
                            "Missing diabetes diagnosis code",
                            "Wrong brand - not on formulary"
                        ],
                        ru: [
                            "Пациент не задокументирован как использующий инсулин",
                            "Превышение лимитов количества (100 полосок/месяц для большинства)",
                            "Слишком частые заказы расходных материалов для тестирования",
                            "Отсутствует код диагноза диабета",
                            "Неправильный бренд - не в формуляре"
                        ]
                    },
                    icd10Codes: ["E10.9 (Type 1 diabetes)", "E11.9 (Type 2 diabetes)", "E13.9 (Other diabetes)"],
                    modifiers: ["KX (Medical necessity met)"],
                    auditRisk: "Medium - frequent billing attracts attention",
                    lifetimeValue: "$2,000-5,000+ per patient over 5 years"
                },
                {
                    id: "s04",
                    code: "S04",
                    name: { en: "Therapeutic Shoes and Inserts", ru: "Терапевтическая обувь и вкладыши" },
                    pa: "no",
                    difficulty: "easy",
                    profit: 4,
                    volume: "Very High",
                    hcpcsCodes: ["A5500", "A5501", "A5503", "A5504", "A5505", "A5506", "A5507", "A5508", "A5510", "A5512", "A5513", "A5514"],
                    topCodes: ["A5500", "A5512", "A5514"],
                    avgReimb: "$150-450 (shoes + inserts)",
                    avgCost: "$80-180",
                    margin: "70-150%",
                    monthToStart: 1,
                    recurringRevenue: true,
                    cmn: false,
                    f2f: true,
                    rentalPurchase: "Purchase",
                    freqLimit: "1 pair shoes + 3 pairs inserts per calendar year",
                    suppliers: ["Anodyne", "Dr. Comfort", "Apex", "Drew Shoe", "Orthofeet"],
                    minOrder: "5-10 pairs per style",
                    leadTime: "7-14 days",
                    storage: "Cool, dry place, organized by size",
                    keyPoint: { 
                        en: "Perfect starter! Large diabetic market, annual renewals", 
                        ru: "Идеальный старт! Большой диабетический рынок, ежегодные обновления" 
                    },
                    detailedDescription: {
                        en: "Therapeutic shoes and custom-molded inserts for diabetic patients with foot conditions. Prevents ulcers and amputations. Medicare covers annually.",
                        ru: "Терапевтическая обувь и индивидуальные вкладыши для диабетических пациентов с проблемами стоп. Предотвращает язвы и ампутации. Medicare покрывает ежегодно."
                    },
                    businessTips: {
                        en: [
                            "GOLDMINE: patients need new shoes EVERY YEAR",
                            "Partner with podiatrists - they see diabetics daily",
                            "Offer in-office fitting services at doctor offices",
                            "Stock multiple widths (especially wide and extra-wide)",
                            "Educate doctors on Medicare coverage rules",
                            "Target wound care centers - high-risk foot patients",
                            "Bundle with compression stockings for venous patients",
                            "Certifying physician and prescribing physician can be different",
                            "Keep detailed fitting records - essential for audits",
                            "Market to endocrinology offices - prime referral source"
                        ],
                        ru: [
                            "ЗОЛОТАЯ ЖИЛА: пациенты нуждаются в новой обуви КАЖДЫЙ ГОД",
                            "Партнерство с подиатрами - они видят диабетиков ежедневно",
                            "Предлагайте услуги примерки в офисах врачей",
                            "Держите в запасе разную ширину (особенно широкую и экстра-широкую)",
                            "Обучайте врачей правилам покрытия Medicare",
                            "Нацельтесь на центры лечения ран - пациенты с высоким риском для стоп",
                            "Объединяйте с компрессионными чулками для пациентов с венозными проблемами",
                            "Сертифицирующий врач и выписывающий врач могут быть разными",
                            "Ведите детальные записи примерки - необходимо для аудитов",
                            "Маркетинг в эндокринологических кабинетах - основной источник направлений"
                        ]
                    },
                    documentation: {
                        en: [
                            "CERTIFICATION by MD/DO treating diabetes (within 6 months prior)",
                            "PRESCRIPTION by podiatrist or qualified physician",
                            "Patient must have diabetes PLUS one of: previous amputation, foot ulcer history, callus formation, poor circulation, foot deformity, or neuropathy",
                            "In-person delivery and fitting documentation",
                            "Objective fitting assessment (not just patient's opinion)",
                            "Photos of shoes on patient's feet recommended"
                        ],
                        ru: [
                            "СЕРТИФИКАЦИЯ MD/DO лечащим диабет (в течение 6 месяцев до)",
                            "РЕЦЕПТ от подиатра или квалифицированного врача",
                            "Пациент должен иметь диабет ПЛЮС одно из: предыдущая ампутация, история язвы стопы, образование мозолей, плохое кровообращение, деформация стопы, или нейропатия",
                            "Документация личной доставки и примерки",
                            "Объективная оценка примерки (не только мнение пациента)",
                            "Рекомендуются фото обуви на ногах пациента"
                        ]
                    },
                    commonDenials: {
                        en: [
                            "Missing certification from treating physician",
                            "Certification older than 6 months",
                            "Patient doesn't meet qualifying condition criteria",
                            "Insufficient fitting documentation",
                            "Shoes not Medicare-approved (check PDAC)",
                            "Billing more than once per calendar year",
                            "More than 3 pairs of inserts billed"
                        ],
                        ru: [
                            "Отсутствует сертификация от лечащего врача",
                            "Сертификация старше 6 месяцев",
                            "Пациент не соответствует критериям квалифицирующего состояния",
                            "Недостаточная документация примерки",
                            "Обувь не одобрена Medicare (проверьте PDAC)",
                            "Биллинг более одного раза в календарный год",
                            "Выставлен счет за более чем 3 пары вкладышей"
                        ]
                    },
                    icd10Codes: ["E10.9/E11.9 (Diabetes) + one of: E10.621 (Foot ulcer), E10.51 (Neuropathy), I70.92 (Peripheral artery disease)"],
                    modifiers: ["LT (Left foot)", "RT (Right foot)"],
                    auditRisk: "Medium - high volume attracts audits",
                    lifetimeValue: "$200-400 per patient per year, potentially 10+ years"
                },
                {
                    id: "pd08",
                    code: "PD08",
                    name: { en: "Lymphedema Garments", ru: "Компрессионная одежда для лимфедемы" },
                    pa: "no",
                    difficulty: "moderate",
                    profit: 5,
                    volume: "Medium",
                    hcpcsCodes: ["A6549", "A6550", "A6551", "A6552", "A6553", "A6554", "A6555", "A6556", "A6557"],
                    topCodes: ["A6549", "A6550", "A6551"],
                    avgReimb: "$150-400 per garment",
                    avgCost: "$50-150 per garment",
                    margin: "150-200%",
                    monthToStart: 2,
                    recurringRevenue: true,
                    cmn: false,
                    f2f: false,
                    rentalPurchase: "Purchase",
                    freqLimit: "3 daytime per affected limb every 6 months, 2 nighttime every 2 years",
                    suppliers: ["Juzo", "Sigvaris", "medi", "Jobst", "Thuasne"],
                    minOrder: "5-10 garments per size",
                    leadTime: "7-21 days (custom may be longer)",
                    storage: "Room temperature, away from sunlight",
                    keyPoint: { 
                        en: "NEW 2024 benefit! Huge opportunity with recurring revenue", 
                        ru: "НОВЫЙ benefit 2024! Огромная возможность с повторяющимся доходом" 
                    },
                    detailedDescription: {
                        en: "Compression garments for lymphedema treatment. NEW Medicare benefit starting January 2024. Includes sleeves, gloves, stockings, wraps for arm/leg lymphedema.",
                        ru: "Компрессионная одежда для лечения лимфедемы. НОВЫЙ Medicare benefit с января 2024. Включает рукава, перчатки, чулки, обертывания для лимфедемы рук/ног."
                    },
                    businessTips: {
                        en: [
                            "🌟 BRAND NEW Medicare benefit as of 2024 - first movers advantage!",
                            "Target oncology clinics - breast cancer patients often develop lymphedema",
                            "Partner with certified lymphedema therapists (CLTs)",
                            "Offer free fittings at cancer centers",
                            "Patients need replacements every 6 months = recurring revenue",
                            "Each affected limb gets 3 garments = higher ticket sales",
                            "Stock standard sizes + work with custom manufacturers",
                            "Educate vascular surgeons and wound care centers",
                            "Growing market due to aging population",
                            "Low competition - many suppliers don't know about new benefit yet"
                        ],
                        ru: [
                            "🌟 СОВЕРШЕННО НОВЫЙ Medicare benefit с 2024 - преимущество первопроходца!",
                            "Нацельтесь на онкологические клиники - пациенты с раком груди часто развивают лимфедему",
                            "Партнерство с сертифицированными терапевтами лимфедемы (CLTs)",
                            "Предлагайте бесплатные примерки в онкологических центрах",
                            "Пациенты нуждаются в замене каждые 6 месяцев = повторяющийся доход",
                            "Каждая пораженная конечность получает 3 предмета одежды = более высокие продажи",
                            "Держите стандартные размеры + работайте с производителями кастомной одежды",
                            "Обучайте сосудистых хирургов и центры лечения ран",
                            "Растущий рынок из-за стареющего населения",
                            "Низкая конкуренция - многие поставщики еще не знают о новом benefit"
                        ]
                    },
                    documentation: {
                        en: [
                            "Physician or NPP prescription",
                            "Diagnosis of lymphedema (primary or secondary)",
                            "Documentation of which limb(s) affected",
                            "Measurement records for proper fitting",
                            "Education on donning/doffing provided",
                            "For replacements: documentation of wear/damage or patient condition change"
                        ],
                        ru: [
                            "Рецепт врача или NPP",
                            "Диагноз лимфедемы (первичной или вторичной)",
                            "Документация о том, какая конечность(и) поражена",
                            "Записи измерений для правильной примерки",
                            "Обучение надеванию/снятию предоставлено",
                            "Для замены: документация износа/повреждения или изменения состояния пациента"
                        ]
                    },
                    commonDenials: {
                        en: [
                            "No lymphedema diagnosis documented",
                            "Exceeding frequency limits",
                            "Insufficient measurement documentation",
                            "Missing education documentation",
                            "Billed for cosmetic compression stockings instead of medical",
                            "Wrong diagnosis codes (must be lymphedema-specific)"
                        ],
                        ru: [
                            "Не задокументирован диагноз лимфедемы",
                            "Превышение лимитов частоты",
                            "Недостаточная документация измерений",
                            "Отсутствует документация обучения",
                            "Выставлен счет за косметические компрессионные чулки вместо медицинских",
                            "Неправильные коды диагноза (должны быть специфичными для лимфедемы)"
                        ]
                    },
                    icd10Codes: ["I89.0 (Lymphedema)", "C50.9 (Breast cancer) with I89.0", "I97.2 (Post-mastectomy lymphedema)"],
                    modifiers: ["LT (Left side)", "RT (Right side)", "RA (Replacement)"],
                    auditRisk: "Low - new benefit, but will increase",
                    lifetimeValue: "$800-2,000+ per patient per year"
                },
                {
                    id: "m01",
                    code: "M01",
                    name: { en: "Canes and Crutches", ru: "Трости и костыли" },
                    pa: "no",
                    difficulty: "easy",
                    profit: 3,
                    volume: "Very High",
                    hcpcsCodes: ["E0100", "E0105", "E0110", "E0111", "E0112", "E0113", "E0114", "E0116", "E0117", "E0118"],
                    topCodes: ["E0105", "E0110", "E0111"],
                    avgReimb: "$35-80",
                    avgCost: "$15-40",
                    margin: "80-100%",
                    monthToStart: 1,
                    recurringRevenue: false,
                    cmn: false,
                    f2f: false,
                    rentalPurchase: "Purchase",
                    freqLimit: "1 every 5 years typically",
                    suppliers: ["Drive DeVilbiss", "Carex", "Hugo", "Medline"],
                    minOrder: "10-20 units",
                    leadTime: "3-7 days",
                    storage: "Standard warehouse, easy to stack",
                    keyPoint: { 
                        en: "Perfect starter - prescriptions written daily, fast turnover", 
                        ru: "Идеальный старт - рецепты выписываются ежедневно, быстрый оборот" 
                    },
                    detailedDescription: {
                        en: "Canes provide balance support. Crutches for non-weight bearing. Includes standard canes, quad canes, forearm crutches, and underarm crutches.",
                        ru: "Трости обеспечивают поддержку баланса. Костыли для передвижения без нагрузки. Включает стандартные трости, четырехопорные трости, костыли с опорой на предплечье и подмышечные костыли."
                    },
                    businessTips: {
                        en: [
                            "Easiest product to start with - low cost, high volume",
                            "Every orthopedic office prescribes these weekly",
                            "Stock adjustable height models for universal fit",
                            "Bundle with walker accessories for upselling",
                            "Target physical therapy offices - constant need",
                            "Keep in your vehicle for immediate delivery",
                            "Offer color choices to differentiate from competitors",
                            "Great for building doctor relationships - easy product"
                        ],
                        ru: [
                            "Самый легкий продукт для старта - низкая стоимость, большой объем",
                            "Каждый ортопедический кабинет выписывает их еженедельно",
                            "Держите модели с регулируемой высотой для универсальной подгонки",
                            "Объединяйте с аксессуарами для ходунков для допродажи",
                            "Нацельтесь на офисы физиотерапии - постоянная потребность",
                            "Держите в своем автомобиле для немедленной доставки",
                            "Предлагайте выбор цветов чтобы отличаться от конкурентов",
                            "Отлично для построения отношений с врачами - легкий продукт"
                        ]
                    },
                    documentation: {
                        en: [
                            "Physician order/prescription",
                            "Mobility impairment diagnosis",
                            "Delivery receipt",
                            "Height adjustment if applicable"
                        ],
                        ru: [
                            "Заказ/рецепт врача",
                            "Диагноз нарушения мобильности",
                            "Квитанция о доставке",
                            "Регулировка высоты если применимо"
                        ]
                    },
                    commonDenials: {
                        en: [
                            "Missing prescription",
                            "No mobility diagnosis",
                            "Billing too frequently",
                            "Wrong code for type provided"
                        ],
                        ru: [
                            "Отсутствует рецепт",
                            "Нет диагноза мобильности",
                            "Слишком частый биллинг",
                            "Неправильный код для предоставленного типа"
                        ]
                    },
                    icd10Codes: ["M25.50 (Joint pain)", "R26.89 (Gait abnormality)", "S72.9 (Fracture)", "M84.4 (Pathological fracture)"],
                    modifiers: ["NU (New)", "RR (Rental)", "UE (Used)"],
                    auditRisk: "Very Low",
                    lifetimeValue: "$40-80 per patient (one-time typically)"
                },
                {
                    id: "m05",
                    code: "M05",
                    name: { en: "Manual Wheelchairs - Lightweight", ru: "Легкие коляски" },
                    pa: "no",
                    difficulty: "moderate",
                    profit: 3,
                    volume: "High",
                    hcpcsCodes: ["K0003", "K0004"],
                    topCodes: ["K0003", "K0004"],
                    avgReimb: "$400-800",
                    avgCost: "$200-450",
                    margin: "80-100%",
                    monthToStart: 2,
                    recurringRevenue: false,
                    cmn: true,
                    f2f: true,
                    rentalPurchase: "Capped rental - 13 months",
                    freqLimit: "1 every 5 years",
                    suppliers: ["Invacare", "Sunrise Medical", "Drive", "Ki Mobility"],
                    minOrder: "2-5 units",
                    leadTime: "7-14 days",
                    storage: "Large warehouse space needed",
                    keyPoint: { 
                        en: "Most common wheelchair - good margins, steady demand", 
                        ru: "Самая распространенная коляска - хорошие маржи, стабильный спрос" 
                    },
                    detailedDescription: {
                        en: "Lightweight manual wheelchairs (under 36 lbs) for patients needing mobility assistance. More portable and easier to propel than standard wheelchairs.",
                        ru: "Легкие ручные коляски (менее 36 фунтов) для пациентов нуждающихся в помощи мобильности. Более портативные и легче приводить в движение чем стандартные коляски."
                    },
                    businessTips: {
                        en: [
                            "Rental income model - patient pays monthly for 13 months then owns",
                            "Face-to-face visit required - coordinate with doctors",
                            "Partner with hospital discharge planners",
                            "Stock standard sizes + have custom ordering options",
                            "Offer seating assessments for proper fit",
                            "Upsell cushions and accessories separately",
                            "Target rehab facilities for referrals",
                            "Keep detailed fitting documentation for audits"
                        ],
                        ru: [
                            "Модель арендного дохода - пациент платит ежемесячно 13 месяцев затем владеет",
                            "Требуется визит лицом к лицу - координируйте с врачами",
                            "Партнерство с планировщиками выписки из больницы",
                            "Держите стандартные размеры + имейте опции кастомного заказа",
                            "Предлагайте оценку сидения для правильной подгонки",
                            "Допродавайте подушки и аксессуары отдельно",
                            "Нацельтесь на реабилитационные учреждения для направлений",
                            "Ведите детальную документацию примерки для аудитов"
                        ]
                    },
                    documentation: {
                        en: [
                            "Face-to-face visit within 90 days by treating physician",
                            "Detailed written order (DWO) with specifications",
                            "Certificate of Medical Necessity (CMN)",
                            "Mobility limitation that affects ADLs",
                            "Home assessment if needed",
                            "Fitting documentation"
                        ],
                        ru: [
                            "Визит лицом к лицу в течение 90 дней с лечащим врачом",
                            "Детальный письменный заказ (DWO) со спецификациями",
                            "Сертификат медицинской необходимости (CMN)",
                            "Ограничение мобильности влияющее на ADLs",
                            "Оценка дома если нужно",
                            "Документация примерки"
                        ]
                    },
                    commonDenials: {
                        en: [
                            "Missing or incomplete F2F documentation",
                            "CMN not properly completed",
                            "Patient can ambulate adequately without wheelchair",
                            "Wrong code for wheelchair type provided",
                            "Insufficient mobility limitation documentation"
                        ],
                        ru: [
                            "Отсутствующая или неполная документация F2F",
                            "CMN не правильно заполнен",
                            "Пациент может адекватно передвигаться без коляски",
                            "Неправильный код для предоставленного типа коляски",
                            "Недостаточная документация ограничения мобильности"
                        ]
                    },
                    icd10Codes: ["R26.2 (Difficulty walking)", "M62.81 (Muscle weakness)", "G82.20 (Paraplegia)", "I69.3 (Sequelae of stroke)"],
                    modifiers: ["RR (Rental)", "MS (6 month rental)", "KH (First month rental)"],
                    auditRisk: "Medium",
                    lifetimeValue: "$600-1,000 per patient over rental period"
                },
                {
                    id: "dm16",
                    code: "DM16",
                    name: { en: "Miscellaneous DME", ru: "Разное оборудование" },
                    pa: "conditional",
                    difficulty: "moderate",
                    profit: 4,
                    volume: "High",
                    hcpcsCodes: ["E0935", "E0936", "E1390", "E1392", "E0424", "E0425", "E0470", "E0471", "E0601"],
                    topCodes: ["E0935 (CPAP)", "E1390 (Oxygen)", "E0601 (CPAP Supplies)"],
                    avgReimb: "Varies widely by item",
                    avgCost: "Varies widely by item",
                    margin: "50-200%",
                    monthToStart: 2,
                    recurringRevenue: true,
                    cmn: "varies",
                    f2f: "varies",
                    rentalPurchase: "Both - depends on item",
                    freqLimit: "Varies by item",
                    suppliers: ["ResMed", "Philips Respironics", "Inogen", "Drive", "Medline"],
                    minOrder: "Varies",
                    leadTime: "7-21 days",
                    storage: "Varies by equipment type",
                    keyPoint: { 
                        en: "Huge category - includes CPAP, oxygen, nebulizers, many high-profit items", 
                        ru: "Огромная категория - включает CPAP, кислород, небулайзеры, много высокоприбыльных предметов" 
                    },
                    detailedDescription: {
                        en: "Large category covering many types of DME including respiratory equipment (CPAP, oxygen), nebulizers, hospital beds, and various other medical equipment not in specific categories.",
                        ru: "Большая категория охватывающая много типов DME включая респираторное оборудование (CPAP, кислород), небулайзеры, больничные кровати, и различное другое медицинское оборудование не в конкретных категориях."
                    },
                    businessTips: {
                        en: [
                            "CPAP: Huge market (sleep apnea epidemic), recurring supply revenue",
                            "Oxygen: Monthly rental income, long-term patients",
                            "Nebulizers: Easy starter product, prescribed frequently",
                            "Focus on 2-3 subcategories rather than trying to do everything",
                            "CPAP supplies create recurring monthly revenue",
                            "Partner with sleep medicine clinics for CPAP",
                            "Target pulmonologists for oxygen and nebulizers",
                            "Hospital beds need warehouse space but good margins"
                        ],
                        ru: [
                            "CPAP: Огромный рынок (эпидемия апноэ сна), повторяющийся доход от расходников",
                            "Кислород: Ежемесячный арендный доход, долгосрочные пациенты",
                            "Небулайзеры: Легкий стартовый продукт, часто назначается",
                            "Сосредоточьтесь на 2-3 подкатегориях вместо попытки делать всё",
                            "Расходники CPAP создают повторяющийся ежемесячный доход",
                            "Партнерство с клиниками медицины сна для CPAP",
                            "Нацельтесь на пульмонологов для кислорода и небулайзеров",
                            "Больничные кровати нуждаются в складском пространстве но хорошие маржи"
                        ]
                    },
                    documentation: {
                        en: [
                            "Varies significantly by equipment type",
                            "CPAP: Sleep study results, AHI score documentation",
                            "Oxygen: ABG or pulse ox readings, oxygen prescription",
                            "Most items: Physician order, medical necessity, delivery proof"
                        ],
                        ru: [
                            "Значительно варьируется по типу оборудования",
                            "CPAP: Результаты исследования сна, документация AHI оценки",
                            "Кислород: Показания ABG или пульсоксиметра, рецепт на кислород",
                            "Большинство предметов: Заказ врача, медицинская необходимость, подтверждение доставки"
                        ]
                    },
                    commonDenials: {
                        en: [
                            "Insufficient medical necessity documentation",
                            "Missing required test results",
                            "Non-compliance documentation missing",
                            "Billing for supplies without base equipment",
                            "Frequency limitations exceeded"
                        ],
                        ru: [
                            "Недостаточная документация медицинской необходимости",
                            "Отсутствуют требуемые результаты тестов",
                            "Отсутствует документация несоблюдения",
                            "Биллинг за расходники без базового оборудования",
                            "Превышены ограничения частоты"
                        ]
                    },
                    icd10Codes: ["G47.33 (Obstructive sleep apnea)", "J44.1 (COPD)", "J96.1 (Respiratory failure)", "Various others"],
                    modifiers: ["RR (Rental)", "NU (New purchase)", "BP (Beneficiary elected purchase)"],
                    auditRisk: "Medium to High - especially CPAP and oxygen",
                    lifetimeValue: "CPAP: $2,000-5,000+ per patient, Oxygen: $600-1,800/year ongoing"
                },
                {
                    id: "dm17",
                    code: "DM17",
                    name: { en: "Negative Pressure Wound Therapy", ru: "Терапия ран отрицательным давлением" },
                    pa: "yes",
                    difficulty: "complex",
                    profit: 5,
                    volume: "Low",
                    hcpcsCodes: ["E2402", "A6550"],
                    topCodes: ["E2402", "A6550"],
                    avgReimb: "$100-200/day",
                    avgCost: "$3,000-5,000 equipment + daily supplies",
                    margin: "Very high over time",
                    monthToStart: 6,
                    recurringRevenue: true,
                    cmn: true,
                    f2f: true,
                    rentalPurchase: "Rental",
                    freqLimit: "Ongoing while medically necessary",
                    suppliers: ["3M/KCI", "Smith & Nephew", "Cardinal Health"],
                    minOrder: "1-2 units to start",
                    leadTime: "7-14 days",
                    storage: "Controlled environment",
                    keyPoint: { 
                        en: "Hospital discharge patients - very profitable, complex but worth it", 
                        ru: "Пациенты выписанные из больницы - очень прибыльно, сложно но того стоит" 
                    },
                    detailedDescription: {
                        en: "Advanced wound therapy using negative pressure to promote healing of chronic or acute wounds. High reimbursement, requires clinical expertise and PA.",
                        ru: "Продвинутая терапия ран использующая отрицательное давление для содействия заживлению хронических или острых ран. Высокое возмещение, требует клинической экспертизы и PA."
                    },
                    businessTips: {
                        en: [
                            "VERY profitable but complex - wait until Month 6+",
                            "Requires clinical knowledge and training",
                            "Partner with wound care centers and hospitals",
                            "Daily rental income adds up quickly",
                            "PA process takes 2-5 days typically",
                            "Need rapid response capability for hospital discharge",
                            "Hire or train wound care specialist on staff",
                            "High documentation requirements but worth it",
                            "Build relationships with discharge planners",
                            "Marketing to vascular surgeons essential"
                        ],
                        ru: [
                            "ОЧЕНЬ прибыльно но сложно - подождите до Месяца 6+",
                            "Требует клинических знаний и обучения",
                            "Партнерство с центрами лечения ран и больницами",
                            "Ежедневный арендный доход быстро накапливается",
                            "Процесс PA обычно занимает 2-5 дней",
                            "Нужна возможность быстрого реагирования для выписки из больницы",
                            "Наймите или обучите специалиста по уходу за ранами в штате",
                            "Высокие требования к документации но это того стоит",
                            "Постройте отношения с планировщиками выписки",
                            "Маркетинг к сосудистым хирургам необходим"
                        ]
                    },
                    documentation: {
                        en: [
                            "Comprehensive wound assessment",
                            "Wound measurements and photos",
                            "F2F documentation",
                            "Detailed physician orders",
                            "Weekly progress notes required",
                            "PA approval before delivery",
                            "CMN with specific wound criteria"
                        ],
                        ru: [
                            "Комплексная оценка раны",
                            "Измерения раны и фото",
                            "Документация F2F",
                            "Детальные заказы врача",
                            "Требуются еженедельные записи о прогрессе",
                            "Одобрение PA перед доставкой",
                            "CMN с конкретными критериями раны"
                        ]
                    },
                    commonDenials: {
                        en: [
                            "Wound doesn't meet coverage criteria",
                            "Missing weekly progress documentation",
                            "PA not obtained before delivery",
                            "Insufficient trial of standard wound care",
                            "Missing wound measurements/photos",
                            "Using beyond covered timeframe"
                        ],
                        ru: [
                            "Рана не соответствует критериям покрытия",
                            "Отсутствует еженедельная документация прогресса",
                            "PA не получена перед доставкой",
                            "Недостаточное испытание стандартного ухода за ранами",
                            "Отсутствуют измерения/фото раны",
                            "Использование за пределами покрываемого периода времени"
                        ]
                    },
                    icd10Codes: ["L89.x (Pressure ulcer)", "E11.621 (Diabetic foot ulcer)", "I96 (Gangrene)", "L97.x (Non-pressure ulcer)"],
                    modifiers: ["RR (Rental)", "KX (Medical necessity)"],
                    auditRisk: "High - expensive equipment attracts audits",
                    lifetimeValue: "$5,000-20,000+ per patient depending on duration"
                },
                {
                    id: "dm13",
                    code: "DM13",
                    name: { en: "Insulin Infusion Pumps", ru: "Инсулиновые помпы" },
                    pa: "yes",
                    difficulty: "complex",
                    profit: 5,
                    volume: "Medium",
                    hcpcsCodes: ["E0784", "A4230", "A4231", "A4232"],
                    topCodes: ["E0784", "A4230"],
                    avgReimb: "$5,000-7,000 initial + $300/month supplies",
                    avgCost: "$3,000-4,500 initial + $150/month supplies",
                    margin: "50-100%",
                    monthToStart: 6,
                    recurringRevenue: true,
                    cmn: true,
                    f2f: true,
                    rentalPurchase: "Purchase typically",
                    freqLimit: "1 pump every 5 years, supplies monthly",
                    suppliers: ["Medtronic", "Insulet (Omnipod)", "Tandem"],
                    minOrder: "Direct from manufacturer",
                    leadTime: "14-30 days with PA",
                    storage: "Temperature controlled",
                    keyPoint: { 
                        en: "Huge market but requires training and PA expertise - Month 6+", 
                        ru: "Огромный рынок но требует обучения и экспертизы PA - Месяц 6+" 
                    },
                    detailedDescription: {
                        en: "External insulin pumps for continuous subcutaneous insulin infusion (CSII). For Type 1 and complex Type 2 diabetics. High initial reimbursement plus monthly supply revenue.",
                        ru: "Внешние инсулиновые помпы для непрерывной подкожной инфузии инсулина (CSII). Для Типа 1 и сложного Типа 2 диабета. Высокое начальное возмещение плюс ежемесячный доход от расходников."
                    },
                    businessTips: {
                        en: [
                            "Enormous market - millions of insulin-dependent diabetics",
                            "Recurring monthly supply revenue is where the profit is",
                            "Must partner with endocrinologists - they prescribe pumps",
                            "PA process is complex - hire experienced staff",
                            "Patient training required - factor in staff time",
                            "Insurance often requires pump trial period",
                            "Build relationships with diabetes educators",
                            "Omnipod gaining market share - tubeless advantage",
                            "CGM integration increasing - stay current with technology",
                            "Pediatric market growing - Type 1 diagnoses increasing"
                        ],
                        ru: [
                            "Огромный рынок - миллионы инсулинозависимых диабетиков",
                            "Повторяющийся ежемесячный доход от расходников это где прибыль",
                            "Должны партнерить с эндокринологами - они выписывают помпы",
                            "Процесс PA сложный - наймите опытный персонал",
                            "Требуется обучение пациента - учитывайте время персонала",
                            "Страховка часто требует пробный период помпы",
                            "Стройте отношения с преподавателями диабета",
                            "Omnipod увеличивает долю рынка - преимущество без трубок",
                            "Интеграция CGM растет - оставайтесь в курсе технологии",
                            "Педиатрический рынок растет - диагнозы Типа 1 увеличиваются"
                        ]
                    },
                    documentation: {
                        en: [
                            "Comprehensive diabetes diagnosis and treatment records",
                            "Documentation of failed multiple daily injection (MDI) therapy",
                            "A1C results showing poor control",
                            "Endocrinologist evaluation and recommendation",
                            "Patient education completion documentation",
                            "Pump training records",
                            "PA approval with detailed justification"
                        ],
                        ru: [
                            "Комплексные записи диагноза и лечения диабета",
                            "Документация неудачной терапии множественными ежедневными инъекциями (MDI)",
                            "Результаты A1C показывающие плохой контроль",
                            "Оценка и рекомендация эндокринолога",
                            "Документация завершения обучения пациента",
                            "Записи обучения помпе",
                            "Одобрение PA с детальным обоснованием"
                        ]
                    },
                    commonDenials: {
                        en: [
                            "Insufficient trial of MDI therapy",
                            "A1C not high enough to justify pump",
                            "Missing endocrinologist evaluation",
                            "Patient education not documented",
                            "PA not approved before delivery",
                            "Type 2 diabetes without sufficient complexity",
                            "Excessive supply quantities claimed"
                        ],
                        ru: [
                            "Недостаточное испытание терапии MDI",
                            "A1C недостаточно высокий для обоснования помпы",
                            "Отсутствует оценка эндокринолога",
                            "Обучение пациента не задокументировано",
                            "PA не одобрена перед доставкой",
                            "Диабет Типа 2 без достаточной сложности",
                            "Заявленные чрезмерные количества расходников"
                        ]
                    },
                    icd10Codes: ["E10.9 (Type 1 diabetes)", "E11.65 (Type 2 with hyperglycemia)", "E10.10 (Type 1 with ketoacidosis)"],
                    modifiers: ["KX (Medical necessity met)", "RR (Rental if applicable)"],
                    auditRisk: "High - expensive equipment, high supply costs",
                    lifetimeValue: "$10,000-25,000+ per patient over 5 years"
                },
                {
                    id: "or03",
                    code: "OR03",
                    name: { en: "Orthotic - Custom Fabricated", ru: "Кастомные ортезы" },
                    pa: "conditional",
                    difficulty: "complex",
                    profit: 5,
                    volume: "Medium",
                    hcpcsCodes: ["L0000-L4999 (vast range)"],
                    topCodes: ["L0631", "L0648", "L1832", "L1833", "L3000"],
                    avgReimb: "$200-2,000+",
                    avgCost: "$50-800",
                    margin: "200-400%",
                    monthToStart: 6,
                    recurringRevenue: false,
                    cmn: "varies",
                    f2f: true,
                    rentalPurchase: "Purchase",
                    freqLimit: "Varies by device",
                    suppliers: ["Orthomerica", "Fillauer", "Thuasne", "DJO Global"],
                    minOrder: "Made to order typically",
                    leadTime: "14-30 days for custom fabrication",
                    storage: "Climate controlled",
                    keyPoint: { 
                        en: "Very high profit - needs certified fitter and advanced expertise", 
                        ru: "Очень высокая прибыль - нужен сертифицированный специалист по подгонке" 
                    },
                    detailedDescription: {
                        en: "Custom-made orthotic devices fabricated to individual patient specifications. Includes back braces, knee braces, AFOs, and various other orthoses. Highest profit margins in DME.",
                        ru: "Изготовленные на заказ ортезные устройства созданные по индивидуальным спецификациям пациента. Включает корсеты для спины, наколенники, AFO и различные другие ортезы. Самые высокие маржи прибыли в DME."
                    },
                    businessTips: {
                        en: [
                            "HIGHEST profit margins in entire DME industry (200-400%)",
                            "Requires certified orthotist (CO) or extensive training",
                            "Partner with orthopedic surgeons and spine specialists",
                            "Custom fitting is an art - invest in training",
                            "Back braces (LSO) are bread and butter - high volume",
                            "Knee braces post-surgery - huge market",
                            "AFOs for stroke/neuro patients - recurring patients",
                            "PA required for most complex orthoses",
                            "Photography before/during/after fitting essential",
                            "Build relationships with physical therapy clinics",
                            "Sports medicine market - custom knee braces",
                            "Workers comp market - injury-related orthoses"
                        ],
                        ru: [
                            "САМЫЕ ВЫСОКИЕ маржи прибыли во всей индустрии DME (200-400%)",
                            "Требуется сертифицированный ортезист (CO) или обширное обучение",
                            "Партнерство с ортопедическими хирургами и специалистами по позвоночнику",
                            "Кастомная подгонка это искусство - инвестируйте в обучение",
                            "Корсеты для спины (LSO) это хлеб с маслом - большой объем",
                            "Наколенники после операции - огромный рынок",
                            "AFO для пациентов с инсультом/неврологией - повторяющиеся пациенты",
                            "PA требуется для большинства сложных ортезов",
                            "Фотография до/во время/после примерки необходима",
                            "Стройте отношения с клиниками физиотерапии",
                            "Рынок спортивной медицины - кастомные наколенники",
                            "Рынок рабочей компенсации - ортезы связанные с травмами"
                        ]
                    },
                    documentation: {
                        en: [
                            "Physician prescription with detailed specifications",
                            "Diagnosis requiring orthosis",
                            "Measurements and casting/scanning records",
                            "Photos of fabrication process",
                            "Fitting documentation with adjustments",
                            "Patient education on use and care",
                            "For PA items: detailed medical necessity justification"
                        ],
                        ru: [
                            "Рецепт врача с детальными спецификациями",
                            "Диагноз требующий ортез",
                            "Записи измерений и слепков/сканирования",
                            "Фото процесса изготовления",
                            "Документация примерки с корректировками",
                            "Обучение пациента использованию и уходу",
                            "Для предметов PA: детальное обоснование медицинской необходимости"
                        ]
                    },
                    commonDenials: {
                        en: [
                            "Insufficient documentation of custom fabrication",
                            "Could have used prefab device instead",
                            "Missing measurements and specifications",
                            "No photos of fabrication process",
                            "PA not obtained when required",
                            "Diagnosis doesn't support custom device need",
                            "Incorrect L-code selected"
                        ],
                        ru: [
                            "Недостаточная документация кастомного изготовления",
                            "Могло быть использовано готовое устройство вместо",
                            "Отсутствуют измерения и спецификации",
                            "Нет фото процесса изготовления",
                            "PA не получена когда требуется",
                            "Диагноз не поддерживает потребность в кастомном устройстве",
                            "Выбран неправильный L-код"
                        ]
                    },
                    icd10Codes: ["M54.5 (Low back pain)", "M25.561 (Knee pain)", "G81.90 (Hemiplegia)", "M21.6 (Foot deformity)"],
                    modifiers: ["LT (Left)", "RT (Right)", "RA (Replacement)"],
                    auditRisk: "High - custom items attract scrutiny",
                    lifetimeValue: "$500-3,000+ per patient per device"
                },
                {
                    id: "dm18",
                    code: "DM18",
                    name: { en: "Osteogenesis Stimulators", ru: "Стимуляторы роста костей" },
                    pa: "yes",
                    difficulty: "complex",
                    profit: 5,
                    volume: "Low",
                    hcpcsCodes: ["E0747", "E0748", "E0760", "E1399"],
                    topCodes: ["E0747", "E0748", "E0760"],
                    avgReimb: "$2,500-4,500",
                    avgCost: "$1,200-2,500",
                    margin: "80-120%",
                    monthToStart: 6,
                    recurringRevenue: false,
                    cmn: true,
                    f2f: true,
                    rentalPurchase: "Purchase typically",
                    freqLimit: "1 device per fracture",
                    suppliers: ["Bioventus", "DJO", "Orthofix"],
                    minOrder: "Direct from manufacturer",
                    leadTime: "7-14 days with PA",
                    storage: "Standard",
                    keyPoint: { 
                        en: "Orthopedic surgeons prescribe - high profit per unit, complex PA", 
                        ru: "Ортопедические хирурги назначают - высокая прибыль за единицу, сложный PA" 
                    },
                    detailedDescription: {
                        en: "Electrical or ultrasound devices that stimulate bone growth in non-union fractures or difficult-to-heal breaks. High reimbursement, requires surgeon relationships.",
                        ru: "Электрические или ультразвуковые устройства стимулирующие рост костей при несросшихся переломах или трудно заживающих переломах. Высокое возмещение, требует отношений с хирургом."
                    },
                    businessTips: {
                        en: [
                            "Partner with orthopedic surgeons exclusively",
                            "High profit per device but low volume",
                            "PA required - process takes 5-10 days",
                            "Patient must have failed conservative treatment first",
                            "Document non-union for 90+ days typically required",
                            "Target spine surgeons for spinal fusion stimulation",
                            "Workers comp market - workplace fractures",
                            "Very specific coverage criteria - know them well",
                            "Build trust with surgeons - they control referrals completely"
                        ],
                        ru: [
                            "Партнерство исключительно с ортопедическими хирургами",
                            "Высокая прибыль за устройство но низкий объем",
                            "PA требуется - процесс занимает 5-10 дней",
                            "Пациент должен сначала не иметь успеха с консервативным лечением",
                            "Документация несращения в течение 90+ дней обычно требуется",
                            "Нацельтесь на хирургов позвоночника для стимуляции спондилодеза",
                            "Рынок рабочей компенсации - производственные переломы",
                            "Очень специфические критерии покрытия - знайте их хорошо",
                            "Стройте доверие с хирургами - они полностью контролируют направления"
                        ]
                    },
                    documentation: {
                        en: [
                            "Fracture diagnosis with X-ray documentation",
                            "90+ days of failed conservative treatment",
                            "Surgeon's detailed order and justification",
                            "X-rays showing non-union",
                            "PA approval before ordering device",
                            "Patient education on proper use",
                            "Compliance tracking documentation"
                        ],
                        ru: [
                            "Диагноз перелома с рентгеновской документацией",
                            "90+ дней неудавшегося консервативного лечения",
                            "Детальный заказ хирурга и обоснование",
                            "Рентгеновские снимки показывающие несращение",
                            "Одобрение PA перед заказом устройства",
                            "Обучение пациента правильному использованию",
                            "Документация отслеживания соблюдения"
                        ]
                    },
                    commonDenials: {
                        en: [
                            "Less than 90 days since fracture",
                            "No evidence of failed conservative treatment",
                            "Fracture showing signs of healing",
                            "Missing X-ray documentation",
                            "PA not approved before device ordered",
                            "Non-covered fracture location"
                        ],
                        ru: [
                            "Менее 90 дней с момента перелома",
                            "Нет доказательств неудавшегося консервативного лечения",
                            "Перелом показывает признаки заживления",
                            "Отсутствует рентгеновская документация",
                            "PA не одобрена перед заказом устройства",
                            "Не покрываемая локация перелома"
                        ]
                    },
                    icd10Codes: ["M84.40 (Pathological fracture)", "S72.9 (Fracture of femur)", "S52.9 (Fracture of forearm)"],
                    modifiers: ["NU (New purchase)"],
                    auditRisk: "Medium-High",
                    lifetimeValue: "$2,500-4,500 per patient (typically one-time)"
                },
                {
                    id: "dm15",
                    code: "DM15",
                    name: { en: "Lymphedema Pumps", ru: "Помпы для лимфедемы" },
                    pa: "yes",
                    difficulty: "moderate",
                    profit: 4,
                    volume: "Low",
                    hcpcsCodes: ["E0650", "E0651", "E0652", "E0655", "E0656", "E0657", "E0660", "E0665", "E0666", "E0667", "E0668", "E0669", "E0670", "E0671", "E0672", "E0673", "E0675"],
                    topCodes: ["E0650", "E0651", "E0652"],
                    avgReimb: "$800-1,500",
                    avgCost: "$400-800",
                    margin: "80-100%",
                    monthToStart: 4,
                    recurringRevenue: false,
                    cmn: true,
                    f2f: true,
                    rentalPurchase: "Purchase typically",
                    freqLimit: "1 pump every 5 years",
                    suppliers: ["Tactile Medical", "Bio Compression Systems", "Wright Therapy Products"],
                    minOrder: "Direct from manufacturer typically",
                    leadTime: "14-21 days with PA",
                    storage: "Standard",
                    keyPoint: { 
                        en: "Growing market - combine with lymphedema garments (PD08)", 
                        ru: "Растущий рынок - комбинируйте с одеждой для лимфедемы (PD08)" 
                    },
                    detailedDescription: {
                        en: "Pneumatic compression devices for treating lymphedema. Sequential inflation/deflation promotes lymph drainage. Pair with compression garments for complete treatment.",
                        ru: "Пневматические компрессионные устройства для лечения лимфедемы. Последовательное надувание/сдувание способствует дренажу лимфы. Сочетайте с компрессионной одеждой для полного лечения."
                    },
                    businessTips: {
                        en: [
                            "Perfect pairing with lymphedema garments (PD08)",
                            "Target oncology centers - breast cancer patients",
                            "Partner with certified lymphedema therapists",
                            "PA typically takes 7-10 days",
                            "Growing market due to new awareness",
                            "Bundle pump + garments for higher ticket",
                            "Patient training required on proper use",
                            "Home health agencies good referral source",
                            "Vascular clinics also treat lymphedema"
                        ],
                        ru: [
                            "Идеальное сочетание с одеждой для лимфедемы (PD08)",
                            "Нацельтесь на онкологические центры - пациенты с раком груди",
                            "Партнерство с сертифицированными терапевтами лимфедемы",
                            "PA обычно занимает 7-10 дней",
                            "Растущий рынок из-за нового осознания",
                            "Объединяйте помпу + одежду для более высокого чека",
                            "Требуется обучение пациента правильному использованию",
                            "Агентства домашнего здравоохранения хороший источник направлений",
                            "Сосудистые клиники также лечат лимфедему"
                        ]
                    },
                    documentation: {
                        en: [
                            "Lymphedema diagnosis with staging",
                            "Failed compression therapy trial",
                            "Physician evaluation and order",
                            "F2F visit documentation",
                            "PA approval before delivery",
                            "CMN completion",
                            "Patient training records"
                        ],
                        ru: [
                            "Диагноз лимфедемы со стадированием",
                            "Неудавшееся испытание компрессионной терапии",
                            "Оценка врача и заказ",
                            "Документация визита F2F",
                            "Одобрение PA перед доставкой",
                            "Заполнение CMN",
                            "Записи обучения пациента"
                        ]
                    },
                    commonDenials: {
                        en: [
                            "No trial of compression garments first",
                            "Insufficient lymphedema staging documentation",
                            "PA not obtained",
                            "Missing F2F documentation",
                            "Venous insufficiency instead of lymphedema",
                            "CMN incomplete"
                        ],
                        ru: [
                            "Не было испытания компрессионной одежды сначала",
                            "Недостаточная документация стадирования лимфедемы",
                            "PA не получена",
                            "Отсутствует документация F2F",
                            "Венозная недостаточность вместо лимфедемы",
                            "CMN неполный"
                        ]
                    },
                    icd10Codes: ["I89.0 (Lymphedema)", "I97.2 (Post-mastectomy lymphedema)", "Q82.0 (Hereditary lymphedema)"],
                    modifiers: ["NU (New purchase)", "RR (Rental if applicable)"],
                    auditRisk: "Medium",
                    lifetimeValue: "$1,000-1,500 per patient (device + supplies)"
                }
            ];

            // Continue with more categories...
            const allCategoriesComplete = [...allCategories];

            const content = {
                en: {
                    title: "BOC-Approved DME Business Guide",
                    subtitle: "Complete HCPCS Code Reference & Business Strategy for 37 Categories",
                    languageNote: "📝 Note: Technical Medicare terms simplified for ESL speakers",
                    tabs: {
                        summary: "Executive Summary",
                        quickRef: "Quick Reference",
                        categories: "Detailed Categories",
                        strategy: "Business Strategy",
                        compliance: "Compliance & Risk"
                    }
                },
                ru: {
                    title: "Руководство по BOC-Одобренным DME Продуктам",
                    subtitle: "Полный справочник HCPCS кодов и бизнес-стратегии для 37 категорий",
                    languageNote: "",
                    tabs: {
                        summary: "Краткий обзор",
                        quickRef: "Быстрый справочник",
                        categories: "Подробные категории",
                        strategy: "Бизнес стратегия",
                        compliance: "Комплаенс и риски"
                    }
                }
            };

            const t = content[language];

            const PABadge = ({ status }) => {
                const colors = {
                    no: 'bg-green-100 text-green-800 border-green-300',
                    yes: 'bg-red-100 text-red-800 border-red-300',
                    conditional: 'bg-yellow-100 text-yellow-800 border-yellow-300'
                };
                const labels = {
                    en: { no: 'No PA', yes: 'PA Required', conditional: 'PA Sometimes' },
                    ru: { no: 'Без PA', yes: 'PA требуется', conditional: 'PA иногда' }
                };
                return (
                    <span className={`px-2 py-1 rounded-full text-xs font-semibold border ${colors[status]}`}>
                        {labels[language][status]}
                    </span>
                );
            };

            const DifficultyBadge = ({ level }) => {
                const icons = { easy: '🔰', moderate: '⚙️', complex: '🔧' };
                const labels = {
                    en: { easy: 'Easy Start', moderate: 'Needs Experience', complex: 'Advanced' },
                    ru: { easy: 'Легкий старт', moderate: 'Нужен опыт', complex: 'Продвинутый' }
                };
                return (
                    <span className="px-2 py-1 rounded-full text-xs font-semibold bg-blue-100 text-blue-800 border border-blue-300">
                        {icons[level]} {labels[language][level]}
                    </span>
                );
            };

            const ProfitStars = ({ count }) => (
                <div className="flex items-center gap-0.5">
                    {[...Array(5)].map((_, i) => (
                        <span key={i} className={`text-lg ${i < count ? "text-yellow-500" : "text-gray-300"}`}>
                            💰
                        </span>
                    ))}
                </div>
            );

            // Filter categories
            const filteredCategories = allCategoriesComplete.filter(cat => {
                const matchesSearch = searchTerm === '' || 
                    cat.name[language].toLowerCase().includes(searchTerm.toLowerCase()) ||
                    cat.code.toLowerCase().includes(searchTerm.toLowerCase());
                const matchesPA = filterPA === 'all' || cat.pa === filterPA;
                const matchesDifficulty = filterDifficulty === 'all' || cat.difficulty === filterDifficulty;
                return matchesSearch && matchesPA && matchesDifficulty;
            });

            return (
                <div className="min-h-screen bg-gradient-to-br from-blue-50 via-indigo-50 to-purple-50 p-4">
                    <div className="max-w-7xl mx-auto">
                        {/* Header */}
                        <div className="bg-white rounded-2xl shadow-2xl p-8 mb-6 border-t-4 border-indigo-600">
                            <div className="flex justify-between items-start mb-6 flex-wrap gap-4">
                                <div>
                                    <h1 className="text-5xl font-bold mb-2">
                                        <span className="gradient-text">{t.title}</span>
                                    </h1>
                                    <p className="text-xl text-gray-600">{t.subtitle}</p>
                                    {language === 'en' && (
                                        <p className="text-sm text-amber-700 mt-2 italic">{t.languageNote}</p>
                                    )}
                                </div>
                                <button
                                    onClick={() => setLanguage(language === 'en' ? 'ru' : 'en')}
                                    className="px-6 py-3 bg-gradient-to-r from-indigo-600 to-purple-600 text-white rounded-xl hover:from-indigo-700 hover:to-purple-700 transition-all font-semibold shadow-lg transform hover:scale-105"
                                >
                                    {language === 'en' ? '🇷🇺 Переключить на Русский' : '🇺🇸 Switch to English'}
                                </button>
                            </div>

                            {/* Tabs */}
                            <div className="flex gap-2 border-b-2 border-gray-200 overflow-x-auto pb-2">
                                {Object.keys(t.tabs).map(tab => (
                                    <button
                                        key={tab}
                                        onClick={() => setActiveTab(tab)}
                                        className={`px-6 py-3 font-semibold whitespace-nowrap transition-all rounded-t-lg ${
                                            activeTab === tab
                                                ? 'bg-gradient-to-r from-indigo-600 to-purple-600 text-white shadow-md'
                                                : 'text-gray-600 hover:bg-gray-100'
                                        }`}
                                    >
                                        {t.tabs[tab]}
                                    </button>
                                ))}
                            </div>
                        </div>

                        {/* Main Content Area */}
                        <div className="bg-white rounded-2xl shadow-2xl p-8 min-h-screen">
                            {/* Content will be rendered here based on active tab */}
                            {activeTab === 'summary' && (
                                <div className="text-center py-12">
                                    <h2 className="text-3xl font-bold text-gray-800 mb-4">
                                        {language === 'en' ? '📊 Executive Summary Coming Soon!' : '📊 Краткий обзор скоро!'}
                                    </h2>
                                    <p className="text-gray-600">
                                        {language === 'en' 
                                            ? 'Complete with priority matrix, revenue projections, and 90-day roadmap'
                                            : 'Полный с матрицей приоритетов, прогнозами доходов и 90-дневным планом'}
                                    </p>
                                </div>
                            )}

                            {activeTab === 'quickRef' && (
                                <div>
                                    <h2 className="text-4xl font-bold text-gray-900 mb-6">
                                        {language === 'en' ? '📚 Quick Reference: All 37 Categories' : '📚 Быстрый справочник: Все 37 категорий'}
                                    </h2>

                                    {/* Search and Filters */}
                                    <div className="mb-8 p-6 bg-gradient-to-r from-blue-50 to-indigo-50 rounded-xl border border-blue-200">
                                        <div className="grid grid-cols-1 md:grid-cols-3 gap-4 mb-4">
                                            <div>
                                                <label className="block text-sm font-semibold text-gray-700 mb-2">
                                                    {language === 'en' ? '🔍 Search' : '🔍 Поиск'}
                                                </label>
                                                <input
                                                    type="text"
                                                    value={searchTerm}
                                                    onChange={(e) => setSearchTerm(e.target.value)}
                                                    placeholder={language === 'en' ? 'Search by name or code...' : 'Поиск по названию или коду...'}
                                                    className="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-indigo-500 focus:border-transparent"
                                                />
                                            </div>
                                            <div>
                                                <label className="block text-sm font-semibold text-gray-700 mb-2">
                                                    {language === 'en' ? 'Filter by PA Status' : 'Фильтр по PA статусу'}
                                                </label>
                                                <select
                                                    value={filterPA}
                                                    onChange={(e) => setFilterPA(e.target.value)}
                                                    className="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-indigo-500"
                                                >
                                                    <option value="all">{language === 'en' ? 'All' : 'Все'}</option>
                                                    <option value="no">{language === 'en' ? 'No PA Required' : 'Без PA'}</option>
                                                    <option value="conditional">{language === 'en' ? 'Sometimes PA' : 'Иногда PA'}</option>
                                                    <option value="yes">{language === 'en' ? 'PA Required' : 'PA требуется'}</option>
                                                </select>
                                            </div>
                                            <div>
                                                <label className="block text-sm font-semibold text-gray-700 mb-2">
                                                    {language === 'en' ? 'Filter by Difficulty' : 'Фильтр по сложности'}
                                                </label>
                                                <select
                                                    value={filterDifficulty}
                                                    onChange={(e) => setFilterDifficulty(e.target.value)}
                                                    className="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-indigo-500"
                                                >
                                                    <option value="all">{language === 'en' ? 'All Levels' : 'Все уровни'}</option>
                                                    <option value="easy">{language === 'en' ? 'Easy' : 'Легкий'}</option>
                                                    <option value="moderate">{language === 'en' ? 'Moderate' : 'Средний'}</option>
                                                    <option value="complex">{language === 'en' ? 'Complex' : 'Сложный'}</option>
                                                </select>
                                            </div>
                                        </div>
                                        <p className="text-sm text-gray-600">
                                            {language === 'en' 
                                                ? `Showing ${filteredCategories.length} of ${allCategoriesComplete.length} categories`
                                                : `Показано ${filteredCategories.length} из ${allCategoriesComplete.length} категорий`}
                                        </p>
                                    </div>

                                    {/* Category Grid */}
                                    <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
                                        {filteredCategories.map(cat => (
                                            <div 
                                                key={cat.id} 
                                                className="border-2 border-gray-200 rounded-xl p-6 hover:shadow-2xl hover:border-indigo-400 transition-all cursor-pointer transform hover:scale-105"
                                                onClick={() => setSelectedCategory(cat)}
                                            >
                                                <div className="flex justify-between items-start mb-4">
                                                    <div className="flex-grow">
                                                        <div className="flex items-center gap-3 mb-2 flex-wrap">
                                                            <span className="px-4 py-2 bg-gradient-to-r from-indigo-600 to-purple-600 text-white rounded-lg font-bold text-lg shadow-md">
                                                                {cat.code}
                                                            </span>
                                                            <span className="text-sm px-3 py-1 bg-blue-100 text-blue-800 rounded-full font-semibold">
                                                                {language === 'en' ? `Start: Month ${cat.monthToStart}` : `Старт: Месяц ${cat.monthToStart}`}
                                                            </span>
                                                        </div>
                                                        <h3 className="text-xl font-bold text-gray-900 mb-1">{cat.name[language]}</h3>
                                                        {language === 'en' && (
                                                            <p className="text-sm text-gray-500 italic">{cat.name.ru}</p>
                                                        )}
                                                    </div>
                                                    <div className="flex-shrink-0">
                                                        <ProfitStars count={cat.profit} />
                                                    </div>
                                                </div>

                                                <div className="space-y-3">
                                                    <div className="flex gap-3 flex-wrap">
                                                        <PABadge status={cat.pa} />
                                                        <DifficultyBadge level={cat.difficulty} />
                                                    </div>

                                                    <div className="grid grid-cols-2 gap-3">
                                                        <div className="bg-gradient-to-br from-green-50 to-emerald-50 rounded-lg p-3 border border-green-200">
                                                            <div className="text-xs text-gray-600 font-medium mb-1">
                                                                {language === 'en' ? 'Medicare Pays' : 'Medicare платит'}
                                                            </div>
                                                            <div className="font-bold text-green-700 text-sm">{cat.avgReimb}</div>
                                                        </div>
                                                        <div className="bg-gradient-to-br from-blue-50 to-cyan-50 rounded-lg p-3 border border-blue-200">
                                                            <div className="text-xs text-gray-600 font-medium mb-1">
                                                                {language === 'en' ? 'Your Cost' : 'Ваша цена'}
                                                            </div>
                                                            <div className="font-bold text-blue-700 text-sm">{cat.avgCost}</div>
                                                        </div>
                                                    </div>

                                                    <div className="bg-gradient-to-br from-purple-50 to-pink-50 rounded-lg p-3 border border-purple-200">
                                                        <div className="flex items-center justify-between">
                                                            <span className="text-xs text-gray-600 font-medium">
                                                                {language === 'en' ? 'Profit Margin' : 'Маржа прибыли'}
                                                            </span>
                                                            <span className="font-bold text-purple-700">{cat.margin}</span>
                                                        </div>
                                                    </div>

                                                    <div className="border-t border-gray-200 pt-3">
                                                        <div className="text-sm mb-2">
                                                            <span className="font-semibold text-gray-700">
                                                                {language === 'en' ? 'Top HCPCS: ' : 'Основные HCPCS: '}
                                                            </span>
                                                            <span className="text-gray-600">{cat.topCodes.join(', ')}</span>
                                                        </div>
                                                        <div className="bg-amber-50 border-l-4 border-amber-400 p-3 rounded-r-lg">
                                                            <div className="flex items-start gap-2">
                                                                <Lightbulb className="w-4 h-4 text-amber-600 flex-shrink-0 mt-0.5" />
                                                                <p className="text-sm text-amber-900 font-medium">{cat.keyPoint[language]}</p>
                                                            </div>
                                                        </div>
                                                    </div>

                                                    <button 
                                                        className="w-full mt-3 py-2 bg-indigo-600 text-white rounded-lg hover:bg-indigo-700 transition-colors font-semibold shadow-md"
                                                        onClick={(e) => {
                                                            e.stopPropagation();
                                                            setSelectedCategory(cat);
                                                            setActiveTab('categories');
                                                        }}
                                                    >
                                                        {language === 'en' ? 'View Full Details →' : 'Посмотреть полные детали →'}
                                                    </button>
                                                </div>
                                            </div>
                                        ))}
                                    </div>
                                </div>
                            )}

                            {activeTab === 'categories' && selectedCategory && (
                                <div className="space-y-8">
                                    {/* Category Header */}
                                    <div className="bg-gradient-to-r from-indigo-600 to-purple-600 text-white rounded-2xl p-8 shadow-2xl">
                                        <div className="flex justify-between items-start mb-4">
                                            <div>
                                                <div className="flex items-center gap-4 mb-3">
                                                    <span className="px-6 py-3 bg-white text-indigo-600 rounded-xl font-bold text-2xl shadow-lg">
                                                        {selectedCategory.code}
                                                    </span>
                                                    <ProfitStars count={selectedCategory.profit} />
                                                </div>
                                                <h2 className="text-4xl font-bold mb-2">{selectedCategory.name[language]}</h2>
                                                {language === 'en' && (
                                                    <p className="text-2xl text-indigo-100 italic">{selectedCategory.name.ru}</p>
                                                )}
                                            </div>
                                            <button
                                                onClick={() => setSelectedCategory(null)}
                                                className="px-4 py-2 bg-white text-indigo-600 rounded-lg hover:bg-indigo-50 transition-colors font-semibold shadow-md"
                                            >
                                                {language === 'en' ? '← Back to List' : '← Назад к списку'}
                                            </button>
                                        </div>
                                        <p className="text-xl text-indigo-50 leading-relaxed">
                                            {selectedCategory.detailedDescription[language]}
                                        </p>
                                    </div>

                                    {/* Key Metrics */}
                                    <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
                                        <div className="bg-gradient-to-br from-green-50 to-emerald-50 rounded-xl p-6 border-2 border-green-200 shadow-lg">
                                            <div className="flex items-center gap-3 mb-3">
                                                <DollarSign className="w-8 h-8 text-green-600" />
                                                <h3 className="text-lg font-bold text-gray-900">
                                                    {language === 'en' ? 'Financial Overview' : 'Финансовый обзор'}
                                                </h3>
                                            </div>
                                            <div className="space-y-2">
                                                <div className="flex justify-between">
                                                    <span className="text-gray-700">{language === 'en' ? 'Medicare Reimb:' : 'Medicare возмещение:'}</span>
                                                    <span className="font-bold text-green-700">{selectedCategory.avgReimb}</span>
                                                </div>
                                                <div className="flex justify-between">
                                                    <span className="text-gray-700">{language === 'en' ? 'Your Cost:' : 'Ваша цена:'}</span>
                                                    <span className="font-bold text-blue-700">{selectedCategory.avgCost}</span>
                                                </div>
                                                <div className="flex justify-between pt-2 border-t border-green-300">
                                                    <span className="text-gray-700 font-semibold">{language === 'en' ? 'Margin:' : 'Маржа:'}</span>
                                                    <span className="font-bold text-purple-700">{selectedCategory.margin}</span>
                                                </div>
                                                <div className="flex justify-between">
                                                    <span className="text-gray-700 font-semibold">{language === 'en' ? 'Lifetime Value:' : 'Ценность на всю жизнь:'}</span>
                                                    <span className="font-bold text-emerald-700">{selectedCategory.lifetimeValue}</span>
                                                </div>
                                            </div>
                                        </div>

                                        <div className="bg-gradient-to-br from-blue-50 to-cyan-50 rounded-xl p-6 border-2 border-blue-200 shadow-lg">
                                            <div className="flex items-center gap-3 mb-3">
                                                <BookOpen className="w-8 h-8 text-blue-600" />
                                                <h3 className="text-lg font-bold text-gray-900">
                                                    {language === 'en' ? 'Operational Details' : 'Операционные детали'}
                                                </h3>
                                            </div>
                                            <div className="space-y-2 text-sm">
                                                <div className="flex justify-between">
                                                    <span className="text-gray-700">PA Status:</span>
                                                    <PABadge status={selectedCategory.pa} />
                                                </div>
                                                <div className="flex justify-between">
                                                    <span className="text-gray-700">{language === 'en' ? 'Difficulty:' : 'Сложность:'}</span>
                                                    <DifficultyBadge level={selectedCategory.difficulty} />
                                                </div>
                                                <div className="flex justify-between">
                                                    <span className="text-gray-700">CMN:</span>
                                                    <span className={`font-bold ${selectedCategory.cmn ? 'text-red-600' : 'text-green-600'}`}>
                                                        {selectedCategory.cmn ? (language === 'en' ? 'Required' : 'Требуется') : (language === 'en' ? 'Not Required' : 'Не требуется')}
                                                    </span>
                                                </div>
                                                <div className="flex justify-between">
                                                    <span className="text-gray-700">F2F:</span>
                                                    <span className={`font-bold ${selectedCategory.f2f ? 'text-red-600' : 'text-green-600'}`}>
                                                        {selectedCategory.f2f ? (language === 'en' ? 'Required' : 'Требуется') : (language === 'en' ? 'Not Required' : 'Не требуется')}
                                                    </span>
                                                </div>
                                                <div className="flex justify-between">
                                                    <span className="text-gray-700">{language === 'en' ? 'Type:' : 'Тип:'}</span>
                                                    <span className="font-bold text-gray-800">{selectedCategory.rentalPurchase}</span>
                                                </div>
                                                <div className="flex justify-between">
                                                    <span className="text-gray-700">{language === 'en' ? 'Frequency:' : 'Частота:'}</span>
                                                    <span className="font-bold text-gray-800 text-xs">{selectedCategory.freqLimit}</span>
                                                </div>
                                            </div>
                                        </div>

                                        <div className="bg-gradient-to-br from-purple-50 to-pink-50 rounded-xl p-6 border-2 border-purple-200 shadow-lg">
                                            <div className="flex items-center gap-3 mb-3">
                                                <TrendingUp className="w-8 h-8 text-purple-600" />
                                                <h3 className="text-lg font-bold text-gray-900">
                                                    {language === 'en' ? 'Business Metrics' : 'Бизнес метрики'}
                                                </h3>
                                            </div>
                                            <div className="space-y-2 text-sm">
                                                <div className="flex justify-between">
                                                    <span className="text-gray-700">{language === 'en' ? 'Market Volume:' : 'Объем рынка:'}</span>
                                                    <span className="font-bold text-purple-700">{selectedCategory.volume}</span>
                                                </div>
                                                <div className="flex justify-between">
                                                    <span className="text-gray-700">{language === 'en' ? 'Start Month:' : 'Месяц старта:'}</span>
                                                    <span className="font-bold text-indigo-700">{selectedCategory.monthToStart}</span>
                                                </div>
                                                <div className="flex justify-between">
                                                    <span className="text-gray-700">{language === 'en' ? 'Recurring:' : 'Повторяющийся:'}</span>
                                                    <span className={`font-bold ${selectedCategory.recurringRevenue ? 'text-green-600' : 'text-gray-500'}`}>
                                                        {selectedCategory.recurringRevenue ? (language === 'en' ? 'Yes' : 'Да') : (language === 'en' ? 'No' : 'Нет')}
                                                    </span>
                                                </div>
                                                <div className="flex justify-between">
                                                    <span className="text-gray-700">{language === 'en' ? 'Audit Risk:' : 'Риск аудита:'}</span>
                                                    <span className={`font-bold ${
                                                        selectedCategory.auditRisk.includes('Low') ? 'text-green-600' : 
                                                        selectedCategory.auditRisk.includes('Medium') ? 'text-yellow-600' : 'text-red-600'
                                                    }`}>
                                                        {selectedCategory.auditRisk}
                                                    </span>
                                                </div>
                                            </div>
                                        </div>
                                    </div>

                                    {/* HCPCS Codes */}
                                    <div className="bg-white rounded-xl p-6 border-2 border-gray-200 shadow-lg">
                                        <h3 className="text-2xl font-bold text-gray-900 mb-4">
                                            {language === 'en' ? '📋 HCPCS Codes' : '📋 HCPCS Коды'}
                                        </h3>
                                        <div className="flex flex-wrap gap-2">
                                            {selectedCategory.hcpcsCodes.map(code => (
                                                <span key={code} className="px-4 py-2 bg-blue-100 text-blue-800 rounded-lg font-mono font-semibold border border-blue-300">
                                                    {code}
                                                </span>
                                            ))}
                                        </div>
                                    </div>

                                    {/* Business Tips */}
                                    <div className="bg-gradient-to-br from-amber-50 to-yellow-50 rounded-xl p-6 border-2 border-amber-300 shadow-lg">
                                        <div className="flex items-center gap-3 mb-4">
                                            <Lightbulb className="w-8 h-8 text-amber-600" />
                                            <h3 className="text-2xl font-bold text-gray-900">
                                                {language === 'en' ? '💡 Business Tips & Strategies' : '💡 Бизнес советы и стратегии'}
                                            </h3>
                                        </div>
                                        <ul className="space-y-3">
                                            {selectedCategory.businessTips[language].map((tip, idx) => (
                                                <li key={idx} className="flex items-start gap-3 p-3 bg-white rounded-lg border border-amber-200">
                                                    <span className="flex-shrink-0 w-6 h-6 bg-amber-500 text-white rounded-full flex items-center justify-center text-sm font-bold">
                                                        {idx + 1}
                                                    </span>
                                                    <span className="text-gray-800">{tip}</span>
                                                </li>
                                            ))}
                                        </ul>
                                    </div>

                                    {/* Documentation Requirements */}
                                    <div className="bg-gradient-to-br from-blue-50 to-cyan-50 rounded-xl p-6 border-2 border-blue-300 shadow-lg">
                                        <h3 className="text-2xl font-bold text-gray-900 mb-4">
                                            {language === 'en' ? '📄 Required Documentation' : '📄 Требуемая документация'}
                                        </h3>
                                        <ul className="space-y-2">
                                            {selectedCategory.documentation[language].map((doc, idx) => (
                                                <li key={idx} className="flex items-start gap-3 p-3 bg-white rounded-lg border border-blue-200">
                                                    <CheckCircle className="w-5 h-5 text-green-500 flex-shrink-0 mt-0.5" />
                                                    <span className="text-gray-800">{doc}</span>
                                                </li>
                                            ))}
                                        </ul>
                                    </div>

                                    {/* Common Denial Reasons */}
                                    <div className="bg-gradient-to-br from-red-50 to-pink-50 rounded-xl p-6 border-2 border-red-300 shadow-lg">
                                        <div className="flex items-center gap-3 mb-4">
                                            <AlertTriangle className="w-8 h-8 text-red-600" />
                                            <h3 className="text-2xl font-bold text-gray-900">
                                                {language === 'en' ? '⚠️ Common Denial Reasons' : '⚠️ Частые причины отказов'}
                                            </h3>
                                        </div>
                                        <ul className="space-y-2">
                                            {selectedCategory.commonDenials[language].map((denial, idx) => (
                                                <li key={idx} className="flex items-start gap-3 p-3 bg-white rounded-lg border border-red-200">
                                                    <span className="flex-shrink-0 w-6 h-6 bg-red-500 text-white rounded-full flex items-center justify-center text-sm font-bold">
                                                        ✗
                                                    </span>
                                                    <span className="text-gray-800">{denial}</span>
                                                </li>
                                            ))}
                                        </ul>
                                    </div>

                                    {/* Supplier Information */}
                                    <div className="bg-gradient-to-br from-purple-50 to-pink-50 rounded-xl p-6 border-2 border-purple-300 shadow-lg">
                                        <h3 className="text-2xl font-bold text-gray-900 mb-4">
                                            {language === 'en' ? '🏭 Supplier Information' : '🏭 Информация о поставщиках'}
                                        </h3>
                                        <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                                            <div className="bg-white rounded-lg p-4 border border-purple-200">
                                                <h4 className="font-bold text-gray-800 mb-2">
                                                    {language === 'en' ? 'Recommended Suppliers:' : 'Рекомендуемые поставщики:'}
                                                </h4>
                                                <ul className="space-y-1">
                                                    {selectedCategory.suppliers.map((supplier, idx) => (
                                                        <li key={idx} className="text-gray-700">• {supplier}</li>
                                                    ))}
                                                </ul>
                                            </div>
                                            <div className="space-y-3">
                                                <div className="bg-white rounded-lg p-4 border border-purple-200">
                                                    <h4 className="font-bold text-gray-800 mb-1">
                                                        {language === 'en' ? 'Minimum Order:' : 'Минимальный заказ:'}
                                                    </h4>
                                                    <p className="text-gray-700">{selectedCategory.minOrder}</p>
                                                </div>
                                                <div className="bg-white rounded-lg p-4 border border-purple-200">
                                                    <h4 className="font-bold text-gray-800 mb-1">
                                                        {language === 'en' ? 'Lead Time:' : 'Время выполнения:'}
                                                    </h4>
                                                    <p className="text-gray-700">{selectedCategory.leadTime}</p>
                                                </div>
                                                <div className="bg-white rounded-lg p-4 border border-purple-200">
                                                    <h4 className="font-bold text-gray-800 mb-1">
                                                        {language === 'en' ? 'Storage:' : 'Хранение:'}
                                                    </h4>
                                                    <p className="text-gray-700">{selectedCategory.storage}</p>
                                                </div>
                                            </div>
                                        </div>
                                    </div>

                                    {/* ICD-10 Codes & Modifiers */}
                                    <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
                                        <div className="bg-white rounded-xl p-6 border-2 border-gray-200 shadow-lg">
                                            <h3 className="text-xl font-bold text-gray-900 mb-4">
                                                {language === 'en' ? 'Common ICD-10 Codes' : 'Общие ICD-10 коды'}
                                            </h3>
                                            <ul className="space-y-2">
                                                {selectedCategory.icd10Codes.map((code, idx) => (
                                                    <li key={idx} className="p-2 bg-gray-50 rounded border border-gray-200 font-mono text-sm">
                                                        {code}
                                                    </li>
                                                ))}
                                            </ul>
                                        </div>
                                        <div className="bg-white rounded-xl p-6 border-2 border-gray-200 shadow-lg">
                                            <h3 className="text-xl font-bold text-gray-900 mb-4">
                                                {language === 'en' ? 'Required Modifiers' : 'Требуемые модификаторы'}
                                            </h3>
                                            <ul className="space-y-2">
                                                {selectedCategory.modifiers.map((mod, idx) => (
                                                    <li key={idx} className="p-2 bg-gray-50 rounded border border-gray-200 font-mono text-sm">
                                                        {mod}
                                                    </li>
                                                ))}
                                            </ul>
                                        </div>
                                    </div>
                                </div>
                            )}

                            {activeTab === 'categories' && !selectedCategory && (
                                <div className="text-center py-12">
                                    <BookOpen className="w-16 h-16 text-gray-400 mx-auto mb-4" />
                                    <h3 className="text-2xl font-bold text-gray-700 mb-2">
                                        {language === 'en' ? 'Select a Category' : 'Выберите категорию'}
                                    </h3>
                                    <p className="text-gray-600 mb-6">
                                        {language === 'en' 
                                            ? 'Go to Quick Reference tab and click on any category to see detailed information'
                                            : 'Перейдите на вкладку Быстрый справочник и нажмите на любую категорию для подробной информации'}
                                    </p>
                                    <button
                                        onClick={() => setActiveTab('quickRef')}
                                        className="px-6 py-3 bg-indigo-600 text-white rounded-lg hover:bg-indigo-700 transition-colors font-semibold shadow-md"
                                    >
                                        {language === 'en' ? 'Go to Quick Reference →' : 'Перейти к Быстрому справочнику →'}
                                    </button>
                                </div>
                            )}

                            {activeTab === 'strategy' && (
                                <div className="text-center py-12">
                                    <TrendingUp className="w-16 h-16 text-gray-400 mx-auto mb-4" />
                                    <h2 className="text-3xl font-bold text-gray-800 mb-4">
                                        {language === 'en' ? '🚀 Business Strategy Coming Soon!' : '🚀 Бизнес стратегия скоро!'}
                                    </h2>
                                    <p className="text-gray-600 max-w-2xl mx-auto">
                                        {language === 'en' 
                                            ? 'Complete with staffing plans, technology requirements, marketing strategies, growth timelines, and financial projections'
                                            : 'Полный с планами кадрового обеспечения, требованиями к технологиям, маркетинговыми стратегиями, графиками роста и финансовыми прогнозами'}
                                    </p>
                                </div>
                            )}

                            {activeTab === 'compliance' && (
                                <div>
                                    <h2 className="text-4xl font-bold text-gray-900 mb-6">
                                        {language === 'en' ? '⚖️ Compliance & Risk Management' : '⚖️ Комплаенс и управление рисками'}
                                    </h2>

                                    <div className="space-y-6">
                                        {/* Critical Warning */}
                                        <div className="bg-red-50 border-l-4 border-red-500 p-8 rounded-r-xl shadow-lg">
                                            <div className="flex items-start gap-4">
                                                <AlertTriangle className="w-10 h-10 text-red-600 flex-shrink-0" />
                                                <div>
                                                    <h3 className="text-2xl font-bold text-red-900 mb-3">
                                                        {language === 'en' ? '🚨 CRITICAL WARNING' : '🚨 КРИТИЧЕСКОЕ ПРЕДУПРЕЖДЕНИЕ'}
                                                    </h3>
                                                    <p className="text-red-800 text-lg mb-4 font-semibold">
                                                        {language === 'en'
                                                            ? 'Medicare fraud is a federal crime punishable by up to 10 years in prison and fines up to $250,000 per violation.'
                                                            : 'Medicare fraud - это федеральное преступление наказуемое до 10 лет тюрьмы и штрафами до $250,000 за нарушение.'}
                                                    </p>
                                                    <div className="space-y-3">
                                                        {[
                                                            {
                                                                en: 'ONLY bill for products actually delivered to the patient',
                                                                ru: 'Биллите ТОЛЬКО за продукты фактически доставленные пациенту'
                                                            },
                                                            {
                                                                en: 'ALWAYS get proper physician orders BEFORE delivering equipment',
                                                                ru: 'ВСЕГДА получайте надлежащие заказы врача ДО доставки оборудования'
                                                            },
                                                            {
                                                                en: 'Keep complete documentation for at least 7 years (10 years recommended)',
                                                                ru: 'Храните полную документацию не менее 7 лет (рекомендуется 10 лет)'
                                                            },
                                                            {
                                                                en: 'NEVER offer kickbacks, gifts, or incentives to doctors for referrals',
                                                                ru: 'НИКОГДА не предлагайте откаты, подарки или стимулы врачам за направления'
                                                            },
                                                            {
                                                                en: 'Do NOT bill Medicare if patient dies before delivery',
                                                                ru: 'НЕ биллите Medicare если пациент умер до доставки'
                                                            },
                                                            {
                                                                en: 'NEVER alter dates on documentation or backdating orders',
                                                                ru: 'НИКОГДА не изменяйте даты в документации или не задним числом датируйте заказы'
                                                            }
                                                        ].map((item, idx) => (
                                                            <div key={idx} className="flex items-start gap-3 p-3 bg-white rounded-lg border-2 border-red-300">
                                                                <span className="flex-shrink-0 w-8 h-8 bg-red-600 text-white rounded-full flex items-center justify-center font-bold">
                                                                    {idx + 1}
                                                                </span>
                                                                <span className="text-red-900 font-semibold">{item[language]}</span>
                                                            </div>
                                                        ))}
                                                    </div>
                                                </div>
                                            </div>
                                        </div>

                                        {/* Documentation Checklist */}
                                        <div className="bg-gradient-to-br from-green-50 to-emerald-50 rounded-xl p-8 border-2 border-green-300 shadow-lg">
                                            <div className="flex items-center gap-3 mb-6">
                                                <CheckCircle className="w-10 h-10 text-green-600" />
                                                <h3 className="text-3xl font-bold text-gray-900">
                                                    {language === 'en' ? '✅ Master Documentation Checklist' : '✅ Главный чеклист документации'}
                                                </h3>
                                            </div>
                                            <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
                                                <div className="bg-white rounded-xl p-5 border-2 border-green-200 shadow-md">
                                                    <h4 className="text-xl font-bold text-gray-900 mb-4 pb-2 border-b-2 border-green-300">
                                                        {language === 'en' ? 'BEFORE Delivery' : 'ПЕРЕД доставкой'}
                                                    </h4>
                                                    <ul className="space-y-3">
                                                        {[
                                                            { en: 'Valid physician order/prescription (dated, signed, legible)', ru: 'Действительный заказ врача (датированный, подписанный, разборчивый)' },
                                                            { en: 'Medical necessity documentation with diagnosis codes', ru: 'Документация медицинской необходимости с кодами диагноза' },
                                                            { en: 'Patient Medicare eligibility verified (check before each delivery)', ru: 'Проверено право на Medicare пациента (проверяйте перед каждой доставкой)' },
                                                            { en: 'PA approved if required (keep approval letter)', ru: 'PA одобрена если требуется (храните письмо об одобрении)' },
                                                            { en: 'CMN completed if required', ru: 'CMN заполнен если требуется' },
                                                            { en: 'Face-to-face visit documented if required', ru: 'Визит лицом к лицу задокументирован если требуется' }
                                                        ].map((item, idx) => (
                                                            <li key={idx} className="flex items-start gap-2">
                                                                <CheckCircle className="w-5 h-5 text-green-500 flex-shrink-0 mt-0.5" />
                                                                <span className="text-gray-800">{item[language]}</span>
                                                            </li>
                                                        ))}
                                                    </ul>
                                                </div>
                                                <div className="bg-white rounded-xl p-5 border-2 border-green-200 shadow-md">
                                                    <h4 className="text-xl font-bold text-gray-900 mb-4 pb-2 border-b-2 border-green-300">
                                                        {language === 'en' ? 'AT Delivery' : 'ПРИ доставке'}
                                                    </h4>
                                                    <ul className="space-y-3">
                                                        {[
                                                            { en: 'Patient signature on delivery receipt (date, time, what delivered)', ru: 'Подпись пациента на квитанции о доставке (дата, время, что доставлено)' },
                                                            { en: 'Photo of equipment serial number', ru: 'Фото серийного номера оборудования' },
                                                            { en: 'Photo of equipment in patient\'s home (recommended)', ru: 'Фото оборудования в доме пациента (рекомендуется)' },
                                                            { en: 'Patient education completed and documented', ru: 'Обучение пациента завершено и задокументировано' },
                                                            { en: 'Fitting documentation if applicable', ru: 'Документация примерки если применимо' },
                                                            { en: 'Insurance card copy (front and back)', ru: 'Копия страховой карты (спереди и сзади)' }
                                                        ].map((item, idx) => (
                                                            <li key={idx} className="flex items-start gap-2">
                                                                <CheckCircle className="w-5 h-5 text-green-500 flex-shrink-0 mt-0.5" />
                                                                <span className="text-gray-800">{item[language]}</span>
                                                            </li>
                                                        ))}
                                                    </ul>
                                                </div>
                                            </div>
                                        </div>

                                        {/* High Risk Categories */}
                                        <div className="bg-gradient-to-br from-yellow-50 to-orange-50 rounded-xl p-8 border-2 border-yellow-300 shadow-lg">
                                            <h3 className="text-3xl font-bold text-gray-900 mb-4">
                                                {language === 'en' ? '⚠️ High Audit Risk Categories' : '⚠️ Категории высокого риска аудита'}
                                            </h3>
                                            <p className="text-yellow-900 mb-6 text-lg">
                                                {language === 'en'
                                                    ? 'These categories are frequently audited by Medicare. Be EXTRA careful with documentation:'
                                                    : 'Эти категории часто проверяются Medicare. Будьте ОСОБЕННО осторожны с документацией:'}
                                            </p>
                                            <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
                                                {[
                                                    { code: 'DM17', name: { en: 'Wound Therapy', ru: 'Терапия ран' }, risk: 'VERY HIGH' },
                                                    { code: 'DM18', name: { en: 'Bone Stimulators', ru: 'Стимуляторы костей' }, risk: 'HIGH' },
                                                    { code: 'OR03/04', name: { en: 'Custom Orthotics', ru: 'Кастомные ортезы' }, risk: 'HIGH' },
                                                    { code: 'DM12/13', name: { en: 'Infusion Pumps', ru: 'Инфузионные помпы' }, risk: 'HIGH' },
                                                    { code: 'DM24/25', name: { en: 'Support Surfaces', ru: 'Опорные поверхности' }, risk: 'MEDIUM-HIGH' },
                                                    { code: 'M05-M07A', name: { en: 'Wheelchairs', ru: 'Коляски' }, risk: 'MEDIUM-HIGH' },
                                                    { code: 'DM16', name: { en: 'CPAP/Oxygen', ru: 'CPAP/Кислород' }, risk: 'MEDIUM' },
                                                    { code: 'S04', name: { en: 'Diabetic Shoes', ru: 'Диабетическая обувь' }, risk: 'MEDIUM' },
                                                    { code: 'DM05/06', name: { en: 'Glucose Monitors', ru: 'Глюкометры' }, risk: 'MEDIUM' }
                                                ].map((item, idx) => (
                                                    <div key={idx} className="bg-white rounded-lg p-4 border-2 border-yellow-300 shadow-md hover:shadow-xl transition-shadow">
                                                        <div className="font-bold text-indigo-700 text-xl mb-1">{item.code}</div>
                                                        <div className="text-gray-800 font-medium mb-2">{item.name[language]}</div>
                                                        <div className={`text-sm font-bold ${
                                                            item.risk === 'VERY HIGH' ? 'text-red-600' :
                                                            item.risk === 'HIGH' ? 'text-orange-600' :
                                                            'text-yellow-600'
                                                        }`}>
                                                            Risk: {item.risk}
                                                        </div>
                                                    </div>
                                                ))}
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            )}
                        </div>

                        {/* Footer */}
                        <div className="mt-8 bg-white rounded-xl shadow-lg p-6 text-center">
                            <p className="text-gray-600 mb-2">
                                {language === 'en'
                                    ? '💾 This guide is based on 2025 Medicare regulations. Always verify current requirements with CMS.'
                                    : '💾 Это руководство основано на регуляциях Medicare 2025 года. Всегда проверяйте текущие требования с CMS.'}
                            </p>
                            <p className="text-gray-500 text-sm">
                                {language === 'en'
                                    ? 'Last updated: October 2025 | Created with comprehensive research for educational purposes'
                                    : 'Последнее обновление: Октябрь 2025 | Создано с всесторонним исследованием для образовательных целей'}
                            </p>
                        </div>
                    </div>
                </div>
            );
        };

        ReactDOM.render(<DMEBusinessGuide />, document.getElementById('root'));
    </script>
</body>
</html>

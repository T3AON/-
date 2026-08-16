<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">
<title>T3AON | لوحة التحكم</title>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>

<style>
*{
    box-sizing:border-box;
    margin:0;
    padding:0;
    font-family:Arial,Tahoma,sans-serif;
}

body{
    background:#0f172a;
    color:#fff;
    min-height:100vh;
}

button,input,select{
    font-family:inherit;
}

.hidden{
    display:none!important;
}

/* LOGIN */

.login-page{
    min-height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    padding:20px;
}

.login-box{
    width:100%;
    max-width:420px;
    background:#1e293b;
    border:1px solid #334155;
    border-radius:20px;
    padding:30px;
    box-shadow:0 15px 50px rgba(0,0,0,.35);
}

.logo{
    text-align:center;
    font-size:32px;
    font-weight:bold;
    color:#00e5ff;
    margin-bottom:8px;
}

.login-title{
    text-align:center;
    color:#cbd5e1;
    margin-bottom:25px;
}

.input-group{
    margin-bottom:17px;
}

.input-group label{
    display:block;
    margin-bottom:7px;
    color:#cbd5e1;
}

.input-group input{
    width:100%;
    padding:13px;
    border-radius:10px;
    border:1px solid #475569;
    background:#0f172a;
    color:white;
    outline:none;
}

.input-group input:focus{
    border-color:#00e5ff;
}

.main-btn{
    width:100%;
    padding:13px;
    border:0;
    border-radius:10px;
    background:#00e5ff;
    color:#001018;
    font-size:16px;
    font-weight:bold;
    cursor:pointer;
}

.main-btn:disabled{
    opacity:.6;
}

.message{
    text-align:center;
    margin-top:15px;
    color:#fca5a5;
}

/* DASHBOARD */

.dashboard{
    min-height:100vh;
}

.header{
    background:#111c31;
    border-bottom:1px solid #334155;
    padding:18px 25px;
    display:flex;
    align-items:center;
    justify-content:space-between;
    gap:15px;
}

.header-title{
    color:#00e5ff;
    font-size:24px;
    font-weight:bold;
}

.header-sub{
    color:#94a3b8;
    font-size:13px;
    margin-top:4px;
}

.logout-btn{
    background:#ef4444;
    color:#fff;
    border:0;
    border-radius:9px;
    padding:10px 16px;
    cursor:pointer;
    font-weight:bold;
}

.container{
    max-width:1300px;
    margin:auto;
    padding:25px 18px;
}

/* STATISTICS */

.stats{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:15px;
    margin-bottom:25px;
}

.stat{
    background:#1e293b;
    border:1px solid #334155;
    border-radius:15px;
    padding:20px;
}

.stat-title{
    color:#94a3b8;
    font-size:14px;
}

.stat-number{
    font-size:32px;
    font-weight:bold;
    margin-top:8px;
    color:#00e5ff;
}

/* TOOLBAR */

.toolbar{
    background:#1e293b;
    border:1px solid #334155;
    border-radius:15px;
    padding:15px;
    display:flex;
    gap:10px;
    flex-wrap:wrap;
    margin-bottom:20px;
}

.toolbar input,
.toolbar select{
    background:#0f172a;
    color:white;
    border:1px solid #475569;
    border-radius:9px;
    padding:11px;
    outline:none;
}

.toolbar input{
    flex:1;
    min-width:220px;
}

.refresh-btn{
    background:#00e5ff;
    color:#001018;
    border:0;
    border-radius:9px;
    padding:11px 18px;
    cursor:pointer;
    font-weight:bold;
}

/* TABLE */

.table-box{
    background:#1e293b;
    border:1px solid #334155;
    border-radius:15px;
    overflow:auto;
}

table{
    width:100%;
    min-width:1050px;
    border-collapse:collapse;
}

th{
    background:#0b1120;
    color:#00e5ff;
    padding:15px;
    text-align:right;
    white-space:nowrap;
}

td{
    padding:14px;
    border-bottom:1px solid #334155;
    color:#e2e8f0;
    vertical-align:middle;
}

tr:hover td{
    background:#243247;
}

.status{
    border:1px solid #475569;
    background:#0f172a;
    color:#fff;
    border-radius:8px;
    padding:8px;
}

.delete-btn{
    background:#ef4444;
    color:#fff;
    border:0;
    border-radius:8px;
    padding:8px 12px;
    cursor:pointer;
}

.empty{
    text-align:center;
    padding:35px;
    color:#94a3b8;
}

/* MOBILE */

@media(max-width:800px){

    .header{
        padding:15px;
    }

    .header-title{
        font-size:19px;
    }

    .stats{
        grid-template-columns:repeat(2,1fr);
    }

    .stat-number{
        font-size:26px;
    }

    .container{
        padding:18px 12px;
    }
}
</style>
</head>

<body>

<!-- LOGIN -->

<section id="loginPage" class="login-page">

    <div class="login-box">

        <div class="logo">
            T3AON
        </div>

        <div class="login-title">
            لوحة تحكم مغسلة التعاون
        </div>

        <div class="input-group">

            <label>
                البريد الإلكتروني
            </label>

            <input
                id="email"
                type="email"
                placeholder="أدخل البريد الإلكتروني"
            >

        </div>

        <div class="input-group">

            <label>
                كلمة المرور
            </label>

            <input
                id="password"
                type="password"
                placeholder="أدخل كلمة المرور"
            >

        </div>

        <button
            id="loginButton"
            class="main-btn"
        >
            تسجيل الدخول
        </button>

        <div
            id="loginMessage"
            class="message"
        ></div>

    </div>

</section>


<!-- DASHBOARD -->

<section
    id="dashboard"
    class="dashboard hidden"
>

    <header class="header">

        <div>

            <div class="header-title">
                🧼 لوحة تحكم T3AON
            </div>

            <div class="header-sub">
                إدارة حجوزات مغسلة التعاون
            </div>

        </div>

        <button
            id="logoutButton"
            class="logout-btn"
        >
            تسجيل الخروج
        </button>

    </header>


    <main class="container">

        <!-- الإحصائيات -->

        <section class="stats">

            <div class="stat">

                <div class="stat-title">
                    كل الحجوزات
                </div>

                <div
                    id="allCount"
                    class="stat-number"
                >
                    0
                </div>

            </div>


            <div class="stat">

                <div class="stat-title">
                    الحجوزات الجديدة
                </div>

                <div
                    id="newCount"
                    class="stat-number"
                >
                    0
                </div>

            </div>


            <div class="stat">

                <div class="stat-title">
                    قيد التنفيذ
                </div>

                <div
                    id="workingCount"
                    class="stat-number"
                >
                    0
                </div>

            </div>


            <div class="stat">

                <div class="stat-title">
                    مكتملة
                </div>

                <div
                    id="completedCount"
                    class="stat-number"
                >
                    0
                </div>

            </div>

        </section>


        <!-- البحث والفلاتر -->

        <section class="toolbar">

            <input
                id="searchInput"
                type="text"
                placeholder="بحث برقم الهاتف أو العنوان..."
            >

            <select id="statusFilter">

                <option value="">
                    كل الحالات
                </option>

                <option value="new">
                    جديد
                </option>

                <option value="confirmed">
                    مؤكد
                </option>

                <option value="in_progress">
                    قيد التنفيذ
                </option>

                <option value="completed">
                    مكتمل
                </option>

                <option value="cancelled">
                    ملغي
                </option>

            </select>

            <button
                id="refreshButton"
                class="refresh-btn"
            >
                🔄 تحديث
            </button>

        </section>


        <!-- الحجوزات -->

        <section class="table-box">

            <table>

                <thead>

                    <tr>

                        <th>
                            التاريخ
                        </th>

                        <th>
                            الخدمة
                        </th>

                        <th>
                            الهاتف
                        </th>

                        <th>
                            العنوان
                        </th>

                        <th>
                            الدفع
                        </th>

                        <th>
                            الحالة
                        </th>

                        <th>
                            إجراء
                        </th>

                    </tr>

                </thead>

                <tbody id="bookingsTable">

                    <tr>

                        <td
                            colspan="7"
                            class="empty"
                        >
                            جاري تحميل الحجوزات...
                        </td>

                    </tr>

                </tbody>

            </table>

        </section>

    </main>

</section>


<script>

/*
==========================================
SUPABASE
==========================================
*/

const SUPABASE_URL =
"https://nikwicomdpwytafwuaya.supabase.co";

const SUPABASE_KEY =
"sb_publishable_q0E_3CbgJJXr1jcYuRCcXw_IhsoRwSu";


const supabaseClient =
window.supabase.createClient(
    SUPABASE_URL,
    SUPABASE_KEY
);


/*
==========================================
العناصر
==========================================
*/

const loginPage =
document.getElementById("loginPage");

const dashboard =
document.getElementById("dashboard");

const emailInput =
document.getElementById("email");

const passwordInput =
document.getElementById("password");

const loginButton =
document.getElementById("loginButton");

const loginMessage =
document.getElementById("loginMessage");

const bookingsTable =
document.getElementById("bookingsTable");

const searchInput =
document.getElementById("searchInput");

const statusFilter =
document.getElementById("statusFilter");

const refreshButton =
document.getElementById("refreshButton");

const logoutButton =
document.getElementById("logoutButton");


let bookings = [];


/*
==========================================
أسماء الحالات
==========================================
*/

const statusNames = {

    new:
    "جديد",

    confirmed:
    "مؤكد",

    in_progress:
    "قيد التنفيذ",

    completed:
    "مكتمل",

    cancelled:
    "ملغي"

};


/*
==========================================
تسجيل الدخول
==========================================
*/

async function login(){

    const email =
    emailInput.value.trim();

    const password =
    passwordInput.value;


    if(!email || !password){

        loginMessage.textContent =
        "من فضلك اكتب البريد الإلكتروني وكلمة المرور.";

        return;
    }


    loginButton.disabled = true;

    loginButton.textContent =
    "جاري تسجيل الدخول...";


    const { data, error } =
    await supabaseClient.auth.signInWithPassword({

        email:
        email,

        password:
        password

    });


    if(error){

        console.error(error);

        loginMessage.textContent =
        "البريد الإلكتروني أو كلمة المرور غير صحيحة.";

        loginButton.disabled = false;

        loginButton.textContent =
        "تسجيل الدخول";

        return;
    }


    loginMessage.textContent = "";


    showDashboard();

}


/*
==========================================
إظهار لوحة التحكم
==========================================
*/

function showDashboard(){

    loginPage.classList.add("hidden");

    dashboard.classList.remove("hidden");

    loadBookings();

}


/*
==========================================
تحميل الحجوزات
==========================================
*/

async function loadBookings(){

    bookingsTable.innerHTML = `

        <tr>

            <td
                colspan="7"
                class="empty"
            >
                جاري تحميل الحجوزات...
            </td>

        </tr>

    `;


    const { data, error } =
    await supabaseClient
    .from("bookings")
    .select("*")
    .order(
        "booking_date",
        {
            ascending:false
        }
    );


    if(error){

        console.error(error);

        bookingsTable.innerHTML = `

            <tr>

                <td
                    colspan="7"
                    class="empty"
                >
                    حدث خطأ أثناء تحميل الحجوزات.
                </td>

            </tr>

        `;

        return;
    }


    bookings =
    data || [];


    updateStatistics();

    renderBookings();

}


/*
==========================================
الإحصائيات
==========================================
*/

function updateStatistics(){

    document.getElementById(
        "allCount"
    ).textContent =
    bookings.length;


    document.getElementById(
        "newCount"
    ).textContent =
    bookings.filter(
        item =>
        item.status === "new"
    ).length;


    document.getElementById(
        "workingCount"
    ).textContent =
    bookings.filter(
        item =>
        item.status === "in_progress"
    ).length;


    document.getElementById(
        "completedCount"
    ).textContent =
    bookings.filter(
        item =>
        item.status === "completed"
    ).length;

}


/*
==========================================
عرض الحجوزات
==========================================
*/

function renderBookings(){

    const search =
    searchInput.value
    .trim()
    .toLowerCase();


    const filter =
    statusFilter.value;


    const filtered =
    bookings.filter(
        booking => {

            const matchesSearch =

                !search ||

                String(
                    booking.phone || ""
                )
                .toLowerCase()
                .includes(search)

                ||

                String(
                    booking.address || ""
                )
                .toLowerCase()
                .includes(search);


            const matchesStatus =
            !filter ||
            booking.status === filter;


            return (
                matchesSearch &&
                matchesStatus
            );

        }
    );


    if(filtered.length === 0){

        bookingsTable.innerHTML = `

            <tr>

                <td
                    colspan="7"
                    class="empty"
                >
                    لا توجد حجوزات.
                </td>

            </tr>

        `;

        return;
    }


    bookingsTable.innerHTML =
    filtered.map(
        booking => {

            const date =
            new Date(
                booking.booking_date
            );


            const formattedDate =
            date.toLocaleString(
                "ar-EG"
            );


            return `

                <tr>

                    <td>
                        ${escapeHTML(formattedDate)}
                    </td>


                    <td>
                        ${escapeHTML(
                            booking.service_type
                        )}
                    </td>


                    <td>
                        ${escapeHTML(
                            booking.phone
                        )}
                    </td>


                    <td>
                        ${escapeHTML(
                            booking.address
                        )}
                    </td>


                    <td>
                        ${escapeHTML(
                            booking.payment_method
                        )}
                    </td>


                    <td>

                        <select
                            class="status"
                            onchange="
                                changeStatus(
                                    '${booking.id}',
                                    this.value
                                )
                            "
                        >

                            ${createStatusOptions(
                                booking.status
                            )}

                        </select>

                    </td>


                    <td>

                        <button
                            class="delete-btn"
                            onclick="
                                deleteBooking(
                                    '${booking.id}'
                                )
                            "
                        >
                            حذف
                        </button>

                    </td>

                </tr>

            `;

        }
    ).join("");

}


/*
==========================================
اختيارات الحالة
==========================================
*/

function createStatusOptions(
    currentStatus
){

    return Object.entries(
        statusNames
    )
    .map(
        ([key,value]) => {

            return `

                <option
                    value="${key}"
                    ${
                        key === currentStatus
                        ? "selected"
                        : ""
                    }
                >
                    ${value}
                </option>

            `;

        }
    )
    .join("");

}


/*
==========================================
تغيير حالة الحجز
==========================================
*/

async function changeStatus(
    id,
    status
){

    const { error } =
    await supabaseClient
    .from("bookings")
    .update({
        status:status
    })
    .eq(
        "id",
        id
    );


    if(error){

        console.error(error);

        alert(
            "حدث خطأ أثناء تغيير حالة الحجز."
        );

        return;
    }


    await loadBookings();

}


/*
==========================================
حذف الحجز
==========================================
*/

async function deleteBooking(
    id
){

    const confirmed =
    confirm(
        "هل أنت متأكد من حذف هذا الحجز؟"
    );


    if(!confirmed){

        return;
    }


    const { error } =
    await supabaseClient
    .from("bookings")
    .delete()
    .eq(
        "id",
        id
    );


    if(error){

        console.error(error);

        alert(
            "حدث خطأ أثناء حذف الحجز."
        );

        return;
    }


    await loadBookings();

}


/*
==========================================
تأمين النصوص
==========================================
*/

function escapeHTML(
    value
){

    return String(
        value ?? ""
    )
    .replace(
        /[&<>"']/g,
        function(character){

            const entities = {

                "&":
                "&amp;",

                "<":
                "&lt;",

                ">":
                "&gt;",

                '"':
                "&quot;",

                "'":
                "&#039;"

            };

            return entities[
                character
            ];

        }
    );

}


/*
==========================================
الأحداث
==========================================
*/

loginButton.addEventListener(
    "click",
    login
);


passwordInput.addEventListener(
    "keydown",
    function(event){

        if(
            event.key === "Enter"
        ){

            login();

        }

    }
);


searchInput.addEventListener(
    "input",
    renderBookings
);


statusFilter.addEventListener(
    "change",
    renderBookings
);


refreshButton.addEventListener(
    "click",
    loadBookings
);


logoutButton.addEventListener(
    "click",
    async function(){

        await supabaseClient.auth.signOut();

        location.reload();

    }
);


/*
==========================================
فحص تسجيل الدخول عند فتح الصفحة
==========================================
*/

async function checkSession(){

    const {
        data
    } =
    await supabaseClient.auth.getSession();


    if(
        data &&
        data.session
    ){

        showDashboard();

    }

}


checkSession();

</script>

</body>
</html>

<!نوع سند html>
<html dir="rtl" lang="fa">
<سر>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>پلتفرم وحدت: اجتماعي و همزيستي مسالمت‌آميز</title>
    <سبک>
        بدنه {فونت-خانواده: 'Tahoma'، sans-serif؛ پس‌زمینه: linear-gradient(to bottom, #f0f8f0, #e8f5e8)؛ تراز متن: مرکز؛ حاشیه: 0؛ فاصله بین خطوط: 20px؛ رنگ: #006400؛ }
        .logo {اندازه فونت: ۲۸ پیکسل؛ رنگ: #۰۰۶۴۰۰؛ حاشیه پایین: ۲۰ پیکسل؛ وزن فونت: پررنگ؛ }
        ورودی، دکمه، انتخاب { margin: 10px; padding: 12px; border: 1px solid #006400; border-radius: 5px; width: 200px; }
        دکمه { پس‌زمینه: #۰۰۶۴۰۰; رنگ: سفید; مکان‌نما: اشاره‌گر; }
        دکمه: شناور { پس‌زمینه: #004d00; }
        #form, #admin { نمایش: هیچ؛ حاشیه بالا: 20 پیکسل؛ }
        #requests { text-align: right; margin-top: 20px; }
        جدول { عرض: ۸۰٪؛ حاشیه: ۲۰ پیکسل خودکار؛ حاشیه-جمع: جمع؛}
        th, td { border: 1px solid #ccc; padding: 8px; text-align: right; }
    </style>
</head>
<بدنه>
    <h1 class="logo">؟؟ وَحْدَة: طراحي الگوي پلتفرم جامع خدمات اجتماعي يكپارچه</h1>
    <p> نوين در تحقق عدالت و تقويت همزيستي مسالمت‌آميز ميان مسلمين</p>
    
    <div id="ورود">
        <input type="tel" id="phone" placeholder="شماره موبايل (مثال: 09123456789)">
        <button onclick="register()">ثبت‌نام / ورود</button>
    </div>
    
    <div id="form">
        <h2>نيازسنجي هوشمند (بخش محلي و منطقه‌اي)</h2>
        <input type="number" id="income" placeholder="درآمد ماهانه (ميليون ريال)">
        <input type="number" id="family" placeholder="تعداد اعضاي خانواده">
        <select id="crisis">
            <option value="0">بدون بحران</option>
            <option value="1">بحران (سيل، زلزله، جنگ)</option>
        </select>
        <button onclick="suggestService()">پیشنهاد خدمت (AI اخلاق‌محور)</button>
    </div>
    
    <div id="admin">
        <h2>پنل نظارت چندذي‌نفعي (ادمين)</h2>
        <p>نام کاربري: admin | رمز: vahdat1404 (برای ورود، صفحه رو رفرش کن و دوباره امتحان کن)</p>
        <button onclick="showRequests()">نمایش درخواست‌ها</button>
        <button onclick="exportExcel()">خروجی اکسل (CSV)</button>
        <div id="درخواست‌ها"></div>
    </div>

    <اسکریپت>
        اجازه دهید درخواست‌ها = JSON.parse(localStorage.getItem('vahdat_requests')) || [];
        اجازه دهید userPhone = localStorage.getItem('vahdat_user');

        تابع ثبت () {
            بگذارید تلفن = document.getElementById('تلفن').value;
            اگر (تلفن && phone.length >= 11) {
                alert('کد تأييد شبيه‌سازي‌شده: 1234 (در نسخه واقعي، ارسال پيامک مي‌شود)');
                کاربر تلفن = تلفن؛
                localStorage.setItem('vahdat_user', phone);
                document.getElementById('ورود').style.display = 'هیچ';
                document.getElementById('فرم').style.display = 'بلوک';
                document.getElementById('admin').style.display = 'block'; // برای سادگی، ادمین هم باز می‌شه
            } در غیر این صورت {
                alert('لطفاً شماره موبايل معتبر وارد كنيد.');
            }
        }

        تابع suggestService() {
            بگذارید درآمد = parseFloat(document.getElementById('درآمد').value) || 0;
            ‎let family = parseInt(document.getElementById('family').value) || 1;‎
            بگذارید بحران = parseInt(document.getElementById('بحران').value) || 0;
            
            // الگوريتم اولويتبندي از طرح: بدون تبعيض، بر اساس عدالت ملموس
            اجازه دهید امتیاز = (درآمد * 0.4) + (خانواده * 0.2) + (بحران * 0.3) + (درآمد < 5 ? 0.1: 0); // امتياز پايين = نياز بيشتري دارد
            اجازه سرویس = امتیاز < 3 ? 'کمک امدادی منطقه‌ای (بحران‌زدایی با هلال احمر)' :
                         نمره < 5 'مشاوره حقوقي محلي (حقوق شهروندي برابر)' :
                         'آموزش مهارتهای التیام اجتماعي (كارگاههاي همزيستي)';
            
            alert('پیشنهاد خدمت: ' + service + '\nامتیاز عدالت: ' + score.toFixed(2));
            
            درخواست‌ها.push({
                تلفن: کاربرتلفن،
                خدمت: سرویس،
                امتیاز: score.toFixed(2),
                برچسب زمان: new Date().toLocaleString('fa-IR')
            });
            localStorage.setItem('vahdat_requests', JSON.stringify(requests));
            alert('درخواست در بلاکچین شبه‌سازی‌شده ثبت شد (شفافیت تضمین‌شده).');
        }

        تابع showRequests() {
            let html = '<table><tr><th>شماره موبايل</th><th>خدمت پيشنهادي</th><th>امتياز</th><th>زمان</th></tr>';
            درخواست‌ها.برای‌هر‌یک(r => {
                html += `<tr><td>${r.phone}</td><td>${r.service}</td><td>${r.score}</td><td>${r.timestamp}</td></tr>`;
            });
            html += '</table>';
            document.getElementById('requests').innerHTML = html;
        }

        تابع exportExcel() {
            let csv = 'شماره موبايل,خدمت پيشنهادي,امتياز,زمان\n' +
                      requests.map(r => `${r.phone},${r.service},${r.score},"${r.timestamp}"`).join('\n');
            بگذارید یک = document.createElement('a');
            a.href = 'data:text/csv;charset=utf-8,' + encodeURIcomponent('\ufeff' + csv); // BOM برای اکسل فارسی
            a.download = 'vahdat-requests.csv';
            یک کلیک ()
            alert('فايل CSV دانلود شد – در اکسل باز کن و ببين عدالت چطور کار مي‌کنه!');
        }

        // اگر قبلاً لاگین کردی، مستقیم برو به فرم
        اگر (تلفن کاربر) {
            document.getElementById('ورود').style.display = 'هیچ';
            document.getElementById('فرم').style.display = 'بلوک';
            document.getElementById('admin').style.display = 'block';
            درخواست‌ها را نمایش بده();
        }
    </script>
</body>
</html>

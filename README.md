# مختبر دفع المسيّرات | Drone Propulsion Lab

**المبرمج مرتضى · Programmer Mortada**

حاسبة دفع هندسية حقيقية للمسيّرات متعددة المراوح — مثل eCalc السويسري وMotoCalc الأمريكي، بالعربي والإنجليزي ومجاناً. تدخل المحرك (KV) والمروحة والبطارية والوزن الكلي، فيحسب المشروع فعلياً:

- نسبة الدفع/الوزن، خانق التحويم (بعدّاد متحرك)، أقصى دفع كلي ولكل محرك
- زمن التحويم والطيران المختلط التقديري، تيار وقدرة التحويم، كفاءة g/W
- فحوص سلامة حقيقية: حدود تيار المحرك وESC والبطارية (C×السعة)، تصادم المراوح من قطر الإطار، سرعة طرف المروحة (ماخ)، حمل القرص
- منحنيات دفع/قدرة مقابل الخانق، وأثر الحمولة الإضافية على الزمن والخانق
- مقارنة إعدادات محفوظة جنباً إلى جنب + تصدير تقرير JSON/CSV + نسخ ملخص
- لوحة تحكم حية بارزة، تصميم زجاجي حديث بأنيميشن (سرعة دوران شعار المروحة مرتبطة بدورات التحويم الفعلية)، ومساعد **صابونة AI** 🔴 يجيب عن أسئلة المشروع وبياناتك محلياً، والأسئلة العامة عبر موقع صابونة — بدون أي مفتاح API من المستخدم.

المعادلات: دفع المروحة `T = Ct·ρ·n²·D⁴` وقدرتها `P = Cp·ρ·n³·D⁵`، وكثافة الهواء من الارتفاع والحرارة. يمكن إدخال Ct/Cp مقاسين من منصة دفع فعلية. النتائج تقديرات هندسية للتخطيط — تحقق دائماً بقياس دفع فعلي قبل الطيران.

## المعاينة
https://murtaza-omr.github.io/drone-propulsion-lab/

## طريقة الاستخدام
1. افتح رابط المعاينة واختر مثالاً قريباً من مسيّرتك (FPV حر، مدى طويل، كاميرا، Cinewhoop، مسح، زراعي).
2. عدّل الوزن الكلي وKV والمروحة والبطارية لقيم أجزائك الحقيقية من ورقات البيانات.
3. راقب لوحة التحكم: خانق تحويم صحي 35–60%، ودفع/وزن فوق 2، ولا تحذيرات حمراء.
4. جرّب بدائل (4S مقابل 6S، مروحة أكبر) واحفظ كل إعداد في تبويب المقارنة.
5. صدّر التقرير، ثم تحقق بقياس دفع فعلي واختبار طيران تدريجي آمن.

---

A real engineering propulsion calculator for multirotor drones — like Switzerland's eCalc and the US MotoCalc, in Arabic and English, free. Enter motor KV, propeller, battery and all-up weight, and it actually computes:

- Thrust-to-weight, hover throttle (animated gauge), max total/per-motor thrust
- Hover and estimated mixed flight time, hover current/power, efficiency in g/W
- Real safety checks: motor/ESC/battery (C×capacity) current limits, prop collision from frame diagonal, tip speed (Mach), disk loading
- Thrust/power vs throttle curves and added-payload effect on time and throttle
- Side-by-side saved-setup comparison + JSON/CSV report export + copy summary
- Prominent live dashboard, modern glass design with animation (the logo prop spin speed follows your actual hover RPM), and the **Sabouna AI** 🔴 assistant answering project/your-data questions locally and general questions via the Sabouna site — no API key from the user, ever.

Equations: propeller thrust `T = Ct·ρ·n²·D⁴`, power `P = Cp·ρ·n³·D⁵`, air density from altitude and temperature. Measured Ct/Cp from a real thrust stand can be entered. Results are engineering estimates for planning — always verify with real thrust measurement before flying.

## Preview
https://murtaza-omr.github.io/drone-propulsion-lab/

## How to use
1. Open the preview and pick a preset close to your drone (freestyle FPV, long-range, camera, cinewhoop, survey, agricultural).
2. Edit AUW, KV, propeller and battery to your real parts' datasheet values.
3. Watch the dashboard: healthy hover throttle 35–60%, TWR above 2, no red warnings.
4. Try alternatives (4S vs 6S, bigger prop) and save each in the Compare tab.
5. Export the report, then verify on a thrust stand and with gradual safe flight testing.

**المبرمج مرتضى / Programmer Mortada**

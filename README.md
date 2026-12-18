# ပြေစာ Calculator Pro — Android APK

## GitHub နဲ့ APK Build လုပ်ရန်
1. ဒီ ZIP ကိုဖြည်ပါ။
2. GitHub မှာ repository အသစ်တစ်ခုဖန်တီးပါ။
3. ZIP ထဲက ဖိုင်/ဖိုဒါအားလုံးကို repository root ထဲ upload လုပ်ပါ။
4. `Actions` tab ကိုဖွင့်ပြီး `Build Android APK` workflow ကို run လုပ်ပါ (သို့) `main` branch ကို push လုပ်ပါ။
5. Workflow အောင်မြင်သွားလျှင် `Artifacts` အောက်က `PyaySarCalculatorPro-debug-apk` ကို download လုပ်ပါ။
6. ZIP artifact ကိုဖြည်ပြီး `app-debug.apk` ကို Android ဖုန်းတွင် install လုပ်ပါ။

## Offline အသုံးပြုမှု
- Calculator, Option LocalStorage, Batch နှင့် CSV export တို့သည် offline အလုပ်လုပ်သည်။
- SheetJS library ကို CDN မှရယူနိုင်ပါက `.xlsx` ဖိုင်ထုတ်ပေးမည်။ Internet မရှိ၍ library မရပါက Excel ဖြင့်ဖွင့်နိုင်သော `.csv` ကိုထုတ်ပေးမည်။
- ပထမဆုံး online အချိန်မှာ XLSX library ကိုရယူနိုင်သည်။ အပြည့်အဝ offline XLSX ထုတ်ရန် SheetJS library ကို local asset အဖြစ် ထည့်သွင်းရန်လိုသည်။

## Package
`com.moetainyan.pyaysarcalculator`

## Build
GitHub Actions သည် JDK 17 နှင့် Gradle 8.9 ကို အသုံးပြုသည်။

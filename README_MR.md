# Hotel Aswad 2.0 — Android Studio Project

हा Android WebView wrapper आहे. `app/src/main/assets/index.html` मध्ये Premium HTML आवृत्ती समाविष्ट आहे.

## APK कसा बनवायचा
1. Android Studio (Jellyfish किंवा नंतरची आवृत्ती) उघडा.
2. `Hotel_Aswad_2_0_Android_Project` फोल्डर Open करा.
3. Gradle Sync पूर्ण होऊ द्या. Android SDK Platform 35 आणि JDK 17 उपलब्ध असणे आवश्यक आहे.
4. Build → Build Bundle(s) / APK(s) → Build APK(s) निवडा.
5. Debug APK येथे मिळेल: `app/build/outputs/apk/debug/app-debug.apk`.

## महत्त्वाच्या मर्यादा / पुढील उत्पादनपूर्व काम
- या वातावरणात Android SDK/Gradle उपलब्ध नसल्यामुळे APK compile किंवा device-test केलेला नाही.
- HTML मधील Tailwind, Google Fonts, Font Awesome आणि QR library CDN वरून येतात; त्यामुळे पहिल्या लोडसाठी इंटरनेट आवश्यक आहे.
- ऑर्डर सध्या HTML मध्ये उपलब्ध WhatsApp/local-device flow वर अवलंबून आहेत. Cloud database, staff multi-device sync आणि live push notifications जोडलेले नाहीत.
- वास्तविक UPI/payment gateway जोडलेला नाही. Payment सुरू करण्यापूर्वी merchant onboarding, server-side order verification आणि webhook validation आवश्यक आहे.
- Admin PIN / permissions हे client-side HTML मध्ये असतील तर ते production-grade सुरक्षा नाही. सार्वजनिक वापरापूर्वी server-side authentication आणि role-based access control implement करणे आवश्यक आहे.
- ग्राहकांची वैयक्तिक माहिती गोळा करण्यापूर्वी privacy policy, consent आणि सुरक्षित retention लागू करा.

हा source project आहे; तयार, signed किंवा Play Store-ready APK नाही.

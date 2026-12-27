# FF ARENA — Android starter project

यह Android Studio के लिए Firebase-आधारित starter source project है। इसमें Free Entry tournament flow, mobile-auth setup की जगह, tournament listing, player registration, staff-role gate और तुम्हारे बताए placement/kill scoring नियम शामिल हैं।

## शामिल scoring नियम
- Placement: 1st=12, 2nd=9, 3rd=8, 4th=7, 5th=6, 6th=5, 7th=4, 8th=3, 9th=2, 10th=1, 11th=0, 12th=0
- हर kill = 1 point
- Total = placement points + kills
- Squad format: 48 players / 12 squads / 4 players per squad
- Entry: Free registration only. इसमें paid entry या cash-prize collection नहीं है।

## Android Studio में खोलना
1. ZIP extract करो और Android Studio में `FF_ARENA_Android` folder खोलो।
2. Android Studio/Gradle sync पूरा होने दो।
3. Firebase Console में नया Firebase project बनाओ।
4. Android app add करो, package name बिल्कुल `com.ffarena.app` रखो।
5. Authentication > Sign-in method में Phone provider enable करो।
6. Firestore Database बनाओ और `firestore.rules` publish करो।
7. Firebase Console से `google-services.json` डाउनलोड करके `app/` folder में रखो।
8. Firebase Authentication में test phone numbers configure करके पहले testing करो।
9. Android Studio में Run दबाकर emulator या अपने Android device पर चलाओ।

## जरूरी production काम
यह starter project है, production-ready प्रकाशित ऐप नहीं। इस संस्करण में SMS OTP callback flow, secure server-side admin provisioning, squad/team assignment, full score-entry UI, automated ranking queries, abuse protection, privacy policy, testing और Play Store release अभी पूरे करने होंगे। Phone login के लिए Firebase Console में SHA fingerprints / app verification भी configure करने पड़ सकते हैं।

## Owner और multiple admins
किसी user को client app से अपना role बदलने की अनुमति नहीं है। पहले Owner account और staff roles को trusted Firebase Admin SDK / Cloud Functions से provision करना होगा। `users/{uid}.role` में सीधे client-side role assignment मत करना। शुरुआती roles: `PLAYER`, `MODERATOR`, `ADMIN`, `OWNER`।

## सुरक्षा
- `firestore.rules` में users अपने profile role को बदल नहीं सकते।
- Tournament creation और score writes staff तक सीमित हैं।
- Room credentials सार्वजनिक tournament documents में न रखें; production में अलग restricted document और सीमित read rules बनाएं।
- असली खिलाड़ियों का फोन नंबर या UID सार्वजनिक leaderboard में न दिखाएं।
- केवल वैध, free-entry tournament flow रखें और platform/game publisher की शर्तें मानें।

## विज्ञापन
AdMob को इस starter में शामिल नहीं किया गया है। पहले ऐप, privacy policy, consent, audience settings और Google की मौजूदा publisher requirements की समीक्षा आवश्यक है।

**Privacy Policy**

This policy applies to Outing Time (formerly ActiAI), provided by Jae Wook Kim (the Service Provider). No registration or account is required.

**How place searches and forecasts are processed**

On iOS version 2.0.0 and later, Apple MapKit processes the place names you enter to provide search suggestions and resolve your selected place. Apple WeatherKit uses the selected place’s coordinates to retrieve a forecast. The app calculates outing recommendations on your device. This iOS flow does not send those requests through the Service Provider’s servers. See [Apple’s Privacy Policy](https://www.apple.com/legal/privacy/) for Apple’s handling of data.

**Current location (iOS 2.2.0 and later)**

If you tap Current location, the app asks for permission to use your location while the app is in use. Approximate location is requested by default, and you can choose whether to share your precise location. The app reads your location once for that request; it does not track your location in the background. Your device turns the location into a city name using Apple’s geocoding service, and Apple WeatherKit uses the coordinates to retrieve that city’s forecast. The Service Provider does not receive or store your location. If you do not grant permission, you can still search for a city by name, and you can change the permission at any time in Settings.

**Notifications (iOS 2.3.0 and later)**

If you tap the bell on a result, the app asks for permission to send notifications and then reminds you about 30 minutes before a good time in that one city. These are local notifications: your iPhone schedules them from a forecast the app retrieved, and no push server is used. While you follow a city, iOS may also let the app briefly re-check that city’s forecast in the background through Apple WeatherKit, so the reminder can move or be removed when the weather changes; iOS decides when this happens, and it does not use your location. The city you follow is stored only on your device. Nothing about your notifications is sent to the Service Provider. You can turn the reminder off in the app’s Settings, and turn notifications off at any time in your iPhone’s Settings.

**Earlier versions**

Earlier versions and versions on other platforms that use the legacy service may send place queries and selected coordinates through Cloudflare Workers to OpenWeather to look up places and retrieve forecasts. The legacy service may cache those lookups to serve repeat requests. Where an older version requests a generated explanation, weather and activity context may also be processed through a Worker and Google Gemini to produce it.

**What is stored on your device?**

The app stores the following on your device so you can reuse them: preferences such as temperature unit, language and activity; recent place searches; favorite cities; the last place you checked; the city you follow for notifications; and simple usage counts (such as how many days the app was used) that help the app decide when to show things. To show Home Screen and Lock Screen widgets, the app shares a short forecast summary and the names of your favorite cities with its widget on the same device. This data is not sent to the Service Provider. Uninstalling the app removes its local app data from the device.

**Sharing**

If you use Invite someone, the app opens the iOS share sheet with the activity, city name and suggested time. Nothing is sent unless you choose where to share it.

**Children**

The Application is not used to knowingly solicit data from or market to children under the age of 13.

The Service Provider does not knowingly collect personally identifiable information from children. The Service Provider encourages all children to never submit any personally identifiable information through the Application and/or Services. The Service Provider encourage parents and legal guardians to monitor their children's Internet usage and to help enforce this Policy by instructing their children never to provide personally identifiable information through the Application and/or Services without their permission. If you have reason to believe that a child has provided personally identifiable information to the Service Provider through the Application and/or Services, please contact the Service Provider (by opening an issue at https://github.com/iamjaekim/legals/issues) so that they will be able to take the necessary actions. You must also be at least 16 years of age to consent to the processing of your personally identifiable information in your country (in some countries we may allow your parent or guardian to do so on your behalf).

**Security**

Location, place searches and forecast requests are processed only by the Apple services described above to provide the app’s features.

**Changes**

This Privacy Policy may be updated from time to time for any reason. The Service Provider will notify you of any changes to their Privacy Policy by updating this page with the new Privacy Policy. You are advised to consult this Privacy Policy regularly for any changes, as continued use is deemed approval of all changes.

This policy was last updated on 2026-12-31.

**Your Consent**

By using the Application, you are consenting to the processing of your information as set forth in this Privacy Policy now and as amended by the Service Provider.

**Contact Us**

If you have any questions regarding privacy while using the Application, or have questions about the practices, please contact the Service Provider by opening an issue at https://github.com/iamjaekim/legals/issues.

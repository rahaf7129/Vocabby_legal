# Vocabby Privacy Policy

**Draft for review · 15 December 2026**

Vocabby is an English vocabulary and practice app. Your learning library is stored on your device. Account sign-in, purchases, and online AI tools involve the specific data described below.

## Learning data on your device

Vocabby stores your saved words, notes, learning progress, and saved practice and AI results in the app’s local storage. Vocabby does not provide cloud sync for this library. Device backups, if enabled, are managed through your Apple device settings. Review reminders are scheduled on your device and can be turned off in iOS Settings.

If you record a Shadowing attempt, Vocabby uses the microphone and on-device speech recognition to transcribe it. The recording is stored temporarily for playback during the attempt and is cleared when you retry, move to another sentence, or leave the exercise. The audio and transcript from this exercise are processed on your device.

## Accounts and security

Firebase Authentication processes the information needed to sign you in, manage your session, and handle email verification or password recovery. This can include your email address, display name, account identifier, and sign-in provider. If you use Sign in with Apple or Google, the details shared depend on the provider and your choices. Firebase App Check helps verify that requests to the AI service come from an authorized app instance.

## Online AI tools

When you use an online AI tool, Vocabby sends the input needed for that request to its Vercel backend. The backend may send it to Google’s Gemini API. Examples include a selected word, a sentence you submit for correction, or selected terms and exercise settings. These tools do not upload your entire library, saved notes, or full practice history. Leave personal or confidential details out of AI inputs.

Vocabby uses Upstash Redis to enforce request and usage limits and temporarily cache responses. Cached responses can reflect submitted text. The backend records operational information such as errors, cache events, and token counts. When a request requires Plus, the backend also processes sign-in and purchase verification information to check your access and applicable usage allowance.

## Purchases

Apple processes App Store purchases and payment information. Vocabby uses StoreKit 2 transaction information to verify subscriptions, provide access, and restore eligible purchases. The app may use an account token to associate a purchase with a Vocabby account. Vocabby does not receive your full payment-card details.

## Retention, deletion, and choices

Learning content stays in local app storage until you remove it or delete the app. In **Settings → Delete account**, you can initiate deletion of your Firebase account and the learning records associated with that account on the current device. Any original local library retained after copying it to an account, and copies in device backups, are separate. Account deletion does not cancel an App Store subscription. Manage or cancel it through your Apple Account.

Cached AI responses and usage records expire according to their configured limits or billing periods. Account deletion does not immediately remove those records or copies held by service providers. Apple manages its own transaction records. You can stop sending AI inputs by choosing not to use the online AI tools. You can revoke microphone, speech recognition, and notification permissions in iOS Settings.

For privacy questions or requests about your data, email **Rahafmmqq@gmail.com**. If you contact us, we receive your email address and any information you include so we can respond.

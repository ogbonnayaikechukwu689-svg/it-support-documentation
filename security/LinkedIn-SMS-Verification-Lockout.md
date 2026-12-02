# LinkedIn Lockout: SMS Verification Code Not Delivered

**Date:** 28 Nov 2026
**Category:** Account access / Authentication
**Status:** Resolved

## Symptom
![LinkedIn error: maximum number of attempts reached](../images/linkedin-max-attempts-error.jpeg)
I could not sign in to LinkedIn. After I entered my password and the captcha, LinkedIn asked me to verify my phone number. The SMS code never arrived. After several attempts, the page said: "You have reached the maximum number of attempts. Please try again at a later date."

## Diagnosis
- The message was a phone verification lock, not an account restriction.
- Cause: SMS delivery failed on my Nigerian number, and repeated attempts triggered the lock.

## What I tried
1. Stopped retrying the phone step to avoid making the lock worse.
2. Opened the LinkedIn help form. It led me to an account restriction appeal form, which did not match my problem, so I did not use it.
3. Contacted LinkedIn support through Instagram DM, without sharing any password or code.
4. Reset my password and signed back in.

## Fix
![Two-factor authentication turned on with an authenticator app](../images/linkedin-2fa-enabled.jpeg)
Enabled two-factor authentication (2FA) with Microsoft Authenticator, so I no longer depend on SMS.

## Problem during the fix
![LinkedIn error: Please enter the correct code](../images/linkedin-incorrect-code-error.jpeg)
LinkedIn showed "Please enter the correct code" when I confirmed the authenticator code.
- Checked that the code had not expired (they change every 30 seconds)
- Synced the phone time in the app settings
- Removed the old entry and scanned a fresh QR code
- The new code was accepted

## Prevention
- Saved recovery codes offline
- Turned on authenticator backup
- Reviewed signed-in devices and signed out any I did not recognize

## Lessons learned
- Read the error message carefully. "Maximum attempts" was a lock, not a ban.
- SMS is unreliable. An authenticator app works without network.
- Authenticator codes depend on correct phone time.
- Never share codes, QR codes or setup keys, and be careful with fake "support" accounts on social media.

# BrightenChat: Secure Class Messaging for Universities

> Final Year Project · Bachelor of Computer Science (Cyber Security), Universiti Tenaga Nasional (UNITEN), 2026
>
> This repository is a **case study**: it documents the design, security decisions and testing of the project. The source code is not included.

![Platform](https://img.shields.io/badge/platform-Flutter-02569B) ![Backend](https://img.shields.io/badge/backend-Firebase-FFCA28) ![Framework](https://img.shields.io/badge/secure%20dev-NIST%20SSDF-informational)

---

## The problem

Class groups at university usually run on WhatsApp or Telegram, so students and lecturers have to share personal phone numbers, and the university has no control over who joins or what happens to the data.

I surveyed **50 UNITEN students** before building:
- **All** used WhatsApp or Telegram for class groups
- **80%** were uncomfortable sharing their phone number
- **98%** wanted a platform built for university use

## What it does

- **Restricted sign-up**: only UNITEN email addresses can register
- **Three roles**: students, lecturers and admins, each with different permissions
- **Encrypted class groups**: messages are encrypted on the device before they are sent
- **Verified announcements**: lecturers' announcements are digitally signed, and students see a *Verified* badge
- **Private message requests**: a student must request a private chat and the lecturer must accept it
- **Announcement reply threads**: discussion stays attached to the announcement it belongs to
- **Semester group setup**: an admin uploads a CSV to create class groups automatically

## Architecture

```mermaid
flowchart LR
    A[Flutter app<br/>Android / iOS] -- ciphertext only --> B[(Cloud Firestore)]
    A -- sign-in --> C[Firebase Authentication]
    B -- security rules<br/>enforce roles --> B
    A -. private keys stay on device .- D[Android Keystore /<br/>iOS Keychain]
```

## Security design

The project followed the **NIST Secure Software Development Framework (SSDF)**.

| Goal | How it is achieved |
|---|---|
| **Confidentiality** | Each class group has its own AES-256 key. Messages are encrypted on the device, so the server, and even the admin, only ever store ciphertext. |
| **Key distribution** | The group key is shared with each member by encrypting it with that member's RSA-2048 public key (hybrid encryption). |
| **Key protection** | Private keys never leave the device. They are stored in the Android Keystore or the iOS Keychain. |
| **Integrity and authenticity** | Lecturer announcements are signed with RSA and SHA-256. A changed announcement fails verification. |
| **Access control** | Role-based access control is enforced both in the app and in Firestore security rules, so the server rejects a request even if the app is bypassed. |

**Why AES and RSA together?** AES is fast, so it suits encrypting many messages. RSA lets the AES key reach each member without a shared secret in advance. Signatures serve a different goal: proving who wrote a message and that it was not changed.

## Security testing

I tested the app the way an attacker would:

| Test | Expected result | Result |
|---|---|---|
| Inspect stored messages in the database | Only ciphertext is visible | ✅ Pass |
| Change a signed announcement | Signature check fails | ✅ Pass |
| Student tries to read admin data | Request denied by rules | ✅ Pass |
| Register with a non-UNITEN email | Registration blocked | ✅ Pass |
| Write to an archived group | Request denied | ✅ Pass |

## Limitations and what I would do next

I'm listing these openly because finding them was part of the security work.

- **Email domain check is client-side.** The non-UNITEN block happens in the app. In production I would enforce it on the server with a Cloud Function or an auth rule.
- **AES-CBC has no built-in integrity check.** I would move to AES-GCM, or add a MAC.
- **Group key rotation.** When a member leaves, the group key should be rotated.
- **Single-device keys.** Keys live on one device only, so a lost phone needs a recovery process and multi-device key sync.
- **Files are not encrypted** yet, and push notifications are not implemented.
- **Simulated LMS integration.** Group creation uses a CSV instead of a live university API.
- **Prototype testing only.** Tested on a simulator, with no real-user acceptance testing or independent penetration test.

## Tech stack

Flutter (Dart) · Firebase Authentication · Cloud Firestore · Firestore Security Rules · AES-256 · RSA-2048 · SHA-256 · Android Keystore / iOS Keychain

## What I learned

- Security rules on the server matter more than checks in the app, because the app can be bypassed.
- Encryption is the easy part. Key management (sharing, storing, rotating and recovering keys) is the hard part.
- Talking to users first changed the design. Supervisor feedback led to the private message request system and the announcement reply threads.

---

**Author:** Nur Afifah Binti Ainul Rahman · [LinkedIn](https://www.linkedin.com/in/nur-afifah-a-1a8b83287)

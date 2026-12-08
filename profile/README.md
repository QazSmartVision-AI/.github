# QazSmartVision.AI

**Computer vision SDKs for identity verification and vehicle recognition, plus on-premises video analytics.**

Verify identities with face, palm, and ID document checks. Read license plates, recognize vehicle attributes, and flag events in camera footage for review. Depending on the product, processing runs on Android or iOS devices or on your own Windows or Linux servers.

[Website](https://qazsmartvision.com/) · [Documentation](https://qazsmartvision.com/resources/documentation) · [Try online](https://web.qazsmartvision.com/) · [Hugging Face](https://huggingface.co/qazsmartvision) · [Request an evaluation](https://qazsmartvision.com/contact)

## NIST FRTE face recognition

Our submissions ranked in the **top three for both Visa–Border benchmarks** in NIST’s by-developer results.

| Evaluation | Submission | Rank | Visa–Border result | Ranking snapshot |
| --- | --- | --- | --- | --- |
| 1:1 verification | [`qazsmartvisionai-004`](https://face.nist.gov/frte/reportcards/11/qazsmartvisionai_004.html) | **#2** | 0.14% false non-match rate at a false match rate of 1 in 1 million | November 6, 2026 |
| 1:N identification | [`qazsmartvisionai_002`](https://face.nist.gov/frte/reportcards/1N/qazsmartvisionai_002.pdf) | **#3** | 0.13% false negative identification rate at a 0.3% false positive identification rate, with 1.6 million people enrolled | November 30, 2026 |

[See all 14 test conditions](https://www.qazsmartvision.com/face-recognition).

## Technologies

### Identity AI

Verify identities with face, palm, and document checks.

- [**Face Recognition**](https://qazsmartvision.com/face-recognition)
- [**Face Liveness Detection**](https://qazsmartvision.com/face-liveness-detection)
- [**Deepfake Detection**](https://qazsmartvision.com/deepfake-detection)
- [**Facial Attribute Analysis**](https://qazsmartvision.com/facial-attribute-analysis)
- [**Palm Recognition**](https://qazsmartvision.com/palm-recognition)
- [**ID Document Recognition & Verification**](https://qazsmartvision.com/id-document-recognition-verification)

### Vision AI

Recognize vehicles and license plates, and flag events in camera footage for review.

- [**License Plate Recognition**](https://qazsmartvision.com/license-plate-recognition)
- [**Vehicle Type Recognition**](https://qazsmartvision.com/vehicle-type-recognition)
- [**Fire & Smoke Detection**](https://qazsmartvision.com/fire-smoke-detection)
- [**Shoplifting Detection**](https://qazsmartvision.com/shoplifting-detection)
- [**Firearm Detection**](https://qazsmartvision.com/firearm-detection)

## Explore the SDKs

| SDK | What you can build | Platforms |
| --- | --- | --- |
| [Face SDK](https://qazsmartvision.com/face-sdk) | Face verification (1:1) and identification (1:N), passive liveness from a single image, face image quality, head pose and facial attributes. Deepfake detection on servers. | Android, iOS, Windows, Linux |
| [Palm Recognition SDK](https://qazsmartvision.com/palm-recognition-sdk) | Contactless palm enrollment and verification with the phone camera, matched on the device. | Android, iOS |
| [ID Document SDK](https://qazsmartvision.com/id-document-sdk) | Read 15,000+ identity document types from 200 countries and territories with OCR, MRZ and PDF417, extract the portrait, and run supported authenticity checks, including NFC chip verification on mobile. | Android, iOS, Windows, Linux |
| [Vehicle Recognition SDK](https://qazsmartvision.com/vehicle-recognition-sdk) | Read license plates and recognize vehicle make, model, body style and color. | Android, iOS, Windows, Linux |

Embedded builds of the Palm and Vehicle Recognition SDKs, for Raspberry Pi, NVIDIA Jetson and
custom boards, are available on request.

## Start with a sample app

- [FaceSDK-Mobile](https://github.com/QazSmartVision-AI/FaceSDK-Mobile): the Face SDK for
  Android (AAR) and iOS (XCFramework), with integration steps for Kotlin, Java and Swift.
- [FaceDemo-Android](https://github.com/QazSmartVision-AI/FaceDemo-Android): Kotlin Quickstart
  and Face Demo apps: face matching, passive liveness and live camera identification.
- [FaceDemo-iOS](https://github.com/QazSmartVision-AI/FaceDemo-iOS): the same Quickstart and
  Face Demo apps for iPhone and iPad, in SwiftUI.

## Enterprise solutions

- [KYC & Identity Verification](https://qazsmartvision.com/kyc-identity-verification): customer
  onboarding that combines ID document checks with a selfie, face liveness, deepfake detection
  and a 1:1 face match.
- [AI Video Surveillance](https://qazsmartvision.com/ai-video-surveillance): on-premises
  analytics for IP cameras that flag fire and smoke, shoplifting, firearms, license plates,
  vehicle types and known faces for review.

## Evaluate an SDK

Test any SDK on your own hardware, with your own images or camera streams, using a free
**30-day evaluation license**. Perpetual licenses are available for production.
[Request an evaluation](https://qazsmartvision.com/contact) or email
[info@qazsmartvision.com](mailto:info@qazsmartvision.com).

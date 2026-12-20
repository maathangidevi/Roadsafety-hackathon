# RakshakSMS

**Zero-Internet Crash Alert & Smart Triage System**  
Road Safety Innovation Challenge & Hackathon 2027  
Theme: **Emergency Care that Saves Crash Victims**

## Problem Statement

Crash victims in rural areas can lose critical time before emergency responders learn where the crash happened and what care may be needed. India's 2024 road-safety figures cited for this concept report **36.3 deaths per 100 road accidents** and **70.8% of road deaths in rural areas**, where internet connectivity may be weak or unavailable. A response workflow should not depend on mobile data to communicate an initial alert.

These figures are included as challenge-context statistics. See the Government of India's Ministry of Road Transport and Highways (MoRTH), *Road Accidents in India 2024*, for the underlying national report and definitions.

## Proposed Solution & Novelty

RakshakSMS models an edge-device crash alert that can be sent as a compact SMS over a 2G/GSM connection, without mobile internet. A **10-second false-alarm buffer** gives a rider time to cancel a trigger caused by a pothole, a dropped phone, or another non-crash impact. A bystander can add a **one-tap RED, YELLOW, or GREEN triage priority** so dispatchers can see an initial severity cue alongside the rider's medical details, impact estimate, location, and timestamp.

The dashboard previews a compact payload in this format:

```text
CRASH|Name|Medical|GForce|Location|Time|TRIAGE:LEVEL
```

## How to Run

Open `index.html` directly in any modern browser. No installation, internet connection, npm, Node.js, or build tools are required. Enter or keep the sample rider details, choose an impact force, and select **Simulate Crash Impact**. The optional alarm sound uses the browser's Web Audio API and may require the browser to allow audio playback.

This is a user-interface Proof of Concept: it **does not transmit an SMS or contact 108**. The gateway status, queue, and send event are simulated for demonstration.

## Honest Limitations & Failure Modes

- **False positives:** A pothole, fall, or dropped device can resemble a crash. The 10-second cancellation window reduces accidental alerts, but cannot eliminate false detections.
- **No signal:** SMS also needs cellular coverage. In a zero-signal dead zone, the alert cannot leave the device immediately. A production app would need persistent queueing, retries when service returns, and a clear pending-delivery state.
- **Simulated sensing:** Impact force and location are editable demo inputs. Production requires validated native Android/iOS accelerometer and location integrations, device-specific calibration, and background-execution testing.
- **Simulated gateway:** This page does not use a GSM modem, SIM, SMS API, or live ambulance dispatch connection. Native telephony and a verified dispatch integration are required.
- **Payload limits:** The dashboard reports JavaScript character count against a 160-character GSM-7 reference. Real SMS segment limits depend on encoding; Unicode content can reduce the per-segment character allowance. A production implementation must encode and segment messages correctly.
- **Operational safety:** Triage colors are an initial bystander signal, not a medical diagnosis. The workflow needs responder training, consent and privacy review, and field validation before deployment.

## Deployment Roadmap

1. Validate crash thresholds and cancellation behavior with rider groups and road-safety experts; test false positives across handset models.
2. Build native Android/iOS sensing, location capture, durable offline queuing, delivery acknowledgements, retry policy, and battery-conscious background behavior.
3. Run a controlled pilot with **108 Emergency Services / EMRI** and local ambulance partners, agreeing alert formats, escalation procedures, delivery monitoring, and data-retention rules.
4. Evaluate response-time and reliability outcomes, then expand through **CSR support or road-safety fund** partnerships for devices, field trials, connectivity, and operations.
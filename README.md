# Add-Face-Recognition-Home-Security-System

## 1. Introduction
This project is a home security system that uses a camera and face recognition to tell family members apart from strangers. The faces of the 4 or 5 family members are saved in advance. When someone enters the house, the system checks the face:
- **Known family member:** Nothing happens.
- **Unknown person:** The system sends a warning with a photo to the owner's mobile phone and plays a 5-second beep at home.
- **Owner response:** The owner can choose to trigger a police-style siren or ignore the alert.

## 2. Planned Features / Tasks
- [ ] Capture and store reference face encodings for 4–5 family members
- [ ] Set up live camera feed and real-time face recognition
- [ ] Trigger a 5-second local beep when an unknown face is detected
- [ ] Send mobile alert with the captured photo (e.g., via Telegram bot or email)
- [ ] Add remote control option to trigger or stop the police-style siren

## 3. Suggested Tech Stack
- **Language:** Python
- **Libraries:** OpenCV, `face_recognition` (or DeepFace), `pygame` / `playsound` (for beep and siren audio)
- **Alerts:** Telegram Bot API or Twilio (for instant phone photos and siren button)

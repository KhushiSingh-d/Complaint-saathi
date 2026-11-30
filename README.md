# Complaint Saathi

A voice-first prototype that helps older and low-literacy people in Kolkata and West Bengal report an online scam by speaking in Bengali, Hindi or English. The app asks short spoken questions, repeats each answer back for a yes or no, and prepares a complaint ready to copy and take to the police or bank.

Built for the Scaler x Wispr Flow "India Runs on Voice" hackathon. Theme: public infrastructure and civic services.

## Links

- Live demo: https://khushisingh-d.github.io/Complaint-saathi/
- Demo video: https://youtube.com/shorts/P0ZSwMX74AM?feature=shared

## Try it

Open the live link in Chrome on an Android phone, tap START and allow the microphone. It needs HTTPS and an internet connection, so opening `index.html` directly from a folder may not work. To run it on a computer, run `python -m http.server 8000` in this folder and open `http://localhost:8000` in Chrome.

## How it works

1. Checks how noisy the room is. If it is too loud, it asks the person to move somewhere quiet and private.
2. The person chooses a language, then answers six spoken questions: what happened, the amount, when, how it was paid, who contacted them, and what they were asked to do.
3. After every answer the app reads it back and waits for YES or NO, by voice or by tapping a large button.
4. The app waits up to 90 seconds for the person to speak. If speech still fails, a typing box appears.
5. It builds a complaint from the answers, which the person can copy or share.

## No secret keys

It is one HTML file. It uses the browser's built-in speech recognition and speech synthesis, with no API key, no server, no login and no stored data.

## Known limits

- Speech recognition accuracy varies by phone, browser, accent and language, and it needs internet.
- The complaint is an English template with the person's own words inserted as spoken. It is not translated.
- The app only prepares the complaint. The person submits it themselves, at cybercrime.gov.in or by calling the 1930 helpline.
- Browser speech services may process audio online, so the app does not claim full privacy. The app itself stores nothing.
- This is a prototype and has not been tested with real scam victims.
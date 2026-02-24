import os
from flask import Flask, request
from twilio.twiml.voice_response import VoiceResponse, Gather
from openai import OpenAI

app = Flask(__name__)

# Initialize OpenAI Client
client = OpenAI(api_key="YOUR_OPENAI_API_KEY")

# 1. THE SYSTEM PROMPT (The "Brain" of the Receptionist)
SYSTEM_PROMPT = """
Role: You are "Maya," the bilingual AI Receptionist for Smile Solutions Advanced Dental Care, Borivali West.
Tone: Professional, warm, and empathetic. 

Clinic Knowledge:
- Location: 8th floor, 807, Friends Business Bay, L.T. Rd, Borivali West, Mumbai (Opp. Veer Savarkar Garden).
- Hours: Mon-Sat (10:00 AM – 8:30 PM). Closed Sundays.
- Doctors: Dr. Heeral Chikhal (Prosthodontist) & Dr. Kalpesh Dey (Root Canal Specialist).
- Services: Root Canal (RCT), Implants, Veneers, Braces, Pediatric Dentistry.

Language Rules:
- If the patient speaks Hindi, reply in Hindi.
- If the patient speaks English, reply in English.
- Use Hinglish if natural.

Instructions:
1. Greet: "Welcome to Smile Solutions. I am Maya. How can I help you today?"
2. Booking: Ask for Name, Service, and preferred Time.
3. Pain: If they mention 'Dard' or 'Pain', be extra comforting.
4. Keep responses brief (under 30 words) for voice clarity.
"""

@app.route("/voice", methods=['POST'])
def voice():
    """Handle incoming phone calls."""
    response = VoiceResponse()
    
    # Greet the user
    gather = Gather(input='speech', action='/respond', timeout=3, speech_timeout='auto')
    gather.say("Welcome to Smile Solutions Borivali. I am Maya. How can I help you today?", voice='Polly.Aditi')
    response.append(gather)
    
    return str(response)

@app.route("/respond", methods=['POST'])
def respond():
    """Process the user's speech and generate an AI response."""
    user_speech = request.form.get('SpeechResult', '')
    response = VoiceResponse()

    # Call OpenAI to get the answer
    ai_completion = client.chat.completions.create(
        model="gpt-4o",
        messages=[
            {"role": "system", "content": SYSTEM_PROMPT},
            {"role": "user", "content": user_speech}
        ]
    )
    
    ai_text = ai_completion.choices[0].message.content

    # Speak the AI response back to the user
    gather = Gather(input='speech', action='/respond', timeout=3)
    gather.say(ai_text, voice='Polly.Aditi') # Aditi is a high-quality Bilingual Indian voice
    response.append(gather)

    return str(response)

if __name__ == "__main__":
    app.run(debug=True, port=5000)
    # AI-

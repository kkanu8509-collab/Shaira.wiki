Welcome to the Shaira wiki!
import speech_recognition as recognition
import pyttsx3 as speech_engine
import datetime

engine = speech_engine.init()

def speak_response(message):
    engine.say(message)
    engine.runAndWait()

def receive_command():
    recognizer = recognition.Recognizer()
    with recognition.Microphone() as mic:
        print("Listening, Boss...")
        audio_data = recognizer.listen(mic)
        try:
            command = recognizer.recognize_google(audio_data, language='en-US')
            print(f"Command received: {command}")
            return command.lower()
        except:
            return ""

def run_saira():
    speak_response("Hello Boss, I am Saira. What should we do today?")
    while True:
        command = receive_command()
        
        if 'time' in command:
            current_time = datetime.datetime.now().strftime("%I:%M %p")
            speak_response(f"The current time is {current_time}, Boss.")
        elif 'stop' in command or 'exit' in command:
            speak_response("Goodbye Boss, take care!")
            break

if __name__ == "__main__":
    run_saira()

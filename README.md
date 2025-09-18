# AI-Powered Healthcare Chatbot for the Hearing and Speech Impaired  

## 📌 Overview  
This project is an **AI-powered medical chatbot** designed to help hearing and speech-impaired individuals communicate with healthcare systems. It integrates **gesture recognition** with a **GPT-based medical chatbot** to enable seamless **gesture-to-text-to-voice interaction**.  

---

## 🚀 Features  
- **Gesture Recognition:** Detects American Sign Language (ASL) gestures using a trained **MobileNetV2** model.  
- **AI Chatbot:** Uses **Azure OpenAI GPT-3.5** for real-time medical query handling.  
- **Voice & Text Output:** Converts chatbot responses into speech for better accessibility.  
- **Real-time Interaction:** Smooth gesture-to-voice pipeline for accessibility.  

---

## 🛠️ Tech Stack  
- **Programming Language:** Python  
- **Machine Learning:** TensorFlow, Keras, MobileNetV2  
- **AI Integration:** Azure OpenAI (GPT-3.5)  
- **Web Framework:** Flask  
- **Other Tools:** OpenCV, Text-to-Speech APIs  

---

## 📂 Project Structure  
├── gpt.py                 # GPT-3.5 medical chatbot integration  
├── my_model.keras         # Trained ASL gesture recognition model  
├── class_indices.pkl      # Gesture class labels  
├── replacements.txt       # Preprocessing references  
└── README.md              # Project documentation  

---

## ⚡ Installation & Setup  
1. Clone the repository:  
   ```bash
   git clone https://github.com/Venkat1962004/AI-Powered-Healthcare-Chatbot-for-the-Hearing-and-Speech-Impaired.git
   cd AI-Powered-Healthcare-Chatbot-for-the-Hearing-and-Speech-Impaired

pip install -r requirements.txt
python gpt.py
This system provides inclusive healthcare support for patients with hearing or speech impairments, ensuring they can ask medical questions through gestures and receive AI-powered voice responses.

📖 Future Enhancements

-**Expand ASL dataset for higher accuracy.**

-**Deploy as a web/mobile app for broader accessibility.**

-**Integrate with healthcare databases for real-time doctor availability.**

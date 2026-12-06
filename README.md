# 🩺 AI Medical Chatbot

An intelligent medical chatbot built using **Machine Learning + NLP + Full-Stack Web Development** that assists users by predicting possible diseases based on symptoms and providing relevant health information.

---
<div align="center"><img src="https://capsule-render.vercel.app/api?type=venom&height=225&color=0:071B24,35:0F3D46,70:0E7490,100:14B8A6&text=AI%20MEDICAL%20CHATBOT&fontColor=ffffff&fontSize=43&fontAlignY=40&desc=Machine%20Learning%20%7C%20NLP%20%7C%20Full-Stack%20Development&descAlignY=63&descSize=16&animation=fadeIn" width="100%" alt="AI Medical Chatbot banner"/>🩺 Symptom-based health information powered by machine learning
<p>
  <a href="https://github.com/AnushkaBharti2/medical--chatbot"><img src="https://img.shields.io/badge/💻_Source_Code-View_on_GitHub-123B46?style=for-the-badge&logo=github&logoColor=white" alt="Source Code"/></a>
  <img src="https://img.shields.io/badge/Frontend-React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React"/>
  <img src="https://img.shields.io/badge/Backend-Python%20%7C%20Flask-0D9488?style=for-the-badge&logo=flask&logoColor=white" alt="Python Flask"/>
  <img src="https://img.shields.io/badge/ML-Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn"/>
</p></div>

🩺 01. Project Overview

The AI Medical Chatbot is a full-stack, machine-learning-based application that accepts user-reported symptoms, processes the input through a trained classification model, and returns a predicted possible disease along with relevant basic health information.

The project brings together a React frontend, a Python Flask backend, and a machine-learning pipeline.

Its primary objective is to demonstrate how a trained ML model can be integrated into an interactive web application through a backend API.
Important: This is an educational prototype. Model predictions are not medical diagnoses and must not be used to make treatment decisions.

🎯 02. Problem & Approach

Finding and understanding health information can be difficult when symptoms are described in everyday language. This project explores a simple interaction flow in which users can submit symptoms and receive a model-generated prediction.

The application workflow:
- 📝 Accept symptoms from the user
- 🔄 Send symptom data from the React interface to the backend
- 🧹 Prepare the input for model inference
- 🧠 Run the trained disease-classification model
- 📋 Return the prediction to the frontend
- 💬 Display the result and relevant basic health information

✨ 03. Key Features

<table>
<tr>
<td width="50%" valign="top">📝 Symptom Input
A user-facing interface for entering symptoms and initiating a prediction request.
🧠 ML-Based Prediction
Uses a trained machine-learning model to classify symptom input into a possible disease category.
🔗 Frontend–Backend Integration
Connects the React interface to the Python backend through HTTP API communication.
</td>
<td width="50%" valign="top">📋 Health Information
Displays relevant basic health information alongside the model output.
⚛️ Responsive React UI
Provides an interactive web interface for submitting symptoms and viewing results.
🧩 Modular Application Design
Separates the frontend, backend, and serialized model artifacts.
</td>
</tr>
</table>
🏗️ 04. System Architecture

The application follows a client-server architecture. The React frontend handles user interaction, while the Flask backend receives requests and runs model inference.
```mermaid
flowchart TB
    USER(["👤 User"])

    subgraph FRONTEND["Frontend Layer"]
      UI["React Application"]
      INPUT["Symptom Input"]
      RESULT["Prediction Result UI"]
    end

    subgraph BACKEND["Backend Layer"]
      API["Python Flask API"]
      PRE["Input Preprocessing"]
      INFER["Model Inference"]
    end

    subgraph ML["Machine Learning Layer"]
      MODEL[("Serialized ML Model")]
      PRED["Predicted Disease Class"]
      INFO["Relevant Health Information"]
    end

    USER --> UI
    UI --> INPUT
    INPUT -->|"HTTP request"| API
    API --> PRE
    PRE --> INFER
    INFER --> MODEL
    MODEL --> PRED
    PRED --> INFO
    INFO -->|"API response"| RESULT
    RESULT --> UI
    UI --> USER

    classDef user fill:#123B46,stroke:#5EEAD4,color:#fff;
    classDef frontend fill:#164E63,stroke:#67E8F9,color:#fff;
    classDef backend fill:#1E3A5F,stroke:#93C5FD,color:#fff;
    classDef ml fill:#134E4A,stroke:#6EE7B7,color:#fff;
    class USER user;
    class UI,INPUT,RESULT frontend;
    class API,PRE,INFER backend;
    class MODEL,PRED,INFO ml;
```
🔄 Request lifecycle
```mermaid
sequenceDiagram
    autonumber
    actor User
    participant React as React Frontend
    participant Flask as Flask Backend
    participant ML as Trained ML Model

    User->>React: Enter symptoms
    React->>React: Prepare request data
    React->>Flask: Send symptom input
    Flask->>Flask: Validate and preprocess input
    Flask->>ML: Run model inference
    ML-->>Flask: Return predicted class
    Flask->>Flask: Prepare response
    Flask-->>React: Return prediction data
    React-->>User: Display result
```
🧠 05. Machine Learning Workflow

The prediction component follows a supervised classification workflow.
```mermaid
flowchart TD
    A["📊 Symptom / Disease Dataset"] --> B["Data Preparation"]
    B --> C["Feature Processing"]
    C --> D["Model Training"]
    D --> E["Model Evaluation"]
    E --> F["Serialize Trained Model"]
    F --> G["Load Model in Flask Backend"]
    G --> H["User Symptom Input"]
    H --> I["Preprocess Input"]
    I --> J["Model Prediction"]
    J --> K["Return Predicted Class"]

    classDef data fill:#164E63,stroke:#67E8F9,color:#fff;
    classDef process fill:#1E3A5F,stroke:#93C5FD,color:#fff;
    classDef model fill:#134E4A,stroke:#6EE7B7,color:#fff;
    class A,B,C data;
    class D,E,F,G process;
    class H,I,J,K model;
```
Core ML concepts demonstrated
- Data preprocessing: Preparing symptom-related input in the format expected by the model.
- Feature representation: Converting symptom information into model-compatible features.
- Classification: Predicting a possible disease class from the processed input.
- Model serialization: Saving the trained model so the backend can load it for inference.
- Inference integration: Calling the model from the Flask application when a user submits symptoms.
The exact algorithm, training configuration, dataset composition, and evaluation metrics should be documented from the model-training code and dataset used in the repository.

🧰 06. Technology Stack

<div align="center">Frontend
<img src="https://skillicons.dev/icons?i=react,html,css,js" alt="React HTML CSS JavaScript"/>Backend & Machine Learning
<img src="https://skillicons.dev/icons?i=python,flask" alt="Python Flask"/>
<img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn"/>
<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas"/>
<img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy"/></div>Layer	Technology	Responsibility
Frontend	React.js	User interface and interaction
Structure	HTML5	Web application structure
Styling	CSS3	Interface styling and layout
Client logic	JavaScript	Input handling and API communication
Backend	Python, Flask	API and application logic
Machine Learning	Scikit-learn	Classification and model inference
Data processing	Pandas	Dataset manipulation
Numerical processing	NumPy	Numerical operations
Model artifact	Serialized model (model.pkl)	Loading the trained model for prediction


📂 07. Project Structure

medical-chatbot/
│
├── backend/
│   ├── app.py
│   ├── model.pkl
│   └── requirements.txt
│
├── frontend-react/
│   ├── public/
│   ├── src/
│   └── package.json
│
└── README.md
Backend
- app.py — Flask application and backend request handling.
- model.pkl — Serialized trained model used for inference.
- requirements.txt — Python dependencies.
Frontend
- src/ — React application source code.
- public/ — Static frontend assets.
- package.json — Frontend dependencies and scripts.

⚙️ 08. Getting Started

📋 Prerequisites
Install the following:
- Python 3
- pip
- Node.js and npm
- Git
1️⃣ Clone the repository
git clone https://github.com/AnushkaBharti2/medical--chatbot.git
cd medical--chatbot
2️⃣ Set up the backend
cd backend
pip install -r requirements.txt
python app.py
The backend is expected to run at:
http://localhost:5000
3️⃣ Set up the frontend
Open a second terminal:
cd frontend-react
npm install
npm start
The React development server is expected to run at:
http://localhost:3000
4️⃣ Use the application
1. Open the frontend in your browser.
2. Enter symptoms in the input interface.
3. Submit the request.
4. The frontend sends the input to the Flask backend.
5. The backend loads and runs the trained model.
6. The prediction response is displayed in the UI.
🔌 09. Frontend–Backend Communication
The frontend and backend communicate through an HTTP request-response flow.
```mermaid
flowchart LR
    A["React UI"] -->|"Symptom payload"| B["Flask API"]
    B --> C["Input Processing"]
    C --> D["ML Model"]
    D --> E["Prediction Result"]
    E -->|"Response payload"| A

    classDef frontend fill:#164E63,stroke:#67E8F9,color:#fff;
    classDef backend fill:#1E3A5F,stroke:#93C5FD,color:#fff;
    classDef model fill:#134E4A,stroke:#6EE7B7,color:#fff;
    class A frontend;
    class B,C backend;
    class D,E model;
```
The exact API route, HTTP method, request schema, and response fields should be taken from the current Flask implementation. They are intentionally not assumed here.

🧪 10. Testing & Evaluation

The following checks are useful when validating the application:
Area	What to verify
Frontend	Symptom input and result rendering
API	Request handling and response structure
Input processing	Correct preprocessing of symptom data
Model loading	Successful loading of the serialized model
Inference	Valid model output for supported input
Error handling	Empty or malformed input is handled safely
Integration	Frontend can communicate with the backend


For model evaluation, useful classification metrics include accuracy, precision, recall, F1-score, and a confusion matrix. Actual scores should only be added after running evaluation on an appropriate held-out dataset.

🔮 11. Future Enhancements

- [ ] Add a conversational chatbot-style interface.
- [ ] Improve symptom input with guided selection and validation.
- [ ] Add confidence-score visualization with appropriate uncertainty explanations.
- [ ] Add model evaluation reports and performance metrics.
- [ ] Improve API error handling and input validation.
- [ ] Add authentication and user-specific history with appropriate privacy safeguards.
- [ ] Explore integration with trusted medical information sources.
- [ ] Add automated frontend and backend tests.
- [ ] Deploy the application using a suitable cloud platform.

🔐 12. Privacy, Safety & Responsible Use

Health-related information requires careful handling.
- Do not enter personally identifiable or sensitive medical information into an unapproved environment.
- Avoid storing symptom histories unless there is a clear purpose, appropriate consent, and suitable security controls.
- Validate and sanitize user input.
- Do not present model output as a confirmed diagnosis.
- Clearly communicate uncertainty and model limitations.
- Use trusted, clinically reviewed sources for any health information shown to users.

⚠️ Medical Disclaimer

This project is developed for educational and demonstration purposes only. Its predictions are generated by a machine-learning model and may be incomplete, inaccurate, or unsuitable for an individual's circumstances.

It is not a medical device, does not provide a clinical diagnosis, and must not replace consultation with a qualified healthcare professional. Users should seek professional medical advice for symptoms or health concerns. In an emergency, contact local emergency services.

💡 13. Engineering Highlights

Engineering area	Concepts demonstrated
Machine Learning	Symptom-to-disease classification
NLP / Input Processing	Working with symptom-based user input
Backend Development	Python Flask application
API Integration	Frontend-to-backend request handling
Model Deployment	Loading a serialized ML model for inference
Frontend Development	React-based interactive interface
Full-Stack Integration	Connecting UI, API, and ML components


🤝 14. Contributing

Suggestions and improvements are welcome.
1. Fork the repository.
2. Create a feature branch.
3. Implement and test your changes.
4. Commit with a descriptive message.
5. Open a Pull Request.
git checkout -b feature/your-feature
git add .
git commit -m "Add: describe your change"
git push origin feature/your-feature

👩‍💻 15. Author
Anushka Bharti

B.Tech — Computer Science & Engineering (AI & ML)
- GitHub: @AnushkaBharti2
- Project Repository: AI Medical Chatbot — Source Code
<div align="center">🩺 AI Medical Chatbot
Machine Learning × NLP × Full-Stack Development
<a href="https://github.com/AnushkaBharti2/medical--chatbot" target="_blank">
  <img src="https://img.shields.io/badge/💻_Source_Code-View_on_GitHub-123B46?style=for-the-badge&logo=github&logoColor=white" alt="View source code"/>
</a>


Built by Anushka Bharti
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:071B24,35:0F3D46,70:0E7490,100:14B8A6&height=110&section=footer" width="100%" alt="Footer"/></div>
 

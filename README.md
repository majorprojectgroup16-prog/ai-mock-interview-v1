the  .en file is:
GEMINI_API_KEY=gemini api key,
PYTHON_BACKEND_URL=http://127.0.0.1:8000/extract
PYTHON_EMOTION_BACKEND_URL=http://127.0.0.1:8000/analyze-emotion


to run backend:
 cd .\AI-MOCK-INTERVIEW\
cd python-backend
>> python -m venv venv
>> venv\Scripts\activate
>> pip install -r requirements.txt
>> uvicorn app:app --reload --port 8000
>> 

to run frontend:
 npm install
>> npm run dev
>>


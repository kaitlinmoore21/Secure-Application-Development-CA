# Secure-Application-Development-CA
Secure version running information: 

# Activate the virtual 
python -m venv .venv 

# Run the enviroment
.\venv\Scripts\Activate

# Install required libraries
pip install fastapi uvicorn[standard] python-dotenv sqlalchemy python-multipart passlib[bcrypt] jinja2

# Start the server: 
python -m uvicorn app.secure.main:app --reload

# Access the Application:
http://127.0.0.1:8000/secure/register

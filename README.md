## Project Setup
- **Clone Repository**:
```bash
git clone https://github.com/your-username/Malaria-Proj.git

cd Malaria-Proj
```
- **Create Virtual Environment**
```bash
python3 -m venv malaria-env
source malaria-env/bin/activate   # On macOS/Linux
malaria-env\Scripts\activate
```

- **Configure Dataset Path**
```bash
DATA_DIR='/your-dataset-location'
```                                                             
- **Load in your notebook**
```
from dotenv import load_dotenv
load_dotenv()
```

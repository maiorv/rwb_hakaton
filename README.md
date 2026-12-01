cd /d "C:\путь\к\папке\rwb"
uv venv --python 3.12 --seed .venv-rwb
uv pip install --python ".venv-rwb\Scripts\python.exe" ipykernel numpy pandas pillow rapidfuzz catboost scikit-learn pyarrow

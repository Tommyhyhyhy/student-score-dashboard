# student-score-dashboard

Dashboard quản lí điểm sinh viên: FastAPI, Pandas, Seaborn, Plotly, triển khai trên Render.

## Chạy cục bộ
```
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn main:app --reload
```
- Dashboard: http://127.0.0.1:8000/
- Swagger UI: http://127.0.0.1:8000/docs
- API: http://127.0.0.1:8000/api/summary
- Lọc lớp: http://127.0.0.1:8000/?class_name=CTK46A

## Render
- Build: `pip install -r requirements.txt`
- Start: `uvicorn main:app --host 0.0.0.0 --port $PORT --proxy-headers --forwarded-allow-ips="*"`

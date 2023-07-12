Devlog

### Frontend
- TypeScript (Next.js)
- Vercel

### Backend
- Python (Django)

### 機能
- ゲームプログラム (一人で、基本的な大富豪のルール)
- CPU
- マルチプレイ
- ログイン機能
- ランキング
- ルールの選択 (8切り、革命、イレブンバック、都落ち)

### ディレクトリ構造
```
frontend/
backend/
 ├─ apps/
 │    └─ polls/
 │           ├─ __init__.py
 │           ├─ admin.py
 │           ├─ apps.py
 │           ├─ migrations/
 │           │       ...
 │           ├─ models.py
 │           ├─ tests.py
 │           ├─ urls.py
 │           └─ views.py
 │        
 ├─ config/
 │    ├─ settings
 │    │     ├─ __init__.py
 │    │     ├─ base.py
 │    │     ├─ develop.py
 │    │     └─ product.py
 │    ├─  __init__.py
 │    ├─  urls.py
 │    ├─  asgi.py
 │    └─  wsgi.py
 │
 ├─ static/
 │    ├─ polls/
 │    │    └─ images/
 │    │          └─ background.gif
 │    └─ style.css
 ├─ templates/
 │     ├─ admin/
 │     │    └─ base_site.html
 │     └─  polls/
 │           ├─ detail.html
 │           ├─ index.html
 │           └─ results.html
 └─ manage.py
```
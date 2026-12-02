# EPIs Inteligente — estrutura organizada

Projeto local com **frontend** separado do **backend**.

## Estrutura

```text
EPIs_Inteligente_Organizado/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   └── __init__.py
│   ├── dataset/
│   │   ├── images/
│   │   ├── labels/
│   │   └── data.yaml
│   ├── train.py
│   ├── predict.py
│   └── requirements.txt
├── frontend/
│   ├── templates/
│   ├── static/
│   └── assets/
├── .venv/                 (criado na primeira execução)
├── iniciar.bat
└── README.md
```

## Executar no Windows / VS Code

Abra a pasta principal `EPIs_Inteligente_Organizado` no VS Code. No terminal PowerShell, execute:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r backend/requirements.txt
python -m uvicorn backend.app.main:app --host 127.0.0.1 --port 8000
```

Acesse http://127.0.0.1:8000. O terminal deve ficar aberto enquanto o sistema estiver em uso.

**Atalho:** dê dois cliques em `iniciar.bat`; ele cria o ambiente virtual, instala as dependências e inicia o servidor.

## Login demonstrativo

- Usuário: `admin`
- Senha: `admin123`

## Treinar o YOLOv8

Com o terminal na pasta principal e o ambiente virtual ativado:

```powershell
python backend/train.py
```

Os pesos serão salvos em `backend/runs/epis/weights/best.pt`. Para executar a predição por imagem/vídeo/webcam, use:

```powershell
python backend/predict.py --source "caminho/da/imagem.jpg" --weights "backend/runs/epis/weights/best.pt"
```

## Observações

- O banco SQLite `epis_inteligente.db` é criado automaticamente dentro de `backend/`.
- O dataset incluído é pequeno e demonstrativo; não certifica segurança em ambiente industrial.
- As imagens de câmeras são prévias ilustrativas. Streams reais precisam ser configurados.
- O login é demonstrativo. Antes de publicar na internet, altere as credenciais e configure `EPIS_SESSION_SECRET`.
- Para parar o servidor, pressione `Ctrl + C`.

# StateLab – Sistemas Lineares no Espaço de Estados

Aplicação web para estudo de sistemas lineares no espaço de estados. Cada cálculo é apresentado em etapas, com a notação matemática renderizada em LaTeX.

## Módulos

1. Estabilidade, controlabilidade e observabilidade
2. Realimentação de estados (Ackermann) e projeto de observador
3. Controle com ação integral para rastreamento de degrau
4. Realizações canônicas (controlável e observável) a partir de G(s)
5. Conversão de sistemas contínuos para discretos

## Execução

Requer Python 3.8 ou superior.

```bash
cd control-state-space
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

Abra no navegador o endereço exibido no terminal (por padrão `http://localhost:8501`).

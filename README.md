# Aplicativo Chatbot Revolucionário

Um assistente de IA local, direto e discreto, criado em Python com API do Google Gemini.

## Objetivo

A experiência foi projetada para ser usada apenas enquanto for necessária:

- uma única conversa por vez;
- interface limpa e sem distrações;
- histórico local opcional;
- resposta direta e fácil de entender;
- suporte a Markdown;
- atalhos de teclado;
- tema claro e escuro;
- nenhuma mecânica de retenção ou notificações.

## Tecnologias

- Python 3.11+
- FastAPI
- Google Gemini API
- HTML, CSS e JavaScript

## Configuração

1. Crie e ative um ambiente virtual:

```bash
python -m venv .venv
source .venv/bin/activate
```

No Windows:

```powershell
.venv\Scripts\Activate.ps1
```

2. Instale as dependências:

```bash
pip install -r requirements.txt
```

3. Copie o arquivo de exemplo e adicione sua chave:

```bash
cp .env.example .env
```

4. Execute:

```bash
python -m uvicorn app.main:app --reload
```

5. Abra `http://127.0.0.1:8000` no navegador.

## Segurança

- Nunca faça commit do arquivo `.env`.
- Não exponha o servidor publicamente com sua chave ativa.
- Em produção, execute a API por uma aplicação server-side protegida.

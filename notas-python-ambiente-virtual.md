# Ambiente virtual Python

Para criar e ativar um ambiente virtual no Linux:

```bash
python -m venv .venv
source .venv/bin/activate
```

Para instalar as dependências de um projeto que possui `requirements.txt`:

```bash
python -m pip install -r requirements.txt
```

Para sair do ambiente virtual, execute `deactivate`. Evite versionar a pasta `.venv` no Git.

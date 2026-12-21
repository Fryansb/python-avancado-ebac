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

## Como conferir se o ambiente está ativo

Rode este comando no terminal:

```bash
python -c "import sys; print(sys.executable)"
```

Se o caminho exibido apontar para `.venv/bin/python`, você está usando o Python desse ambiente. Se não apontar para a `.venv`, ative o ambiente novamente no mesmo terminal antes de instalar dependências.

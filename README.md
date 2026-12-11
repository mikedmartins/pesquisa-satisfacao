# Pesquisa de satisfação

> Aplicação web em Flask para coletar pesquisas de satisfação de clientes e ver um relatório consolidado das respostas.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)

## Funcionalidades

- Formulário com perguntas de nota (1 a 5), uma pergunta aberta e identificação opcional (nome e WhatsApp)
- Validação das perguntas obrigatórias e mensagem de agradecimento após o envio
- Respostas gravadas em banco SQLite com data de registro
- Relatório com contagem por nota, lista de quem se identificou e filtro por período

## Tecnologias

- Python 3 · Flask · Flask-SQLAlchemy
- SQLite
- HTML, CSS (Bootstrap)

## Como executar

```bash
git clone https://github.com/mikedmartins/pesquisa-satisfacao.git
cd pesquisa-satisfacao
python -m venv venv
source venv/bin/activate        # no Windows: venv\Scripts\activate
pip install -r requirements.txt
export SECRET_KEY=uma-chave-secreta   # no Windows: set SECRET_KEY=uma-chave-secreta
python app.py
```

Acesse `http://127.0.0.1:5000/pesquisa_satisfacao`.

## Estrutura

```
app.py                              aplicação Flask (rotas, modelo e relatório)
templates/pesquisa_satisfacao.html  página da pesquisa
requirements.txt                    dependências
```

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).

---

Feito por [Mike Martins](https://github.com/mikedmartins) · Fortaleza, CE

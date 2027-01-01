<p align="center">
  <a href="https://ag.tavardt.com/br/">
    <img src="https://ag.tavardt.com/assets/img/tavardt-banner.png" alt="TAVARDT" width="1024" />
  </a>
</p>

# Auditor de Cabeçalhos HTTP & LGPD Art. 46 & ANPD

[![CI](https://github.com/TAVARDT-Brasil/analise-cabecalhos-seguranca-lgpd/actions/workflows/ci.yml/badge.svg)](https://github.com/TAVARDT-Brasil/analise-cabecalhos-seguranca-lgpd/actions/workflows/ci.yml)
[![TAVARDT Diagnóstico Web](https://img.shields.io/badge/TAVARDT-Diagn%C3%B3stico%20Web-1e00ff.svg)](https://tools.tavardt.com/br/analise-cabecalhos-seguranca/)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

LGPD (Lei nº 13.709/2018, Art. 46: medidas de segurança técnicas) e diretrizes da ANPD para proteção perimetral no Brasil

***

## 1. Escopo Técnico e Normativo

* **Strict-Transport-Security (HSTS)** (`max-age >= 15552000s`)
* **Content-Security-Policy (CSP)**
* **Proteção Anti-Clickjacking (X-Frame-Options / frame-ancestors)**
* **X-Content-Type-Options (nosniff)**
* **Referrer-Policy**
* **Permissions-Policy**
* **Ocultação de Versão de Servidor (Server / X-Powered-By)**

***

## 2. Uso Rápido (CLI Zero Dependências)

```bash
python scanner.py https://seu-site.com.br
python scanner.py https://seu-site.com.br --markdown --strict
```

```text
==============================================================
  TAVARDT: Auditor HTTP de Segurança & LGPD Art. 46 & ANPD
==============================================================
  Alvo: https://seu-site.com.br
  Score:  [####################] 100/100 (Nota A+)
  Status: CONFORME (>= 80)
==============================================================
```

***

## 3. Automação no GitHub Actions (CI/CD)

```yaml
name: HTTP Security Audit
on: [push, pull_request]

jobs:
  http-security:
    runs-on: ubuntu-latest
    steps:
      - uses: TAVARDT-Brasil/analise-cabecalhos-seguranca-lgpd@v1
        with:
          target: https://seu-site.com.br
          strict: "true"
          format: "markdown"
```

***

## 4. Testes Automatizados

```bash
python -m unittest discover -s tests -p "test_*.py" -v
```

***

## 5. Perguntas Frequentes (FAQ Legal & Técnico)

### 1. Como os cabeçalhos HTTP se relacionam com o Art. 46 da LGPD?

O Art. 46 da LGPD exige medidas de segurança técnicas aptas a proteger dados pessoais contra acessos não autorizados e vazamentos. HSTS, CSP e Referrer-Policy reduzem diretamente interceptação de sessão, XSS e vazamento de identificadores em URLs.

### 2. Por que a exposição de `Server` e `X-Powered-By` reduz a pontuação?

Revelar versões exatas (como `Apache/2.4.x` ou `PHP/8.x`) facilita o reconhecimento automatizado de CVEs por atacantes antes de uma exploração.

### 3. `CSP frame-ancestors` substitui o `X-Frame-Options`?

Sim. O auditor aceita tanto `X-Frame-Options` quanto a diretiva `frame-ancestors` dentro de `Content-Security-Policy` para validar a proteção contra clickjacking.

### 4. Qual o `max-age` mínimo exigido para HSTS?

Para infraestruturas no Brasil, exige-se pelo menos `15552000` segundos (6 meses), recomendando-se `31536000` (1 ano).

### 5. Como bloquear deploys inseguros no GitHub Actions?

Use a Action com `strict: "true"` (padrão). Qualquer resposta HTTP com pontuação inferior a 80/100 interrompe o pipeline automaticamente.

***

## Links Úteis

* **Analisador Web Gratuito:** https://tools.tavardt.com/br/analise-cabecalhos-seguranca/
* **Portal Corporativo:** https://seu-site.com.br
* **Contato Técnico:** https://ag.tavardt.com/br/contato/

***

## Licença

Distribuído sob a Licença MIT. Consulte [LICENSE](LICENSE).

© 2027 TAVARDT. Todos os direitos reservados.

# Teste de Performance BlazeDemo - Compra de Passagem Aérea

## 📋 Sobre o Projeto

Este repositório contém scripts de teste de performance desenvolvidos com Apache JMeter para o cenário de compra de passagem aérea no site [BlazDemo](https://www.blazedemo.com).

**Objetivo:** Validar se o sistema suporta 250 requisições por segundo com tempo de resposta do 90º percentil inferior a 2 segundos.

---

## ⚙️ Pré-requisitos
1. **Java 11+**
2. **Apache JMeter 5.6+** – https://jmeter.apache.org

---

## 🎯 Cenário de Teste

**Fluxo de Compra de Passagem:**
1. Acessar página inicial (Home Page)
2. Selecionar origem e destino (Find Flights)
3. Escolher voo (Choose Flight)
4. Finalizar compra (Purchase Flight)
5. Confirmar reserva com sucesso

**Critérios de Aceitação:**
- ✅ Vazão: 250 requisições por segundo (RPS)
- ✅ Tempo de resposta do 90º percentil: < 2 segundos
- ✅ Taxa de erro: < 1%

---

## ⚡ Como Executar os Testes

1. Baixar o JMeter
2. Colocar dentro da pasta do projeto

---

### Teste de Carga (5 minutos) - com geração manual do Dashboard

```bash
cd /caminho/para/apache-jmeter/bin

# Linux / MacOS
./<pasta_jmeter>/bin/jmeter -n -t BlazeDemoLoadTest.jmx \
         -l ../results/load-test-results.jtl \
         -e -o ../reports/load-test/

# Windows:
<pasta_jmeter>\bin\jmeter.bat -n -t BlazeDemoLoadTest.jmx ^
           -l ..\results\load-test-results.jtl ^
           -e -o ..\reports\load-test\
```

### Teste de Pico (2 minutos) - com geração manual do Dashboard

```bash
cd /pasta/raiz/do/projeto

# Linux / MacOS
./<pasta_jmeter>/bin/jmeter -n -t BlazeDemoSpikeTest.jmx 
                            -l results/spike-test-results.jtl 
                            -e -o reports/spike-test/

# Windows:
<pasta_jmeter>\bin\jmeter.bat -n -t BlazeDemoSpikeTest.jmx
           -l ..\results\spike-test-results.jtl ^
           -e -o ..\reports\spike-test\
```
---

## 📊 Relatório de Execução

### Teste de Carga e Spike - Resultados

As métricas estão disposta dentro das pasta `load-test`e `spike-test`.


### Abrir dashboard com o relatório
```bash
cd /pasta/raiz/do/projeto

# Linux 
xdg-open reports/load-test/index.html
xdg-open reports/spike-test/index.html

# MacOS
open reports/load-test/index.html
open reports/spike-test/index.html

# Windows
start "" reports\load-test\index.html
start "" reports\spike-test\index.html
```
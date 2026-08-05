# Desafio RPA Challenge — UiPath & JavaScript

Este repositório contém a automação criada para solucionar o desafio clássico do [RPA Challenge](https://rpachallenge.com/). 

O objetivo do desafio é construir um fluxo que extraia dados de uma planilha Excel e os insira dinamicamente em um formulário web ao longo de **10 rodadas**, lidando com a alteração aleatória dos campos na tela a cada envio.

---

## Sobre o Desafio

1. **Preenchimento Dinâmico:** Os campos do formulário mudam de posição/ancoragem no DOM a cada submissão, exigindo atenção com os seletores para a correta identificação dos dados.
2. **Cronômetro:** O tempo do desafio começa a ser contado a partir do momento em que o botão **Start** é clicado.

---

## Soluções Implementadas & Comparativo de Performance

Para resolver o desafio, desenvolvi e comparei duas abordagens distintas de automação no **UiPath Studio**:

### Abordagem 1: Nativa no UiPath (UI Automation)
* **Como funciona:** Utiliza a atividade `For Each Row in Data Table` para percorrer os dados da planilha e aciona atividades nativas `Type Into` para preencher individualmente cada campo na interface gráfica.
* **Tempo de execução do desafio:** ~90 segundos.

### Abordagem 2: Híbrida (UiPath + JavaScript)
* **Como funciona:** Utiliza a atividade `For Each Row in Data Table` para iterar as linhas, mas executa um script customizado em **JavaScript** para injetar e preencher diretamente todos os campos do formulário no navegador.
* **Tempo de execução do desafio:** ~5 segundos.

---

## Tabela Comparativa

| Método | Tempo Médio de Execução | Destaque / Ponto Forte |
| :--- | :---: | :--- |
| **Nativo (`Type Into`)** | **~90s** | Fácil manutenção e sem dependência de código. |
| **Híbrido (`JavaScript`)** | **~5s** | Alta performance e execução ultra-rápida. |

>  **Conclusão:** Embora a automação baseada na interface do usuário (UI) seja mais simples de construir, a execução via script web (JavaScript) reduziu o tempo de processamento em mais de **94%**, demonstrando o poder da integração entre RPA e automação via código client-side.

---

## Tecnologias e Ferramentas Utilizadas

* **UiPath Studio** 
* **JavaScript**
* **Microsoft Excel** (DataTable)
* **Git / GitHub** (Controle de versão)

---

## Como Executar o Projeto

1. Clone este repositório:
   ```bash
   git clone https://github.com/Rafaela-Machado1/RPA-Challenge-1---Input-Forms
2. Abra o projeto no UiPath Studio.
3. Certifique-se que o arquivo .xlsx está na pasta "/inputs" do projeto.
4. Selecione o fluxo desejado (Main_UI.xaml ou Main_JS.xaml) e clique em Run.

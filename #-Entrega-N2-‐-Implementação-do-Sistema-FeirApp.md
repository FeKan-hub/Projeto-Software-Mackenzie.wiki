Este documento apresenta a implementação prática do sistema **FeirApp**, conectando o modelo de design (UML e Figma) ao código-fonte em Java.

## 1. Vídeo de Demonstração
Abaixo está o link para o vídeo explicativo apresentando o fluxo das telas no Figma e a execução do código Java com persistência de dados.

> [Assista aqui ao vídeo de demonstração no YouTube](LINK_DO_SEU_VIDEO_AQUI)

---

## 2. Diagramas de Referência
Para o desenvolvimento, foram utilizados os seguintes artefatos:
* **Diagrama de Classes de Domínio:** Define a estrutura estática do sistema.
* **Diagrama de Sequência:** Define o comportamento dinâmico e as mensagens entre objetos.
* **Protótipo Figma:** [Link para o Protótipo][(https://www.figma.com/design/diu7X2s37wiv4SsTUclNRf/FeirApp?node-id=0-1&t=b6yK3QmmuhW4dwR5-1)](https://www.figma.com/design/diu7X2s37wiv4SsTUclNRf/FeirApp?node-id=0-1&t=b6yK3QmmuhW4dwR5-1)

---

## 3. Dicionário de Classes (Implementadas)
O sistema foi construído respeitando as 10 entidades modeladas no domínio:

| Classe | Responsabilidade |
| :--- | :--- |
| **Produto** | Define itens do catálogo (categoria e preço). |
| **Item** | Representa a associação e quantidade de um produto. |
| **Cesta** | Agregador de itens selecionados pelo usuário. |
| **Pedido** | Registro da transação com protocolo de entrega. |
| **Plano** | Define modalidades de assinatura (ex: Gold, Silver). |
| **Assinatura** | Vínculo de recorrência entre assinante e plano. |
| **Assinante** | Entidade do usuário cliente. |
| **Endereço** | Dados logísticos para entrega semanal. |
| **Pagamento** | Registro financeiro e geração de comprovante. |
| **Cartão** | Meio de pagamento utilizado. |

---

## 4. Implementação e Persistência
O código segue o padrão **Controller-Entity**, onde o `FeirAppController` gerencia o fluxo de dados das entidades e realiza a persistência em arquivo plano (`.txt`).

### Exemplo de Saída (Persistência)
Ao finalizar um fluxo, o sistema gera o arquivo `FeirApp_Completo.txt` com a seguinte estrutura:
```text
====== RECIBO FEIRAPP ======
Protocolo: PROT-2026
Assinante: Felipe Kanamaru
Plano: Gold
Endereço: Rua Maria Antônia, 405
Itens na Cesta: 6
Pagamento: CONF-8821 | Valor: R$ 26.0
============================
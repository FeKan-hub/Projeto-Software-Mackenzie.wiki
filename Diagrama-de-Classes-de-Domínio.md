1. Introdução
Esta página apresenta o Diagrama de Classes de Domínio para o sistema FeirApp (Frutas em Casa). O modelo foi desenvolvido com base no cenário de uso de assinatura do serviço e nos protótipos de interface desenvolvidos no Figma, seguindo a metodologia de identificação de substantivos e relacionamentos.

2. Diagrama de Classes
<img width="1353" height="719" alt="image" src="https://github.com/user-attachments/assets/5df79b94-6081-4103-9025-fbeca5635aeb" />



3. Dicionário de Classes
Conforme o método de construção, seguem as definições das entidades identificadas:

Assinante: Classe que representa o usuário do sistema. Armazena os dados de contato (celular) e controla o status da sua assinatura após a validação do código.

Cesta: Classe central do domínio. Gerencia o agrupamento de itens escolhidos para a semana, o endereço de entrega e o número de protocolo gerado após o pagamento.

PlanoAssinatura: Define as regras de negócio dos planos disponíveis (Clássico, Premium e Pro), incluindo valores e limites de quantidade de itens.

Item: Representa os produtos individuais (frutas, legumes e verduras) disponíveis no catálogo.

Endereco: Armazena os dados geográficos para a entrega física da cesta semanal.

Pagamento: Responsável por processar a transação financeira via cartão de crédito, armazenando os dados necessários para a validação junto à operadora.

4. Principais Relacionamentos e Regras
Agregação (Cesta <>-- Item): Utilizou-se agregação pois os itens (frutas/legumes) existem independentemente de estarem ou não vinculados a uma cesta específica (catálogo).

Associação (Cesta -- Pagamento): Relação de 1 para 1, onde cada ciclo de escolha semanal resulta em um único registro de pagamento validado.

Multiplicidade (Assinante -- Cesta): Um assinante pode realizar diversas cestas (1..*) ao longo do tempo de sua permanência no serviço.

5. Observação
A foto do diagrama foi tirada em tela cheia para provar que foi feita por mim e também para evitar a marca d'água que o programa StarUml deixa quando você usa a versão gratuita.
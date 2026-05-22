1. Introdução

Esta página apresenta o Diagrama de Classes de Domínio para o sistema FeirApp (Frutas em Casa). O modelo foi desenvolvido com base no cenário de uso de assinatura do serviço e nos protótipos de interface desenvolvidos no Figma, seguindo a metodologia de identificação de substantivos e relacionamentos.

2. Diagrama de Classes

<img width="1015" height="1026" alt="image" src="https://github.com/user-attachments/assets/dc964775-d9f1-4727-b2ba-b25b3c6cada4" />





3. Dicionário de Classes

Produto: Representa os itens individuais disponíveis para venda (ex: frutas, legumes).

Atributos: categoria (String), preco (Double), nome (String).

Item: Entidade associativa que define a quantidade de um produto específico dentro de uma cesta ou pedido.

Atributo: quantidade (Integer).

Cesta: AComposição de itens que compõe a seleção de produtos do usuário.

Atributo: quantidadeDeItem (Integer).

Pedido: Registro de uma transação de compra finalizada.

Atributo: protocolo (String).

Plano: Define as modalidades de assinatura disponíveis no serviço.

Atributos: NomePlano (String), limite (Integer).

Assinatura: Representa o vínculo recorrente entre o assinante e o plano escolhido.

Atributo: recorrenciaAssinatura (Date).

Assinante: O usuário do sistema que consome os produtos e possui um plano.

Atributos: nome (String), numeroTelefone (Integer).

Endereço: Local de entrega dos pedidos vinculado ao assinante.

Atributos: rua (String), numero (Integer), CEP (Integer), complemento (String).

Pagamento: Registro financeiro que valida a compra ou a manutenção da assinatura.

Atributos: comprovante (String), dataPagamento (Date), valor (Double).

Cartão: Meio de pagamento utilizado para realizar as transações.

Atributos: NumeroCartao (String), NomeCartao (String), numeroParcelas (Integer).

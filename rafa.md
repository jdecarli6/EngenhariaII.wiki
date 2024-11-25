# Requisitos do Sistema de Vendas de Passagens Aéreas

| **Entidade**       | **Atributos**                                                                                     | **Descrição**                                                                                   |
|---------------------|--------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| **Reserva**         | Código, Data, Hora, Identificação do Voo, Identificação da Aeronave, Assento reservado           | Cada reserva é única e feita para um único passageiro (pessoa física).                        |
| **Voo**            | Código, Origem, Destino, Horário de Saída, Horário de Chegada, Quilometragem                      | Voos são identificados por código e têm horários definidos.                                   |
| **Cliente (Pessoa Física)** | CPF, RG, Nome, Data de Nascimento, E-mail, Celular, Endereço (Cidade, UF)                 | Passageiros que utilizam o sistema para reservas.                                             |
| **Cliente (Pessoa Jurídica)** | CNPJ, Nome da Empresa, Telefones, E-mail de Contato, Cidade, UF                          | Empresas que contratam o serviço para seus funcionários ou clientes.                         |
| **Piloto**          | CPF, Nome, Número do Brevê, Celular, E-mail                                                      | Pilotos responsáveis pelos voos cadastrados no sistema.                                       |
| **Aeronave**        | Tipo, Identificação (RAB), Número de Assentos                                                    | Aeronaves disponíveis para voos no sistema.                                                  |

## Requisitos Funcionais

| **Funcionalidade**  | **Descrição**                                                                                     |
|---------------------|--------------------------------------------------------------------------------------------------|
| Cadastro de Clientes | Permitir o cadastro de clientes (pessoa física e jurídica) com os atributos correspondentes.     |
| Cadastro de Pilotos | Armazenar as informações dos pilotos disponíveis para os voos.                                   |
| Cadastro de Aeronaves | Registrar as aeronaves, incluindo identificação e capacidade.                                    |
| Cadastro de Voos    | Criar voos com origem, destino, horários e quilometragem.                                        |
| Gerenciamento de Reservas | Criar, alterar ou cancelar reservas, com validação de prazos.                                |
| Pagamento           | Realizar pagamentos via cartão de crédito, PIX ou boleto, com suporte a parcelamento.            |
| Relatórios          | Gerar visualizações sobre voos disponíveis, reservas efetuadas e informações cadastrais.         |
| Suporte ao Cliente  | Permitir contato com a empresa para solucionar dúvidas ou problemas.                             |

## Regras do Sistema

| **Regra**                                  | **Descrição**                                                                                     |
|-------------------------------------------|--------------------------------------------------------------------------------------------------|
| Validade da Reserva                        | Reservas são válidas por 30 dias; se não confirmadas, são automaticamente canceladas.             |
| Política de Cancelamento                   | Cancelamentos até 30 dias antes garantem reembolso de 50% do valor pago.                          |
| Forma de Pagamento                         | Pagamentos podem ser feitos via cartão, PIX ou boleto, com opção de parcelamento em até 3 vezes.  |

## Exemplo de Voo

| **Exemplo** | **Descrição**                                                                                     |
|-------------|--------------------------------------------------------------------------------------------------|
| Voo 595     | Origem: Porto Alegre; Destino: São Paulo; Horário de saída: 08:00; Horário de chegada: 10:30; Quilometragem: 1120 km |

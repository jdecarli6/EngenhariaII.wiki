# Padrões de Projeto Aplicados

## 1. Padrão de Projeto: Observer (Observador)

O padrão **Observer** é indicado para situações em que um objeto precisa notificar outros objetos sobre mudanças de estado, sem acoplamento forte entre eles. 

### Aplicação no Projeto
- Cada usuário inscrito em um clube de leitura atua como um **observador**.
- O clube de leitura é o **sujeito observado**.
- Quando houver novas atividades (eventos, comentários, leituras), os usuários observadores são **notificados automaticamente**.

### Benefícios
- **Desacoplamento** entre clubes e usuários.
- Facilidade para **adicionar novos tipos de notificações**.
- Melhoria na **experiência do usuário** com interações dinâmicas.

---

## 2. Padrão de Projeto: Strategy (Estratégia)

O padrão **Strategy** permite definir uma família de algoritmos, encapsulá-los e torná-los intercambiáveis.

### Aplicação no Projeto
- Criação de uma **interface comum** para estratégias de recomendação.
- Implementação de diferentes algoritmos:
  - Por **gênero**;
  - Por **histórico de trocas**;
  - Por **avaliações**.
- O sistema seleciona **dinamicamente** a estratégia mais adequada ao perfil do usuário.

### Benefícios
- **Modularidade e flexibilidade** para melhorar ou substituir algoritmos.
- Separação entre **lógica de recomendação** e regras de negócio.
- Facilidade para **testes e melhorias contínuas**.

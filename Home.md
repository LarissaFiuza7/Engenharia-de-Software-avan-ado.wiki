
# Bem-vindo ao Wiki do MinasMoveVidas 🏠🚗

Esta é a documentação oficial do projeto **MinasMoveVidas**, uma plataforma SOA para aluguel unificado de carros e casas. Aqui você encontra detalhes sobre modelagem, arquitetura e processos.

## 📖 Índice
- **[2. Definição do Domínio do Sistema](Dominio-Sistema)**: Aluguel de bens, unificação de logins para locatários e locadores
- **[3. Visão Geral do Sistema](Visao-Geral)**: Nome, usuários, funcionalidades principais
- **[4. Processos de Negócio](Processos-Negocio)**: Cadastro, disponibilização e reserva
- **[Diagrama de Processos](Diagrama-Processos)**: Fluxograma BPMN simplificado
- **[Arquitetura SOA](Arquitetura-SOA)**: Componentes e serviços
- **[Roadmap](Roadmap)**: Próximos passos

## Como Usar o Wiki
- Clique nos links acima para navegar
- Edite páginas via GitHub (clique em "Edit" no topo)
- Para adicionar páginas, crie novos arquivos Markdown no diretório Wiki

## Status do Projeto
**Fase atual**: Modelagem de componentes e processos de negócio

## Diagrama de Processos

```

```mermaid
graph TD
    A[Início: Usuário acessa MinasMoveVidas] --> B{Login/Cadastro?}
    B -->|Não| C[Cadastro de Usuário<br/>Dados: nome, email, senha, CNH/RG, foto]
    C --> D[Usuário Cadastrado<br/>UserService]
    B -->|Sim| E{É Locador ou Locatário?}
    
    E -->|Locador| F[Cadastro de Bem<br/>Veículo/Imóvel: descrição, localização,<br/>preço, foto, disponibilidade]
    F --> G[Bem Disponível<br/>CarRentalService / HouseRentalService]
    
    E -->|Locatário| H[Busca e Filtros<br/>Localização, datas, tipo de bem]
    G --> H
    
    H --> I[Seleciona Bem]
    I --> J[Realiza Reserva]
    J --> K[Processa Pagamento<br/>PaymentService Compartilhado]
    K --> L[Reserva Confirmada<br/>Notificação Email]
    L --> M[Avaliação e Feedback]
    M --> N[Fim]
    
    style A fill:#e1f5fe
    style N fill:#c8e6c9
    style D fill:#fff3e0
    style G fill:#f3e5f5
    style L fill:#e8f5e8
``
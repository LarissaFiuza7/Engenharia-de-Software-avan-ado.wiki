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
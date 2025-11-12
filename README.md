☁️ Ponto Fácil Cloud

Ponto Fácil Cloud é uma aplicação web desenvolvida para automatizar o registro de ponto de colaboradores, aproveitando tecnologias de computação em nuvem e conceitos da Indústria 4.0.
A plataforma permite o controle eficiente de jornadas de trabalho com armazenamento seguro, acesso remoto e monitoramento em tempo real.

🚀 Visão Geral

O Ponto Fácil Cloud foi criado com o objetivo de substituir métodos tradicionais de marcação de ponto — como planilhas e registros manuais — por uma solução digital, escalável e inteligente.

Com arquitetura baseada em microserviços e integração via APIs REST, o sistema pode ser implantado facilmente em provedores de nuvem como AWS, Azure ou Google Cloud, oferecendo alta disponibilidade e performance.

🧩 Funcionalidades

🕒 Registro de Ponto Online: Registro de horários de entrada, pausa, retorno e saída de forma simples e segura.

👤 Autenticação de Usuários: Login seguro com controle de acesso por função (usuário ou administrador).

🧾 Gestão de Usuários: Administradores podem criar, editar e remover perfis de colaboradores.

📊 Visualização de Registros: Histórico completo de marcações, disponível a qualquer momento.

🔔 Notificações em Tempo Real: Sistema de alertas via WebSocket para atualizações instantâneas de status.

⚙️ Arquitetura

A aplicação segue uma arquitetura moderna baseada em frontend e backend desacoplados, com comunicação via API REST.

[Usuário] → [Frontend (Next.js + TypeScript)] → [API Java Spring Boot] → [Banco de Dados]

Frontend: Next.js (React + TypeScript)

Backend: Spring Boot (Java)

Banco de Dados: JPA/Hibernate com SQL

Comunicação em Tempo Real: Stomp.js + SockJS

Implantação: Docker + ambiente em nuvem

🧠 Tecnologias Principais
Camada	Tecnologias
Frontend	Next.js, TypeScript, TailwindCSS
Backend	Java, Spring Boot, JPA/Hibernate
Banco de Dados	MySQL / MariaDB
Autenticação	NextAuth.js, JWT
Comunicação	WebSocket (Stomp.js, SockJS)
Deploy	Docker, Cloud Hosting
☁️ Conexão com Cloud e Indústria 4.0

O projeto reflete princípios centrais da Indústria 4.0:

Digitalização de processos e eliminação de tarefas manuais;

Automação e integração de sistemas via APIs e comunicação em tempo real;

Escalabilidade e alta disponibilidade por meio da computação em nuvem.

Em versões futuras, o sistema poderá integrar-se a dispositivos IoT, como totens biométricos, sensores de presença e relógios inteligentes, para marcação automática de ponto.

🔧 Como Executar o Projeto Localmente

1️⃣ Clone o Repositório
git clone https://github.com/caiobga99/ponto-facil-cloud.git

2️⃣ Backend
cd HitPoin-ApiRestJava
./mvnw spring-boot:run

3️⃣ Frontend
cd ponto-facil/web
npm install
npm run dev

Acesse: http://localhost:3000

🐳 Deploy com Docker
1. Criar a Imagem Docker
No diretório raiz do projeto:

docker build -t hitpoint-backend .
2. Rodar o Contêiner
docker run -p 8080:8080 hitpoint-backend
3. Deploy para o Registro Docker
Caso utilize um registro Docker (como Docker Hub):

docker tag hitpoint-backend <seu-usuario>/hitpoint-backend:latest
docker push <seu-usuario>/hitpoint-backend:latest

## 👥 Equipe de Desenvolvimento

| Nome        | GitHub                                    |
|-------------|-------------------------------------------|
| **Caio**    | [GitHub](https://github.com/caiobga99)         |
| **Gabriel** | [GitHub](https://github.com/GabrielAlbanez) |
| **Fernando**| [GitHub](https://github.com/doylelete001)     |
| **Kaique**  | [GitHub](https://github.com/2izii)       |


📄 Licença

Este projeto está licenciado sob a Licença MIT (LICENSE).

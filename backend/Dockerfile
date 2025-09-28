# Use a imagem oficial do Node.js como base (versão LTS Alpine)
FROM node:lts-alpine

# Defina o diretório de trabalho dentro do container
WORKDIR /usr/app

# Copie os arquivos de dependência primeiro para aproveitar o cache do Docker
COPY package*.json ./

# Instale as dependências do projeto
RUN npm install

# Copie o resto do código da sua aplicação para o diretório de trabalho
COPY . .

# Expõe a porta que a aplicação NestJS irá rodar
# A porta real é definida no .env e mapeada no docker-compose.yml
EXPOSE 3000

# O comando para iniciar a aplicação é definido no docker-compose.yml
# para permitir a execução de múltiplos comandos (npm install && npm run start:dev)


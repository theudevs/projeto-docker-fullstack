# Use a imagem oficial do Node.js como base (versão LTS Alpine)
FROM node:lts-alpine

# Defina o diretório de trabalho dentro do container
WORKDIR /usr/app

# Copie os arquivos de dependência primeiro
COPY package*.json ./

# Instale as dependências
RUN npm install

# Copie o resto do código da sua aplicação
COPY . .

# Expõe a porta padrão do Vite para que possa ser mapeada
EXPOSE 5173

# O comando para iniciar o servidor de desenvolvimento é definido no docker-compose.yml
# para garantir a instalação de dependências e a exposição do host (--host)

